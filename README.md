# ⚖️ Calculadora de Plazos Legales Umerez

Esta aplicación es una herramienta especializada para el **cómputo automatizado de plazos procesales y administrativos** en el ámbito jurídico español. Ha sido diseñada para ofrecer a profesionales del derecho y ciudadanos un cálculo preciso basado en la normativa vigente.

## 🚀 Funcionamiento y Lógica Jurídica

La aplicación integra las reglas de cómputo establecidas en las principales leyes procesales y administrativas de España:

* **Ley 39/2015 (LPAC):** Para plazos administrativos.
* **Ley de Enjuiciamiento Civil (LEC):** Para plazos procesales civiles.
* **Ley de la Jurisdicción Contencioso-Administrativa (LJCA):** Para plazos en la vía contenciosa.

### 📌 El caso especial: Interposición de Recurso Contencioso

En esta modalidad, la aplicación aplica la regla específica para el plazo de **dos meses** de interposición del recurso contencioso-administrativo:

* **Agosto como paréntesis:** Según el art. 128.2 de la LJCA, durante el mes de agosto no corre el plazo para interponer el recurso contencioso-administrativo.
* **Cómputo:** Si el plazo comienza antes de agosto, el contador se "congela" el 31 de julio y se reanuda el 1 de septiembre. La aplicación realiza este salto automáticamente para asegurar que el vencimiento sea exacto.

---

## 🗂️ Calendarios de festivos: modelo por capas

Desde octubre de 2026 los festivos viven en la carpeta `festivos/` y se **componen por capas**:

```
calendario(lugar) = nacional ∪ ccaa/<comunidad> ∪ territorial/<provincia> ∪ local/<municipio>
```

| Carpeta / fichero | Contenido | Fuente |
|---|---|---|
| `festivos/nacional.csv` | Festivos estatales (2025–2027) | Art. 37.2 ET; resolución anual del BOE |
| `festivos/territorial/{araba,bizkaia,gipuzkoa,aran}.csv` | San Prudencio, San Ignacio, Festa d'Aran | BOPV, BOB, BOG, DOGC |
| `festivos/local/<municipio>.csv` | Festivos locales de las 431 cabeceras de partido judicial (y de los ~280 municipios vascos) | Boletines oficiales y portales de datos de cada comunidad; Open Data Euskadi, BOB y BOG. Cobertura por año en `festivos/COBERTURA.md` |
| `festivos/ccaa/<comunidad>.csv` | Festivos autonómicos de las 19 comunidades y ciudades autónomas | Decretos/órdenes anuales de cada comunidad (boletín oficial) |
| `festivos/insular/<isla>.csv` | Festivo insular de cada isla canaria | Decreto anual del Gobierno de Canarias |
| `festivos/lugares.json` | Índice de lugares seleccionables: las **431 cabeceras de partido judicial** de España (incluidas las 52 capitales de provincia) y las capas de cada una | Censo Judicial del Ministerio de Justicia (planta Ley 38/1988, nomenclátor 30/12/2025) |
| `festivos/fuentes/` | Documentos de origen: partidos judiciales y municipios del Censo Judicial, ICS de Open Data Euskadi, listas extraídas de los boletines | — |

Cada CSV tiene columnas `Fecha,Festividad,Fuente`. El módulo `festivos.py` resuelve nombres (`festivos.buscar("Donostia")`)
y compone el calendario (`festivos.fechas("getxo")`). Los CSV planos de la raíz (`bizkaia.csv`, `madrid.csv`…) se mantienen
por compatibilidad y, en el caso de Euskadi, se regeneran desde las capas con `herramientas/generar_planos.py`.

### Origen y estado de los datos

Los festivos se toman de boletines oficiales (BOE, boletines autonómicos y provinciales) y de portales de datos abiertos.
Ya no se descargan calendarios de webs privadas. Solo quedan, para **2025**, algunos festivos autonómicos derivados de los
antiguos calendarios provinciales de calendarioslaborales.com; así consta en la columna `Fuente` de cada fila.

| Año | Cabeceras con festivos locales | Observaciones |
|---|---:|---|
| 2025 | 249 de 431 | Varias comunidades sin festivos locales cargados |
| 2026 | 429 de 431 | Faltan Cerdanyola del Vallès y Haro; Medina del Campo es provisional (fuente no oficial) |
| 2027 | 429 de 431 | Faltan Berga y Vic («proposta no formulada» en la Ordre EMT/252/2026) |

Datos a 1 de enero de 2027. El detalle por comunidad está en `festivos/COBERTURA.md` y los boletines utilizados en
los informes de `festivos/fuentes/locales/`. Hay prevista una verificación final de 2027 para el 14 de enero de 2027.

**¿Por qué por municipio?** En los plazos procesales son inhábiles los festivos de la localidad donde tiene su sede el órgano
judicial (art. 182 LOPJ), de modo que el calendario correcto es el de la cabeza de partido judicial, no el de la provincia.

### Línea de comandos y Atajos de macOS

`plazo_cli.py` calcula un plazo desde la terminal o desde un Atajo, con la sede del órgano como parámetro:

```bash
python3 plazo_cli.py --inicio 2026-10-03 --duracion 10 --unidad dias --tipo habil --agosto-inhabil --navidad-inhabil --sede "Juzgado de Getxo"
```

Imprime una línea `Vence: YYYY-MM-DD (día)` que los Atajos extraen con una expresión regular. El atajo «Plazos a Expedientes»
pregunta la sede (por defecto Bilbao) y ejecuta este script desde el clon del repositorio en `/Users/umerez/Proyectos/calculadora_plazos/repo` (enlazado también en `/Users/umerez/Scripts/calculadora-plazos`);
actualizar los festivos del atajo es hacer `git pull` en esa carpeta.

### Actualización de los datos

Los festivos locales de 2027 se han ido incorporando en revisiones sucesivas (octubre, noviembre y diciembre de 2026),
a medida que se publicaban los boletines. Cada revisión guarda los CSV extraídos en `festivos/fuentes/` y reconstruye
las capas:

```bash
python3 herramientas/migrar_a_capas.py      # reconstruye festivos/ a partir de las fuentes
python3 tests/test_plazos.py                # casos de referencia
python3 herramientas/informe_cobertura.py   # regenera festivos/COBERTURA.md
```

---

## 🛠️ Instrucciones de Uso Paso a Paso

### 1. Configuración del Calendario y Procedimiento

* **Selecciona la sede del órgano:** una de las 431 cabeceras de partido judicial (las capitales de provincia aparecen primero). Cada cabecera lleva sus festivos estatales, autonómicos, insulares (Canarias) y locales desde fuentes oficiales; la cobertura por año está en `festivos/COBERTURA.md` y la aplicación avisa cuando falta alguno.
* **Tipo de Procedimiento:**
* *Administrativo:* Para trámites ante Ayuntamientos, Hacienda, etc.
* *Procesal Contencioso:* Para plazos dentro de un juicio ya iniciado.
* *Interposición Contencioso:* Específico para presentar el recurso inicial (aplica el salto de agosto en meses).



### 2. Introducción de Datos del Plazo

* **Fecha de Inicio:** Fecha de la notificación o publicación.
* **Unidad del Plazo:** Elige **Días** o **Meses**.
* **Tipo de Días:** Indica si son **Hábiles** (sin fines de semana ni festivos) o **Naturales** (se cuentan todos; si el último es inhábil, el vencimiento pasa al siguiente día hábil).

### 3. Cálculo y Resultados

* Haz clic en **"Calcular Vencimiento"**.
* **Detalle del Cómputo:** Revisa el desglose para ver qué días exactos se han considerado festivos o inhábiles (incluyendo los saltos de agosto o Navidad si procede).

---

## 4. Lógica de Cómputo en Agosto

La aplicación distingue automáticamente entre plazos por días y por meses cuando la notificación ocurre en agosto:

### 4.1. Plazo Procesal Estándar (LEC)
* **Días Hábiles:** Si se notifica en agosto, el plazo **comienza a contar el primer día hábil de septiembre**.
* **Meses:** Se computa de **fecha a fecha** desde el día de la notificación en agosto. (Ej: del 10 de agosto al 10 de septiembre). El resultado se traslada al primer hábil posterior si el día de vencimiento es festivo o fin de semana.

### 4.2. Interposición Contencioso (LJCA)
* **Regla Especial:** El mes de agosto no corre para el cómputo de meses. Si la notificación es en agosto, el cómputo mensual se inicia el **primer día hábil de septiembre**.

## 📅 Visualización de Resultados
Para mayor seguridad del usuario, el resultado final indica explícitamente el **día de la semana** (ej: *Lunes, 15/09/2025*), permitiendo verificar visualmente que el sistema ha evitado correctamente los fines de semana e inhábiles.


---

## ✒️ Autoría y Créditos

Este proyecto ha sido desarrollado por:

* **Esteban Umerez** (Ideación, lógica jurídica y desarrollo principal).
* Web oficial: [umerez.eu](https://umerez.eu)



**Asistencia técnica:**
Para el desarrollo del código y la optimización de la interfaz en Python/Streamlit, se ha contado con la asistencia de los modelos de inteligencia artificial **ChatGPT** (OpenAI) y **Gemini** (Google) en la versión 1.0, y de **Claude** (Anthropic) en la versión 1.1.

---

## ⚠️ Aviso Legal (Disclaimer)

Esta aplicación se ofrece bajo la modalidad **"as is" (tal cual)**, con una finalidad meramente informativa y de apoyo.

1. **Sin Responsabilidad:** El autor no se hace responsable de los posibles errores técnicos o de cálculo.
2. **Uso bajo cuenta y riesgo:** El autor no se responsabiliza de las decisiones legales adoptadas basándose en este cálculo.
3. **Contraste de datos:** Se recomienda contrastar los resultados con los calendarios oficiales de cada sede judicial o administrativa.


---

## Licencia

© 2025-2026 Esteban Umerez Argaia.

Salvo indicación en contrario, esta obra está bajo una licencia
[Creative Commons Atribución-NoComercial-CompartirIgual 4.0 Internacional (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es).

Los datos de festivos procedentes de terceros conservan las condiciones de reutilización de sus fuentes.

_Última actualización de los datos de festivos: 1 de enero de 2027 (ver `festivos/COBERTURA.md`)._
