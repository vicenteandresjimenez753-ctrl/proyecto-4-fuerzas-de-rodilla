# Proyecto 4 — Estimación de fuerzas articulares en rodilla con modelos predictivos desde variables clínicas

**Universidad Andrés Bello · Facultad de Ingeniería**
Proyecto de la Línea 1 de investigación (Biorrobótica y Sistemas Inteligentes), propuesto por el programa de Ingeniería en
Automatización y Robótica.

- **Investigador:** Vicente Andrés Jiménez Godoy, estudiante de Ingeniería Civil Eléctrica (Práctica I).
- **Docente guía:** Ángel Custodio Ruiz.

## Objetivo

Estimar el **pico de fuerza de contacto tibiofemoral durante la fase de apoyo de la marcha** (total y del compartimento
medial) a partir de variables disponibles en un registro clínico: edad, sexo, peso, altura y velocidad de marcha.
Se comparan regresión lineal, XGBoost y una red neuronal MLP.

Como la cohorte clínica OAI no contiene fuerza de contacto, los modelos se **entrenan** con un dataset público de marcha
con fuerza calculada por simulación musculoesquelética (Lavikainen et al., Zenodo 7253458) y se **aplican** a las rodillas
de OAI (estrategia A, sub-etapa 1.1).

**Resultado principal (sub-etapa 1.4):** la regresión lineal es el modelo seleccionado. R² por sujeto = 0,75 (fuerza
total) y 0,67 (medial) con validación cruzada anidada repetida. Ecuación final en unidades originales:

```
F_total [N] = 473,1 − 2,9·edad + 239,1·hombre + 35,9·peso − 1172,3·altura + 1049,6·velocidad
```

(edad en años; hombre = 1, mujer = 0; peso en kg; altura en m; velocidad de marcha en m/s; válida dentro del rango de
entrenamiento). Requisito para el wearable de la Etapa 2: medir la velocidad con desviación estándar ≤ 0,12 m/s.

## Estructura

Cada carpeta contiene **solo la versión vigente** de su informe, notebook y resultados. Las versiones anteriores quedan en
el historial de Git (pestaña *Commits*).

```
proyecto-4-fuerzas-de-rodilla/
├── README.md                 ← descripción, cómo reproducir y bitácora
├── requirements.txt          ← versiones de Python y librerías
├── .gitignore                ← excluye datos de participantes
├── 1.1_estado_del_arte/      ← informe de la revisión bibliográfica (19 estudios)
├── 1.2_datos_oai/            ← informe, notebook ejecutado y salidas_1_2/ (resúmenes, sin datos por participante)
├── 1.3_modelos/              ← informe, notebook ejecutado, salidas_1_3/ y modelos_1_3/
├── 1.4_evaluacion/           ← informe, notebook ejecutado, salidas_1_4/ y modelos_1_4/
├── 1.5_articulo/             ← borrador del artículo metodológico
└── entrega_final/            ← informes de Práctica I (sin datos personales) y un README que enlaza a cada sub-etapa
```

| Sub-etapa | Informe vigente | Notebook | Resultados | Estado |
|---|---|---|---|---|
| 1.1 Estado del arte | `Sub-etapa_1.1_Estado_del_arte_v2.docx` | — | — | Aprobada |
| 1.2 Datos OAI | `avance_1.2_v2.docx` | `etapa_1_2_oai.ipynb` | `salidas_1_2/` | Aprobada |
| 1.3 Modelos | `avance_1.3_v2.docx` | `etapa_1_3_modelos.ipynb` | `salidas_1_3/`, `modelos_1_3/` | Aprobada |
| 1.4 Evaluación | `avance_1.4_v2.docx` | `etapa_1_4_evaluacion.ipynb` | `salidas_1_4/`, `modelos_1_4/` | Aprobada |
| 1.5 Artículo | `articulo_1.5_v2.docx` | — | — | Versión 2, con la autoría en formato IEEE |

## Cómo reproducir

1. Instalar Python 3.14 y las librerías de `requirements.txt` (`pip install -r requirements.txt`). Los notebooks de la
   1.3 y la 1.4 también instalan solos lo que falte.
2. **Datos OAI (no incluidos):** solicitar acceso en el NIMH Data Archive (NDA), colección 2343, y descargar las siete
   tablas indicadas en el notebook de la 1.2 en una carpeta `datos_oai/`.
3. **Datos de entrenamiento (no incluidos):** descargar los archivos de https://zenodo.org/records/7253458 en una
   carpeta `datos_lavikainen/`.
4. Ejecutar los notebooks en orden (1.2 → 1.3 → 1.4) con *Restart & Run All*, desde una misma carpeta de trabajo que
   contenga `datos_oai/` y `datos_lavikainen/`. Cada notebook busca solo las carpetas de datos y escribe sus resultados
   en `salidas_1_X/` y `modelos_1_X/` junto a ellas. La sección 9 del notebook de la 1.4 (validación cruzada repetida)
   tarda entre 20 y 60 minutos.

## Datos que NO se publican

Por el acuerdo de uso de datos de OAI/NDA no se suben datos de participantes:
`datos_oai/`, `salidas_1_2/oai_limpio_por_rodilla.csv` y `salidas_1_3/estimaciones_oai_por_rodilla_NO_COMPARTIR.csv`.
Tampoco se sube `datos_lavikainen/` (se descarga desde Zenodo). Todo esto está en `.gitignore`.
Los documentos con datos personales del investigador tampoco se suben: los informes de práctica de `entrega_final/` van
sin RUN ni teléfono.

## Bitácora

Registro de avances, pendientes y decisiones, con las fechas del trabajo realizado y de las entregas y revisiones
documentadas. El trabajo comenzó el 28-09-2026, según la planificación del proyecto. La entrega de la sub-etapa 1.1,
planificada para el 09-10, se hizo el 24-10 porque la búsqueda y la lectura de los estudios tomaron más tiempo.

### 28-09 al 23-10-2026 · Sub-etapa 1.1: revisión del estado del arte
- **Avance:** inducción al proyecto; creación de la cuenta en el NDA y solicitud de acceso a OAI; búsqueda bibliográfica
  y fichas de 10 estudios; tabla transversal de 11 variables predictoras; distinción entre KAM y fuerza de contacto.
- **24-10:** entrega de la versión 1 de la 1.1.

### 26-10 al 30-10-2026 · Inicio de la sub-etapa 1.2: datos OAI
- **Avance:** selección de las tablas clínicas de OAI necesarias.
- **30-10:** descarga del paquete NDA 1251247 (colección 2343, siete tablas clínicas y radiográficas) y primer script de
  inspección de columnas.

### 31-10 al 06-11-2026
- **01-11 · Revisión de avance 1:** la 1.1 requiere más estudios sobre fuerza de contacto, desempeño de cada estudio y
  definir el origen de la variable objetivo.
- **02-11:** entrega de la versión 1 de la 1.2 (9.592 rodillas de 4.796 participantes, 20 variables, notebook EDA).
- **Decisión:** trabajar por rodilla y validar agrupando por participante (las dos rodillas no son independientes).

### 07-11 al 13-11-2026 · Sub-etapa 1.3: modelos
- **07-11 · Revisión de avance 2:** la fuerza isométrica es fuerza muscular, no fuerza de contacto; recuperar el HKA;
  reportar subcohortes; justificar rangos; reproducibilidad.
- **09-11:** entrega de la 1.1 versión 2 (19 estudios, estrategias para la variable objetivo) y de la 1.2 versión 2
  (HKA desde el seguimiento en 77,9% de las rodillas, subcohortes, signo del FTA, rangos justificados).
- **Decisión (con autorización del docente guía):** variable objetivo = pico de fuerza de contacto tibiofemoral total
  (principal) y medial (secundario) durante el apoyo de la marcha.
- **Decisión:** estrategia A. Entrenar con el dataset público de Lavikainen et al. (Zenodo 7253458, CC BY 4.0) usando
  solo entradas que existen en OAI, y aplicar a OAI.
- **Decisión:** implementar la MLP con scikit-learn en lugar de Keras (mismo tipo de red; evita incompatibilidades de
  TensorFlow con Python 3.14).
- **12-11:** entrega de la 1.3 (informe y notebook). R² en validación cruzada por sujeto ≈ 0,58 (total) y ≈ 0,52
  (medial); la regresión lineal rinde igual que la MLP y mejor que XGBoost.

### 16-11 al 27-11-2026 · Sub-etapa 1.4: evaluación
- **Revisión de avance 3:** 1.1 y 1.2 aprobadas; 1.3 con observaciones menores; repositorio pendiente.
- **26-11:** informe de la 1.3 versión 2 (número de sujetos, denominadores de extrapolación, decisión sobre el HKA,
  protocolo de velocidad, definición del NRMSE, uso descriptivo de las estimaciones en OAI).
- **26-11:** notebook de la 1.4 (validación cruzada anidada por sujeto, desempeño por sujeto, sensibilidad a la velocidad,
  importancia de variables) y creación de este repositorio.

### 28-11 al 04-12-2026 · Sub-etapas 1.4 y 1.5
- **29-11:** informe de la 1.4 versión 1.
- **Decisión:** se selecciona la regresión lineal (desempeño equivalente, estabilidad con pocos datos, extrapolación e
  interpretabilidad).
- **02-12:** primer borrador del artículo metodológico (español, formato IEEE a dos columnas).

### 05-12 al 09-12-2026 · Versión 2 de la 1.4 y del artículo
- **Revisión de avance 4:** 1.4 aprobada con ajustes menores; el artículo requiere una versión 2.
- **06-12:** 1.4 versión 2: validación cruzada anidada repetida (5 × 5 × 3), importancia con la fuerza en veces el peso
  corporal, ecuación en unidades originales con IC 95% y requisito de precisión de la velocidad (σ ≤ 0,12 m/s).
- **06-12:** artículo versión 2 (los 8 puntos de la revisión 4) y repositorio público.
- **Decisión:** la validación de la Etapa 2 se centrará en la velocidad de marcha medida por el wearable frente a una
  referencia cronometrada (desviación estándar ≤ 0,12 m/s y sesgo cuantificado).
- **07-12 · Revisión de avance 5:** Etapa 1 técnicamente completa; ordenar el repositorio, actualizar este README y
  corregir el informe de Práctica I (100 horas).
- **09-12:** limpieza del repositorio (una sola versión vigente por carpeta, sin duplicados), README al día y autoría del
  artículo en formato IEEE.
- **09-12:** informe de Práctica I (100 horas) corregido y entregado. No se publica en este repositorio porque contiene
  datos personales.

### 10-12 al 23-12-2026 · Cierre de la Etapa 1
- **10-12 · Revisión de avance 6:** 11 de 16 observaciones cumplidas; quedan detalles de nombres y copias en el
  repositorio y la fecha de la revisión 5 en esta bitácora.
- **14-12:** eliminación de las copias de la 1.2 que quedaban en `1.3_modelos/`, `fig_por_grado_kl.png` movida a
  `salidas_1_3/`, nombres sin espacios y carpeta `1.5_articulo/`.
- **22-12:** entrega final: carpeta con los informes y notebooks de 1.1 a 1.5 y los dos informes de Práctica I, enviada
  al docente guía, y carpeta `entrega_final/` en este repositorio.
- **23-12 · Revisión de avance 7:** Etapa 1 lista para cerrar. Se retiran de la entrega los datos de participantes de OAI
  que se habían copiado por error, se reemplaza el artículo de `1.5_articulo/` por la versión con la autoría corregida,
  `entrega_final/` queda solo con los informes de práctica, se corrige el informe final y se agrega la sección
  *Traspaso a la Etapa 2*.
- **Etapa 1 cerrada (23-12-2026).** Pendientes que pasan a la Etapa 2: confirmar con el docente guía el orden de autores,
  la revista de destino y el idioma del artículo; diseñar y construir el wearable, y validar la velocidad de marcha.

## Traspaso a la Etapa 2

**Modelo final (regresión lineal, sub-etapa 1.4):**

```
F_total [N] = 473,1 − 2,9·edad + 239,1·hombre + 35,9·peso − 1172,3·altura + 1049,6·velocidad
```

- **Rango de validez:** edad 19–84 años, peso 45–98 kg, altura 1,47–1,99 m y velocidad de marcha 0,2–2,4 m/s. Fuera de
  ese rango la estimación es una extrapolación. En OAI, el 15,4% de las rodillas queda fuera, casi todas por un peso
  superior a 98 kg.
- **Requisito para el wearable:** medir la velocidad de marcha con una desviación estándar del error de 0,12 m/s o menor,
  con el sesgo medido y corregido. Cada 0,1 m/s de error cambia la fuerza total estimada en unos 105 N.
- **Limitaciones conocidas:**
  - población de entrenamiento sana y relativamente joven, sin artrosis;
  - fuerza de contacto obtenida por simulación musculoesquelética, no medida directamente;
  - velocidad de marcha medida con protocolos distintos en el conjunto de entrenamiento (laboratorio) y en OAI
    (caminata cronometrada de 20 m);
  - el modelo no incluye la alineación de la extremidad, por lo que no describe diferencias asociadas a la artrosis.
- **Acceso a datos:** el siguiente investigador debe tramitar **su propio acceso a OAI** en el NIMH Data Archive
  (https://nda.nih.gov/oai/). No se le entregan datos de participantes; los archivos de OAI se regeneran ejecutando el
  notebook de la 1.2 con esa cuenta. El conjunto de Lavikainen et al. se descarga desde Zenodo.

## Fuentes adicionales usadas (además de las del documento del proyecto)

- Lavikainen J. et al. (2022). *Dataset of knee joint contact force peaks and corresponding subject characteristics
  from 4 open datasets.* Zenodo. https://doi.org/10.5281/zenodo.7253458 (y los cuatro datasets originales: Schreiber y
  Moissenet 2019; Fukuchi et al. 2018; Horst et al. 2019; Camargo et al. 2021).
- Osteoarthritis Initiative. *OAI Examination Measures and Frequency.* NIMH Data Archive.
  https://nda.nih.gov/static/docs/ExamMeasures.pdf
- Las 19 referencias del estado del arte están en el informe de la sub-etapa 1.1, y las 27 del artículo, en su sección
  de referencias.

## Citar

Si usa este código, cite el dataset de entrenamiento y los cuatro datasets originales, y la Osteoarthritis Initiative
según sus condiciones de uso.
