# Radiografía Laboral

*Lo que no se ve del absentismo por salud en España: quién falta, por qué, dónde y cómo actuar antes.*

Análisis exploratorio de datos (EDA) sobre las bajas laborales por salud en España.

> **¿Por dónde empiezo?** Por **[`memoria.ipynb`](memoria.ipynb)**: es la **versión limpia** del proyecto, de la pregunta a las conclusiones. El trabajo completo, paso a paso, está en [`notebooks/EDA_laboral_completo.ipynb`](notebooks/EDA_laboral_completo.ipynb). La presentación está en [`presentacion/`](presentacion/Presentacion-radiografia-laboral.pdf).

## Por qué este proyecto

Las bajas por salud costaron unos **18.413 millones de euros** en 2025, y esa factura la pagan empresas, mutuas y aseguradoras. Elegí este tema porque conozco bien el problema: antes de dedicarme a los datos trabajé **16 años como terapeuta ocupacional en reincorporación laboral**, y casi siempre llegaba cuando la baja ya estaba muy avanzada. Con este EDA quería ver con datos dónde, en quién y por qué se concentra el absentismo, para saber dónde se puede actuar antes.

## La pregunta

¿Quién falta al trabajo por salud, por qué y dónde? ¿Se concentra en pocas personas? ¿Cuánto se podría ahorrar actuando antes?

## Lo que he encontrado

- **Cada vez hay más bajas:** 9,2 millones de bajas por enfermedad común en 2025, un **12,8 % más** que en 2023, y suben en 49 de 52 provincias.
- **1 de cada 4** trabajadores faltó al trabajo por salud en el último año.
- El **1,6 %** de los trabajadores se lleva **la mitad** de todos los días de ausencia: son bajas de 150 días o más.
- Ese grupo tiene un **perfil claro:** problemas de **salud física y de salud mental**, muchas veces juntos. Con las dos a la vez se falta 34 días al año de media, frente a 4 sin ninguno.
- **Casi el doble** de trabajadores de baja en Canarias y Galicia (unos 70 por cada 1.000) que en Madrid (42). Y donde hay más bajas, son más cortas.
- La **industria** es el sector con más horas no trabajadas y más recaídas.
- **La oportunidad:** con un programa de incorporación al trabajo, reducir solo un 10 % los días de baja de quien repite supondría unos **1.188 millones de euros al año** (es un escenario).

## Hipótesis

| | Hipótesis | ¿Se cumple? |
|---|---|---|
| H1 | Cada vez hay más bajas | Sí |
| H2 | Hay diferencias entre comunidades y sectores | Sí |
| H3 | Los sobreesfuerzos son la primera causa de los accidentes con baja | No del todo: coincide con los golpes |
| H4 | Los problemas de salud física y de salud mental hacen faltar más | Sí |
| H5 | Unos pocos se llevan la mayoría de los días | Sí, y más de lo esperado |
| H6 | Las fuentes cuentan lo mismo por comunidad | En parte |

## Qué demuestra este proyecto

| Área | Qué he hecho |
|---|---|
| **Obtención de datos** | 4 fuentes oficiales con formatos distintos (CSV, Excel con varias hojas, microdatos `.tab`) |
| **Limpieza** | Datos sucios de verdad: códigos, filtros, valores perdidos, formato ancho a largo con `melt`, unión con `merge`, `concat` y SQL |
| **Integración** | Una tabla común por comunidad autónoma a partir de fuentes que no estaban pensadas para cruzarse |
| **Análisis** | Univariante, bivariante y multivariante, con visualizaciones en Matplotlib y Seaborn |
| **Estadística** | 6 hipótesis contrastadas (Pearson, Wilcoxon, Kruskal-Wallis, chi-cuadrado, Mann-Whitney) con p-valor y tamaño del efecto |
| **Negocio** | Conclusiones con números y una estimación del ahorro, contadas en una presentación para un público no técnico |

## Datos

Cuatro fuentes oficiales, todas de España:

| Fuente | Qué aporta | Tipo |
|---|---|---|
| [INE, tabla 6063](https://www.ine.es/jaxiT3/Tabla.htm?t=6063) (Encuesta Trimestral de Coste Laboral) | Horas no trabajadas por comunidad, sector y trimestre (2008-2026) | Agregados |
| [Seguridad Social, Estadística de Incapacidad Temporal 2023-2025](https://www.seg-social.es/wps/portal/wss/internet/EstadisticasPresupuestosEstudios/Estadisticas/EST45/EST46) | Bajas médicas por provincia: iniciadas, duración y bajas abiertas | Registros agregados |
| [Ministerio de Trabajo, Estadística de Accidentes de Trabajo 2025](https://www.mites.gob.es/estadisticas/eat/welcome.htm) | Forma del accidente y recaídas por sector | Agregados |
| [Ministerio de Sanidad, Encuesta de Salud de España 2023](https://www.sanidad.gob.es/estadisticas/microdatos.do) | Ausencia del trabajo, días y problemas de salud de cada persona | Microdatos anónimos |

**Salud física y salud mental.** Son dos variables que creo a partir de la Encuesta de Salud, con los nombres que usa la propia encuesta:

- **Salud física:** «Dolor de espalda crónico (lumbar)», «Dolor de espalda crónico (cervical)» o «Artrosis (excluyendo artritis)». No incluye todas las enfermedades físicas, solo estas tres.
- **Salud mental:** «Depresión» o «Ansiedad crónica».

En total, unas **187.000 filas** y más de **12 millones de datos**, unidos en una **tabla común** por comunidad autónoma. Son datos reales y anónimos.

## Cómo lo he hecho

1. **Ver los datos:** qué trae cada fuente, cuántos datos hay y de qué tipo es cada variable.
2. **Limpiar:** filtros, formatos, códigos, datos que faltan y outliers (que no quito, porque son bajas largas reales). Uno tablas con `merge`, `concat` y una query SQL, paso de formato ancho a largo con `melt` y guardo todo en CSV.
3. **Analizar:** univariante, bivariante y multivariante, con Matplotlib y Seaborn.
4. **Contrastar las hipótesis:** Pearson, Wilcoxon, Kruskal-Wallis, chi-cuadrado y Mann-Whitney, mirando siempre el p-valor **y** el tamaño del efecto.

## Tecnologías

Python 3.14 · pandas · NumPy · Matplotlib · Seaborn · SciPy · SQLite · Jupyter Notebook · VS Code

## Estructura

```
radiografia-laboral-eda/
├── README.md
├── requirements.txt                     librerías necesarias
├── .gitignore
├── memoria.ipynb                        VERSIÓN LIMPIA: resumen del proyecto, de la pregunta a las conclusiones
├── notebooks/
│   └── EDA_laboral_completo.ipynb       el trabajo completo: carga, limpieza, análisis y tests, paso a paso
├── presentacion/
│   ├── Presentacion-radiografia-laboral.pdf
│   └── Presentacion-radiografia-laboral.pptx
└── data/
    ├── raw/                             los 10 archivos tal cual los descargué de las fuentes oficiales
    └── processed/                       los 8 CSV limpios que genera el notebook completo (con la tabla común)
```

## Cómo ejecutarlo

1. Crear un entorno virtual e instalar las librerías:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate            # Windows  (en Mac/Linux: source .venv/bin/activate)
   pip install -r requirements.txt
   ```
2. Ejecutar `notebooks/EDA_laboral_completo.ipynb`: lee `data/raw`, limpia los datos y los guarda en `data/processed`.
3. Ejecutar `memoria.ipynb`: lee los datos limpios y resume el proyecto. Como `data/processed` ya está en el repositorio, también se puede ejecutar directamente.

## Limitaciones

- Los datos agregados dicen **dónde**, pero no **quién**; la encuesta es autodeclarada.
- Las relaciones son **asociaciones**, no causas.
- De la Seguridad Social solo hay datos comparables de 2023 a 2025.

## Siguiente paso

Este EDA continúa en **[Radar Laboral](https://github.com/Sheilalbgar/radar-laboral-ml)**, un proyecto de Machine Learning que detecta el riesgo de faltar al trabajo por salud para poder actuar antes.

## In short (English)

**Radiografía Laboral** is an exploratory data analysis of health-related absenteeism in Spain. It combines four official sources (INE, Social Security sick-leave statistics, Ministry of Labour accident statistics and the 2023 Spanish Health Survey microdata): about 187,000 rows cleaned and integrated into a common table by region.

Key findings:

- Sick-leave cases grew **12.8%** between 2023 and 2025 (9.2 million in 2025) and rose in 49 of 52 provinces.
- **1 in 4** workers missed work for health reasons in the last year.
- **1.6%** of workers account for **half** of all days of absence (leaves of 150+ days). They share a clear profile: chronic back pain or osteoarthritis together with depression or anxiety (34 days a year on average, versus 4 with neither).
- The Canary Islands and Galicia have almost **twice** as many workers on leave per 1,000 as Madrid, and industry has the most hours lost and the most relapses.
- Scenario: reducing by 10% the leave days of repeat cases would save about **€1.2 billion a year**.

Six hypotheses were tested (Pearson, Wilcoxon, Kruskal-Wallis, chi-square, Mann-Whitney), reporting both p-values and effect sizes. Start with [`memoria.ipynb`](memoria.ipynb), the clean version; the full step-by-step work is in [`notebooks/`](notebooks). The analysis continues in **Radar Laboral**, a Machine Learning project.

---

**Sheila Albarrán García** · [LinkedIn](https://www.linkedin.com/in/sheila-albarr%C3%A1n-garc%C3%ADa-77a861345/) · [GitHub](https://github.com/Sheilalbgar)
