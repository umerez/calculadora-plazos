# Revisión de festivos locales 2027 · 17-12-2026

Tarea programada de diciembre (Yoda). Material bruto, scripts y logs en `fuentes-brutas/locales-2026-12-17/<grupo>/` (fuera del repo). Esta vez la VM de Cowork no tenía las carpetas conectadas (el permiso quedó pendiente en el Mac), así que descarga, extracción, reconstrucción y tests se hicieron en el propio Mac por `osascript`.

## Boletines cargados

| Comunidad | Boletín | Cabeceras 2027 (antes → después) | Fichero |
|---|---|---|---|
| Cataluña | DOGC núm. 9816, 16/12/2026, Ordre EMT/252/2026, de 14 de desembre | 9 provisionales → 47/49 oficiales | `locales_2027_cataluna.csv` |
| Comunidad de Madrid | BOCM núm. 299, 14/12/2026, Resolución de 2/12/2026 de la DG de Trabajo | 1 provisional → 20/21 | `locales_2027_madrid.csv` |
| Castilla-La Mancha | DOCM núm. 241, 17/12/2026, Anuncio de 09/12/2026 [2026/8930] | 0 → 31/31 | `locales_2027_clm.csv` |
| Cantabria | BOC núm. 224, 20/11/2026, Resolución de 16/11/2026 (CVE-2026-9104) | 0 → 8/8 | `locales_2027_cantabria.csv` |
| Comunitat Valenciana | DOGV núm. 10508, 04/12/2026, Resolución de 25/11/2026 de la DG de Trabajo, Cooperativismo y Seguridad Laboral | 5 provisionales → 36/36 | `locales_2027_valenciana.csv` |
| Aragón | BOA núm. 230, 27/11/2026, Resolución de 13/11/2026 del Director General de Trabajo | 0 → 16/16 | `locales_2027_aragon.csv` |
| Navarra | BON núm. 243, 04/12/2026, Resolución 584/2026, de 19 de noviembre | 5 (solo 3-12) → 5 completas | `locales_2027_navarra.csv` |
| Andalucía | BOJA núm. 241, 16/12/2026, Resolución de 9/12/2026 (modifica la del BOJA 210) | 84 → 85/85 (Arcos: 5-8 y 29-9) | añadido a `locales_2027_andalucia.csv` |

Total de cabeceras con locales 2027: 283 → 427 de 431. Ninguna cifra de `COBERTURA.md` ha bajado. Tests: TODO CORRECTO, sin cambios en los tests.

## Filas provisionales sustituidas

Se han borrado 30 filas de 2027 (`[ayuntamiento]`/`[prensa]`), todas con la misma fecha que el boletín: Badalona, Barcelona, L'Hospitalet, Martorell, Girona, Lleida y Reus (`locales_g1`, ayuntamiento), Sabadell y Terrassa (`locales_g1`, prensa), Alcoy, Alicante, Novelda, Castelló de la Plana y València (`locales_g4`, prensa) y Madrid capital (`locales_g6`, prensa). Se conservan los finales de línea CRLF.

## Casos particulares

- **Berga y Vic**: la Ordre EMT/252/2026 dice «Proposta no formulada». Sin filas.
- **Vielha e Mijaran**: el municipio no tiene entrada propia en la Ordre (solo sus núcleos); se toma el núcleo de Vielha (8-9 y 8-10), como en 2026.
- **Cerdanyola del Vallès**: ya tiene 2027 (3-5 y 11-11). 2026 sigue sin propuesta (excepción).
- **Torrelaguna**: el BOCM 299 dice «No comunicado por el Ayuntamiento». Sin filas.
- **Cantabria**: la resolución salió el 20-11, un día después de la revisión de noviembre.
- **Baleares**: la única corrección posterior al BOIB 122 (BOIB 142, 7-11-2026) cambia Formentera (25-7 → 5-8), que no es cabecera. No hay cambios.
- **BOJA 241**: además de incluir Arcos, corrige Prado del Rey, Olula de Castro, Bornos, Niebla y La Rinconada y añade otros municipios; ninguno es cabecera.
- **DOGV 10499**: modifica el calendario local 2026 solo para Aín (no cabecera).

## Sin resolver (pasa a enero)

- **Toro 2027**: nada en el BOP de Zamora hasta el nº 146 (16-12-2026).
- **Villablino 2027** (segundo festivo) y **Sahagún 2027** (reverificación con el PDF): el buscador del BOP de León (`bop.dipuleon.es`) ha cambiado y la consulta por script devuelve «Error interno del servidor»; los PDF diarios llevan nombres aleatorios. Hay que hacerlo con el navegador.
- **Correcciones del DOG** y **BOCCE Extra 52**: el sumario del DOG se carga por JavaScript en `www.xunta.gal/diario-oficial-galicia/`; sin verificar.
- **Haro 2026** y **Medina del Campo 2026**: se quedan como excepción documentada (el año acaba en dos semanas).
