# casoclaro-noticias

Noticias para refugiados explicadas en lenguaje sencillo. La app **CasoClaro** lee el archivo
`noticias.json` de este repositorio para mostrar:

- **Noticias explicadas** (`items`): qué pasó, qué significa, a quién afecta, qué NO cambia,
  qué hacer y fuentes.
- **Estado de la política de detención** (`detention`): si hoy una corte frena o no la política de
  detener a refugiados sin green card. La pantalla "¿Me puede detener ICE?" de la app usa este dato.

Se actualiza a diario. Es información general, no asesoría legal.

## Formato

- `updated`: fecha de la última actualización (AAAA-MM-DD).
- `items[]`: `id` único, `date`, `level` (`alert`, `good`, `info`), `category`
  (`court`, `uscis`, `ice`, `policy`, `law`, `other`), `title`, `summary`, `whatItMeans`,
  `whoIsAffected[]`, `whatDoesNotChange[]`, `whatToDo[]`, `sources[]` (`name`, `url`) y campos
  opcionales en inglés terminados en `En`.
- `detention`: `updated`, `policyStatus` (`vacated`, `blocked`, `in_effect`, `stayed`),
  `headline`, `explanation`, `otherGrounds[]`, `releaseNote`, `helpEmail`, `sources[]`.
- `stats`: estadísticas trimestrales de USCIS del I-485 por categoría. `updated`, `period`,
  `categories[]` (`id`: `refugee`, `asylum`, `family`, `employment`, `cuban`, `other`; `name`,
  `received`, `approved`, `denied`, `pending`, `medianMonths`, `prevMedianMonths`,
  `prevApprovalPct`, `prevPeriod`), `offices[]` (`name`, `pending`, `approved`, `denied`,
  `prevPending`), `reinterview[]`, `notes[]`, `sources[]`.
- `noitDays`: días que tiene hoy un refugiado para responder un aviso de intención de terminar su estatus (NOIT), según la regla vigente (30 mientras la corte frene la regla de 10 días).
- `items[].impact[]` (opcional): reglas de "Cómo afecta tu situación actual". Cada regla tiene
  `whenAll[]`, `whenAny[]`, `whenNone[]` (marcas de la situación del usuario), `action`
  (`calm`, `check`, `lawyer`, `urgent`), `text` y `textEn`. La app usa la primera que coincide.
  Marcas: `refugee`, `asylee`, `green_card`, `over_one_year`, `i485_filed`, `i485_pending`,
  `i485_denied`, `i485_approved`, `biometrics_done`, `interview_scheduled`, `rfe_open`,
  `noid_open`, `noit_open`, `in_court`, `crime`, `missed`, `reinterview`, `unsure`,
  `answers_missing`. Pon primero las reglas más graves.
