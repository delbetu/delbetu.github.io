# Optional Notice Start Date

Epic Shortcut 29588 · https://app.shortcut.com/occupier/epic/29588
Modelo mental privado. Estado del código: main con #12001 mergeado (merge `4ada8ede7e`), 2026-12-21. #12001 aún no está en producción.

## SAR

**S - Situación.** En Occupier cada fecha crítica de un contrato (un aviso de renovación, por ejemplo) tenía una fecha de inicio y una de fin del aviso, y ambas eran obligatorias.
Cuando un contrato solo fijaba un "no más tarde de", el equipo de abstracción copiaba el mismo día en las dos, y el cliente veía una ventana de aviso que no existía.
La epic buscaba hacer opcional la fecha de inicio sin romper las alertas, los digests ni los exports.

**A - Acción.** Jerry implementó el cambio en cinco PRs encadenados y yo fui quien los revisó y los llevó hasta producción.
Fui aprobándolos de a uno, y antes de cada aprobación verifiqué que los rebases de Jerry fueran puros, para no aprobar código que no había visto.
Lo más importante fue fijar el criterio: sin fecha de inicio, las alertas y los digests tratan el aviso como si empezara el día del vencimiento, y los exports muestran la celda vacía.
Por eso, en el último PR, que dejaba de copiar la fecha del lease en los eventos de commencement y expiration, detecté que uno de los criterios de aceptación estaba mal para los exports y pedí quitar el código que los volvía a rellenar.
También decidí no controlar el inicio de esos eventos: normalmente va vacío, pero si un usuario le pone uno, será por una razón.
Entre PR y PR coordiné los merges y las re-aprobaciones, porque el repo descarta las aprobaciones cuando se actualiza la rama, y revisé en Heroku qué commits estaban en producción antes de cerrar cada story.

**R - Resultado.** Los cinco PRs se mergearon entre el 3 y el 18 de diciembre, sin migración de datos ni backfill: los eventos viejos se corrigen solos cuando cambia la fecha del lease.
Cuatro de las cinco stories ya están en producción al 21/12 y el último PR espera el deploy.
Métrica de impacto: [completar, por ejemplo cuántos commencement y expiration tenían inicio = fin según Metabase].

## Problema

Notice Start (`events.start_date`) era obligatorio. Cuando un contrato solo define un "no later than", Abstractor copiaba la misma fecha en Start y End,
y el cliente veía el mismo día como inicio y fin de la ventana. Ahora una fecha crítica puede tener solo deadline (`end_date`).

## Regla

```
Event#notice_start_date = start_date || end_date          (nunca nil: end_date es obligatorio)
Event.notice_start_date_node = COALESCE(start_date, end_date)    (equivalente SQL)
```

Donde hace falta "una fecha desde la cual empezar", un Start nulo se comporta como Start = End.
Donde solo se muestra el campo, un Start nulo se muestra vacío.

| Quién | Qué usa |
|---|---|
| Alertas (`EmailPreference#notification_dates`) | primera alerta = `notice_start_date - time_prior`; recurrencia hasta `end_date` |
| Digests (`digest_time_window`, `PortfolioDigest::Query`) | `notice_start_date` |
| Scopes / queries | `notice_start_date_node` |
| Exports Excel/CSV y PDF del abstract | `start_date` tal cual → celda vacía |
| UI y analytics | Start nulo se dibuja en el deadline; etiqueta "Notice Date" |

## PRs (todos con story en la epic)

| PR | Story | Qué hace |
|---|---|---|
| #11836 | 29590 | Columna `start_date` nullable (DB) |
| #11837 | 29589 | Modelo, alertas y emails con `notice_start_date` |
| #11838 | 29742 | GraphQL, API de Abstractor y CSV import aceptan Start nulo |
| #11839 | 29743 | UI y analytics muestran Start nulo |
| #12001 | 29761 | Los eventos commencement/expiration dejan de copiar la fecha del lease en Start |

Chore de seguimiento: SC-29762 (Jerry).

## Eventos de lease (commencement y expiration)

- Solo se crean/actualizan por `Events::BuildLeaseEvents` y `Events::UpdateLeaseEvents`, llamados desde `Leases::Build/Update`,
  `BrokerLeases::Build/Update` y GraphQL `create_broker_lease` / `update_broker_lease`.
- API y CSV import no pueden crearlos (`validate_lease_event_creation`, en `%i[import api]`). No pueden ser ancla ni anclarse a otro evento.
- Antes: `start_date = end_date = effective_date = fecha del lease`. Ahora: `start_date = nil`, `end_date = effective_date = fecha del lease`.
- `validate_lease_dates` corre cuando cambia `end_date` y la compara con la fecha del lease
  (commencement → `eventable.start_date`, expiration → `eventable.expiration_date`).
  Consecuencia: editar el Notice End de un lease event a mano se rechaza (también por API/MCP). El form lo deshabilita.
- Nada exige ya Start == End, ni el requisito de Start en eventos de lease. Start de un lease event no se controla.
- Sin backfill: los eventos viejos conservan Start = End hasta que cambia la fecha del lease; ahí `update_event` limpia el Start.
- Los exports muestran vacío para los nuevos; los viejos exportan Start = End hasta que se toquen.

## Puntos de entrada

- GraphQL `createEvent` / `updateEvent`, API de Abstractor y CSV import: Start puede venir nulo.
- UI: EventForm (Notice Start no requerido; Notice End deshabilitado para tipos de lease), tabla de eventos, analytics.
- Migración: ninguna aparte de la columna nullable.

## Relación con la epic 29248 (anchored dates)

Esta epic empezó después de 29248. Los eventos anclados calculan sus fechas con offsets (ver `2026-12-16-anchor-dates.md`);
el workaround de Abstractor de copiar el notice end en el notice start ya no hace falta para renovaciones.

## Abiertos

- #12001 mergeado el 2026-12-18 pero sin deploy: último deploy de código de prod = v1801 `9cf4bdef` (2026-12-16). Falta que Mike promueva staging.
  Después: SC-29761 a Completed.
- Caso borde de CodeRabbit (descartado): un lease event con ancla a una fecha del lease y start offset recupera Start por `calculate_anchored_dates`.
  Se entiende como intencional (el offset se puso a propósito).
- Metabase (lo hace Marcos): cuántos commencement/expiration tienen Start = End.
- `docs/optional-notice-start.md` (local, sin trackear) y la descripción de SC-29589 están desactualizados.
