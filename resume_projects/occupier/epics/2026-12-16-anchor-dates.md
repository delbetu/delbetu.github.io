# Critical Dates: Date-to-Date Relationships & Anchor Dates (from Abstractor)

Epic Shortcut 29248 · https://app.shortcut.com/occupier/epic/29248
Modelo mental privado. Estado del código: tope del stack, rama de #11695 (sc-29297), 2026-11-20.

## SAR

**S - Situación.** Un evento anclado de Occupier solo podía contar desde el commencement o la expiration del lease.
Abstractor, la herramienta que extrae las fechas de los contratos, necesitaba más: cinco fechas del lease como ancla, anclar un evento a otro (opciones de renovación encadenadas) y offsets que mezclan años, meses y días.

**A - Acción.** Dediqué una sesión entera a entender el diseño de la epic y no me quedé con el spec: reconstruí el modelo mental (tablas, columnas, clases, endpoints, jobs) leyendo el código real de los PRs.
Al armar el ejemplo de dos opciones de renovación encadenadas noté que `new_term_duration` estaba guardada en el evento dependiente, cuando en Abstractor pertenece a la opción que abre el término.
Solo coincidían si los dos términos duraban lo mismo, y la duración de la opción 1 habría sido rechazada.
Lo contrasté con datos reales de Abstractor, rastreé el origen hasta el spec y el ticket 29290, y dejé la explicación en la epic para que Jerry corrigiera spec, tickets y PRs.
Además agregué a la epic el ticket de QA y demo, pensado para mostrar el valor que recibe el usuario final.

**R - Resultado.** Jerry corrigió el modelo el 19 de noviembre en tres PRs de Occupier y uno de Abstractor, y la epic se cerró el 16 de diciembre.
Armé con la epic un dashboard en Metabase (tab "Events-Anchor Dates") para medir si las fechas ancladas generan confianza: el porcentaje de fechas ancladas y el porcentaje de leases que los usuarios editan en los primeros 30 días, separados por Abstractor y Manual, con el historial anterior como línea base.
Primera señal, a confirmar: en la cohorte de noviembre solo se editó el 13,5% de los leases de Abstractor contra el 49,4% de los manuales, cuando hasta octubre Abstractor se editaba más (70,8% contra 32,9% en octubre).
Con un solo mes, una cohorte que aún no cumplió los 30 días y un volumen atípico de leases, todavía no lo tomo como una conclusión; lo confirmaré con las cohortes completas de diciembre y enero.

## Problema

Antes un evento anclado solo podía contar desde commencement o expiration del lease. Ahora hay que soportar:
- 5 fechas del lease como ancla (commencement, expiration, possession, rent_commencement, execution).
- Anclar a otro evento del mismo lease (opciones de renovación encadenadas).
- Offsets mixtos (años, meses, días).
- Partes del ancla (`anchor_part`) y duración del término que abre un evento (`new_term_duration`).

## Modelo de `Event`

```
Event
├─ Regla
│   anchor_lease_field   commencement | expiration | possession | rent_commencement | execution | NULL
│   anchor_event_id      FK a otro Event del mismo lease | NULL   (solo uno de los dos)
│   anchor_part          date | end_of_new_term | first_full_month | start_of_month  (NOT NULL, default date)
│   start/end/effective_date_offset   interval, sentido único, años/meses/días
├─ Término que ABRE este evento
│   new_term_duration    interval | NULL  (propio del evento; sirve a cualquier evento)
└─ Calculado
    anchor_date          copia de la fecha del ancla
    start_date, end_date, effective_date
```

## Cálculo

```
fecha = base + offset        (los tres offsets cuentan desde la base, no desde effective)
```

`anchor_date` = lease.<fecha elegida> si el ancla es una fecha del lease, o anchor_event.effective_date si es un evento.
Es una copia, no un espejo: existe desde 2026-03-18 (commit 1cb0f346be) para congelar eventos ya vencidos/accionados
(`anchor_locked?`) cuando cambia el lease. Se refresca solo si cambia la regla.

`base` según `anchor_part`:

| anchor_part | base |
|---|---|
| date | anchor_date |
| end_of_new_term | anchor_event.effective_date + anchor_event.new_term_duration − 1 día |
| first_full_month | anchor_date si es día 1; si no, día 1 del mes siguiente |
| start_of_month | primer día del mes de anchor_date |

Notas:
- `end_of_new_term` es el fin del TÉRMINO, no la columna `end_date` del ancla (que es el fin del notice).
- `end_of_new_term` solo con ancla de evento (una fecha del lease no abre término). La duración se lee del ANCLA.
- `new_term_duration` pertenece al evento que abre el término (igual que en Abstractor).
- Offsets: años×12+meses primero (cae al último día del mes si hace falta), luego días. Sin signos mezclados.
- `first_full_month` ignora `new_term_duration`: no sirve para encadenar renovaciones.

## Ejemplo: Option 1 y Option 2 encadenadas (Expiration 05-31-2030)

| Columna | Option 1 | Option 2 |
|---|---|---|
| anchor_lease_field | expiration | NULL |
| anchor_event_id | NULL | id de Option 1 |
| anchor_part | date | end_of_new_term |
| new_term_duration | P1Y | P1Y |
| effective_date_offset | P1D | P1D |
| end_date_offset (notice end) | -P120D | -P120D |
| start_date_offset (notice start) | -P120D (copia del end) | -P120D (copia del end) |
| anchor_date | 05-31-2030 | 06-01-2030 |
| base | 05-31-2030 | 06-01-2030 + 1 año − 1 día = 05-31-2031 |
| effective_date | 06-01-2030 | 06-01-2031 |
| end_date | 01-31-2030 | 01-31-2031 |
| start_date | 01-31-2030 | 01-31-2031 |

Si Option 2 usara first_full_month: base = 06-01-2030, effective 06-02-2030, notice end 02-01-2030 (no sigue el término).

## Reglas de integridad

- Misma lease, sin loops, profundidad ≤ 5 (`MAX_ANCHOR_DEPTH`), el ancla debe tener effective_date.
- Eventos de tipo lease no pueden anclarse.
- `end_of_new_term`: ancla de evento con `new_term_duration`, si no hay error.
- No se puede borrar el ancla ni vaciar su effective_date / new_term_duration mientras haya dependientes.

## Cascada

- Cambia una fecha del lease: `Events::UpdateLeaseEvents` recalcula los eventos anclados directamente a ella.
- Cambia effective_date del ancla: recalculan todos sus dependientes (`after_update :recalculate_dependent_events`).
- Cambia new_term_duration del ancla: recalculan los que usan end_of_new_term.
- Dependiente bloqueado (accionado o notice end vencido): no se mueve.
- Alertas: `RescheduleCriticalDateNotificationsForEventJob`.

## Puntos de entrada

- API Abstractor `Api::Abstractor::LeaseEventsController`: anchor_type (none | 5 fechas | event), anchor_key,
  anchor_part, new_term_duration, offsets. 422 si el ancla es inválida; 409 si abstractor_key repetido.
  Abstractor manda anclas antes que dependientes.
- GraphQL `createEvent` / `updateEvent`.
- UI: EventForm, anchor.ts, FormikDateOffsetPicker, AnchorOffsetDescription, tabla de eventos.
- CSV import: sin cambios (solo fechas fijas).

## Abstractor

- `anchor_type` effective_date | term_end; `new_term_duration_*` pertenece a la opción que abre el término.
- Cada fila manda su propia duración (abstractor#449).
- Notice start nulo en renovaciones: Abstractor lo manda como copia del notice end (workaround).

## Historia del cambio de `new_term_duration`

- El spec y 29290 la ponían en el dependiente (término que abre el ancla). Coincidía solo si ambos términos duraban igual.
- Corregido el 2026-11-19 por Jerry en #11692, #11694, #11695 y abstractor#449 tras el comentario #29413 del epic.
- Spec y descripciones de 29290/29293/29297 pendientes de actualizar.

## Abiertos

- Notice start opcional: épica aparte, aún no creada.
- Offsets con signos mezclados (+37 meses −1 día): rechazados.
- Renombrar `new_term_duration` (p. ej. `option_duration`): sin decidir.
- Metrics: #29296.
