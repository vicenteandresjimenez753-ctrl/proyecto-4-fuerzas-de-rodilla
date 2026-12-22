# Entrega final – Práctica I

**Proyecto 4, Línea 1 (Biorrobótica y Sistemas Inteligentes):** estimación de fuerzas articulares en rodilla con modelos predictivos desde variables clínicas.

- **Estudiante:** Vicente Andrés Jiménez Godoy, Ingeniería Civil Eléctrica, UNAB
- **Supervisor:** Ing. Ángel Custodio Ruiz
- **Período de la práctica:** 28-09-2026 al 11-12-2026

Esta carpeta reúne en un solo lugar la versión final de cada entrega, para revisar que el trabajo esté completo. Los documentos están en Word (.docx) y el código en notebooks de Jupyter (.ipynb). Las salidas y los modelos entrenados no se duplican aquí: están en las carpetas de cada sub-etapa del repositorio, y la tabla enlaza a ellas.

## Contenido

| Carpeta | Archivo | Qué es |
|---|---|---|
| `0_informes_practica/` | `Informe_Practica_I_100_horas.docx` | Informe de las primeras 100 horas (plantilla ICE) |
| | `Informe_Practica_I_FINAL.docx` | Informe final de la Práctica I (plantilla ICE) |
| `1.1_estado_del_arte/` | `Sub-etapa_1.1_Estado_del_arte_v2.docx` | Síntesis bibliográfica de 19 estudios y tabla de variables predictoras |
| `1.2_datos_oai/` | `avance_1.2_v2.docx` | Informe de obtención y preparación de datos OAI (9.592 rodillas, 20 variables) |
| | `etapa_1_2_oai.ipynb` | Notebook ejecutado: limpieza de datos y análisis exploratorio (EDA) |
| | [`salidas_1_2/`](../1.2_datos_oai/salidas_1_2) | Figuras y tablas generadas por el notebook (ya en el repositorio) |
| `1.3_modelos/` | `avance_1.3_v2.docx` | Informe de implementación de modelos (regresión lineal, XGBoost, MLP) |
| | `etapa_1_3_modelos.ipynb` | Notebook ejecutado con los tres modelos |
| | [`salidas_1_3/`](../1.3_modelos/salidas_1_3), [`modelos_1_3/`](../1.3_modelos/modelos_1_3) | Resultados y modelos entrenados (ya en el repositorio) |
| `1.4_evaluacion/` | `avance_1.4_v2.docx` | Evaluación con validación cruzada anidada 5 × 5 × 3 e importancia de variables |
| | `etapa_1_4_evaluacion.ipynb` | Notebook ejecutado de la evaluación |
| | [`salidas_1_4/`](../1.4_evaluacion/salidas_1_4), [`modelos_1_4/`](../1.4_evaluacion/modelos_1_4) | Resultados y modelos entrenados (ya en el repositorio) |
| `1.5_articulo/` | `articulo_1.5_v2.docx` | Borrador del artículo metodológico en formato IEEE (versión 2) |

## Cómo reproducir

1. Instalar las dependencias: `pip install -r requirements.txt` (archivo en la raíz del repositorio).
2. Ejecutar los notebooks en orden: 1.2 → 1.3 → 1.4.

## Estado del proyecto

- **Etapa 1 (sub-etapas 1.1 a 1.5):** completa, revisada en las revisiones de avance 1 a 6.
- **Etapa 2 (wearable con sensor inercial y validación en terreno):** aún no iniciada.

## Datos que no se incluyen

- **Datos de OAI:** no se publican por su acuerdo de uso de datos (NIMH Data Archive). Se descargan con cuenta propia en https://nda.nih.gov/oai/
- **Datos de Lavikainen et al.:** se descargan desde su repositorio público en Zenodo.
- **Datos personales:** en los informes de práctica de esta carpeta se omitieron el RUN y el teléfono del estudiante. Las versiones completas, con firma, se entregan directamente al supervisor.
