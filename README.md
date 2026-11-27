# Proyecto 4 — Estimación de fuerzas articulares en rodilla con modelos predictivos desde variables clínicas

**Universidad Andrés Bello · Ingeniería en Automatización y Robótica · Línea 1 (Biorrobótica y Sistemas Inteligentes)**
Investigador: Vicente Andrés Jiménez Godoy

## Objetivo

Estimar el **pico de fuerza de contacto tibiofemoral durante la fase de apoyo de la marcha** (total y del compartimento
medial) a partir de variables disponibles en un registro clínico: edad, sexo, peso, altura y velocidad de marcha.
Se comparan regresión lineal, XGBoost y una red neuronal MLP.

Como la cohorte clínica OAI no contiene fuerza de contacto, los modelos se **entrenan** con un dataset público de marcha
con fuerza calculada por simulación musculoesquelética (Lavikainen et al., Zenodo 7253458) y se **aplican** a las rodillas
de OAI (estrategia A, sub-etapa 1.1).

## Estructura

El repositorio está ordenado por sub-etapa: cada carpeta contiene su informe, su notebook ejecutado y sus resultados.

```
proyecto-4-fuerzas-de-rodilla/
├── README.md                 ← descripción, cómo reproducir y bitácora
├── requirements.txt          ← versiones de Python y librerías
├── .gitignore                ← excluye datos de participantes
├── 1.1_estado_del_arte/      ← informe de la revisión bibliográfica (19 estudios)
├── 1.2_datos_oai/            ← informe, notebook ejecutado y salidas_1_2/ (resúmenes, sin datos por participante)
├── 1.3_modelos/              ← informe, notebook ejecutado, salidas_1_3/ y modelos_1_3/
└── 1.4_evaluacion/           ← notebook ejecutado, salidas_1_4/ y modelos_1_4/
```

| Sub-etapa | Informe | Notebook | Resultados |
|---|---|---|---|
| 1.1 Estado del arte | `Sub-etapa_1.1_Estado_del_arte_v2.docx` | — | — |
| 1.2 Datos OAI | `avance_1.2_v2.docx` | `etapa_1_2_oai.ipynb` | `salidas_1_2/` |
| 1.3 Modelos | `avance_1.3_v2.docx` | `etapa_1_3_modelos.ipynb` | `salidas_1_3/`, `modelos_1_3/` |
| 1.4 Evaluación | (en preparación) | `etapa_1_4_evaluacion.ipynb` | `salidas_1_4/`, `modelos_1_4/` |

## Cómo reproducir

1. Instalar Python 3.14 y las librerías de `requirements.txt` (`pip install -r requirements.txt`). Los notebooks de la
   1.3 y la 1.4 también instalan solos lo que falte.
2. **Datos OAI (no incluidos):** solicitar acceso en el NIMH Data Archive (NDA), colección 2343, y descargar las siete
   tablas indicadas en el notebook de la 1.2 en una carpeta `datos_oai/`.
3. **Datos de entrenamiento (no incluidos):** descargar los archivos de https://zenodo.org/records/7253458 en una
   carpeta `datos_lavikainen/`.
4. Ejecutar los notebooks en orden (1.2 → 1.3 → 1.4) con *Restart & Run All*, desde una misma carpeta de trabajo que
   contenga `datos_oai/` y `datos_lavikainen/`. Cada notebook busca solo las carpetas de datos y escribe sus resultados
   en `salidas_1_X/` y `modelos_1_X/` junto a ellas.

## Datos que NO se publican

Por el acuerdo de uso de datos de OAI/NDA no se suben datos de participantes:
`datos_oai/`, `salidas_1_2/oai_limpio_por_rodilla.csv` y `salidas_1_3/estimaciones_oai_por_rodilla_NO_COMPARTIR.csv`.
Tampoco se sube `datos_lavikainen/` (se descarga desde Zenodo). Todo esto está en `.gitignore`.

## Bitácora

Registro de avances, pendientes y decisiones. Fechas según la planificación del proyecto y las entregas y revisiones
documentadas.

### Semanas 1–2 (28-09 al 09-10-2026) · Sub-etapa 1.1: revisión del estado del arte
- **Avance:** búsqueda bibliográfica sobre estimación indirecta de cargas de rodilla.
- **Pendiente:** entrega del documento de síntesis (se entregó el 24-10).

### Semanas 3–4 (12-10 al 23-10-2026) · Sub-etapa 1.2: datos OAI
- **24-10:** entrega de la versión 1 de la 1.1 (10 estudios y tabla de variables).
- **Pendiente:** acceso a OAI y limpieza de datos.

### Semana 5 (26-10 al 30-10-2026)
- **30-10:** descarga del paquete NDA 1251247 (colección 2343, siete tablas clínicas y radiográficas).

### Semana 6 (02-11 al 06-11-2026)
- **01-11 · Revisión de avance 1:** la 1.1 requiere más estudios sobre fuerza de contacto, desempeño de cada estudio y
  definir el origen de la variable objetivo.
- **03-11:** entrega de la versión 1 de la 1.2 (9.592 rodillas de 4.796 participantes, 20 variables, notebook EDA).
- **Decisión:** trabajar por rodilla y validar agrupando por participante (las dos rodillas no son independientes).

### Semana 7 (09-11 al 13-11-2026) · Sub-etapa 1.3: modelos
- **07-11 · Revisión de avance 2:** la fuerza isométrica no es fuerza de contacto; recuperar el HKA; reportar subcohortes;
  justificar rangos; reproducibilidad.
- **09-11:** entrega de la 1.1 versión 2 (19 estudios, estrategias para la variable objetivo) y de la 1.2 versión 2
  (HKA desde el seguimiento en 77,9% de las rodillas, subcohortes, signo del FTA, rangos justificados).
- **Decisión (con autorización del docente guía):** variable objetivo = pico de fuerza de contacto tibiofemoral total
  (principal) y medial (secundario) durante el apoyo de la marcha.
- **Decisión:** estrategia A. Entrenar con el dataset público de Lavikainen et al. (Zenodo 7253458, CC BY 4.0) usando
  solo entradas que existen en OAI, y aplicar a OAI.
- **Decisión:** implementar la MLP con scikit-learn en lugar de Keras (mismo tipo de red; evita incompatibilidades de
  TensorFlow con Python 3.14).
- **12-11:** entrega de la 1.3 (informe y notebook). Resultado: R² en validación cruzada por sujeto ≈ 0,58 (total) y
  ≈ 0,52 (medial); la regresión lineal rinde igual que la MLP y mejor que XGBoost.

### Semanas 8–9 (16-11 al 27-11-2026) · Sub-etapa 1.4: evaluación
- **Revisión de avance 3:** 1.1 y 1.2 aprobables; 1.3 en plazo con observaciones menores; repositorio pendiente.
- **26-11:** informe de la 1.3 versión 2 (número de sujetos, denominadores de extrapolación, decisión sobre el HKA,
  protocolo de velocidad, definición del NRMSE, uso descriptivo de las estimaciones en OAI).
- **26-11:** notebook de la 1.4: validación cruzada anidada por sujeto, desempeño por sujeto, sensibilidad al protocolo
  de velocidad e importancia de variables.
- **26-11:** creación de este repositorio.
- **Pendiente:** informe de la 1.4; actualizar el documento del proyecto (entrenamiento externo, MLP con scikit-learn,
  validación de la Etapa 2).

## Fuentes adicionales usadas (además de las del documento del proyecto)

- Lavikainen J. et al. (2022). *Dataset of knee joint contact force peaks and corresponding subject characteristics
  from 4 open datasets.* Zenodo. https://doi.org/10.5281/zenodo.7253458 (y los cuatro datasets originales: Schreiber y
  Moissenet 2019; Fukuchi et al. 2018; Horst et al. 2019; Camargo et al. 2021).
- Osteoarthritis Initiative. *OAI Examination Measures and Frequency.* NIMH Data Archive.
  https://nda.nih.gov/static/docs/ExamMeasures.pdf
- Las 19 referencias del estado del arte están en el informe de la sub-etapa 1.1.

## Citar

Si usa este código, cite el dataset de entrenamiento y los cuatro datasets originales, y la Osteoarthritis Initiative
según sus condiciones de uso.
