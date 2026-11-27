# Registro — Sub-etapa 1.3 (implementación de modelos)

- Objetivo principal: pico de fuerza de contacto tibiofemoral total en la fase de apoyo de la marcha (N).
- Objetivo secundario: pico de fuerza de contacto del compartimento medial (N).
- Entrenamiento: Lavikainen et al. (2022), doi:10.5281/zenodo.7253458. Aplicación: OAI (sub-etapa 1.2).
- Entradas base: edad, sexo_m, peso_kg, altura_m, vel_marcha_20m · semilla 42

1. [total] 2914 ensayos de 158 sujetos (0 filas incompletas descartadas). Velocidad mediana 1.35 m/s; pico mediano 2283 N = 3.38 ×PC.
2. [medial] 2904 ensayos de 158 sujetos (0 filas incompletas descartadas). Velocidad mediana 1.35 m/s; pico mediano 1592 N = 2.39 ×PC.
3. Pico de fuerza total mediano = 3.38 ×PC: dentro del rango plausible de 1,5–5 ×PC.
4. Comparación entrenamiento vs OAI: edad 0.0% fuera; sexo_m 0.0% fuera; peso_kg 15.8% fuera; altura_m 0.0% fuera; vel_marcha_20m 0.0% fuera.
5. [total] Entrenamiento: 2344 ensayos / 128 sujetos; prueba: 570 ensayos / 30 sujetos. Sin sujetos compartidos.
6. [medial] Entrenamiento: 2327 ensayos / 127 sujetos; prueba: 577 ensayos / 31 sujetos. Sin sujetos compartidos.
7. Validación cruzada: 5 pliegues por sujeto × 2 objetivos × 2 experimentos × 4 modelos.
8. 16 modelos entrenados, evaluados en prueba y guardados en modelos_1_3/.
9. [total/base] regresion_lineal: RMSE 53.0% menor que el nulo; R² CV 0.58 ± 0.11, prueba 0.72; r = 0.85, NRMSE = 0.14 (igual o mejor que el rango de Lavikainen 2023) → sin alertas
10. [total/base] xgboost: RMSE 48.8% menor que el nulo; R² CV 0.55 ± 0.09, prueba 0.67; r = 0.83, NRMSE = 0.15 (igual o mejor que el rango de Lavikainen 2023) → sin alertas
11. [total/base] mlp: RMSE 57.9% menor que el nulo; R² CV 0.57 ± 0.15, prueba 0.78; r = 0.88, NRMSE = 0.12 (igual o mejor que el rango de Lavikainen 2023) → sin alertas
12. [total/base_mas_alineacion] regresion_lineal: RMSE 53.4% menor que el nulo; R² CV 0.55 ± 0.14, prueba 0.73; r = 0.86, NRMSE = 0.14 (igual o mejor que el rango de Lavikainen 2023) → sin alertas
13. [total/base_mas_alineacion] xgboost: RMSE 53.1% menor que el nulo; R² CV 0.52 ± 0.08, prueba 0.72; r = 0.86, NRMSE = 0.14 (igual o mejor que el rango de Lavikainen 2023) → ALERTA: R² de prueba fuera de CV ± 2 DE (brecha +0.20)
14. [total/base_mas_alineacion] mlp: RMSE 54.9% menor que el nulo; R² CV 0.49 ± 0.21, prueba 0.74; r = 0.87, NRMSE = 0.13 (igual o mejor que el rango de Lavikainen 2023) → sin alertas
15. [medial/base] regresion_lineal: RMSE 34.9% menor que el nulo; R² CV 0.52 ± 0.09, prueba 0.51; r = 0.73, NRMSE = 0.22 (igual o mejor que el rango de Lavikainen 2023) → sin alertas
16. [medial/base] xgboost: RMSE 23.5% menor que el nulo; R² CV 0.48 ± 0.10, prueba 0.33; r = 0.58, NRMSE = 0.25 (igual o mejor que el rango de Lavikainen 2023) → sin alertas
17. [medial/base] mlp: RMSE 36.1% menor que el nulo; R² CV 0.50 ± 0.09, prueba 0.53; r = 0.74, NRMSE = 0.21 (igual o mejor que el rango de Lavikainen 2023) → sin alertas
18. [medial/base_mas_alineacion] regresion_lineal: RMSE 35.0% menor que el nulo; R² CV 0.51 ± 0.08, prueba 0.52; r = 0.73, NRMSE = 0.22 (igual o mejor que el rango de Lavikainen 2023) → sin alertas
19. [medial/base_mas_alineacion] xgboost: RMSE 27.9% menor que el nulo; R² CV 0.50 ± 0.08, prueba 0.40; r = 0.64, NRMSE = 0.24 (igual o mejor que el rango de Lavikainen 2023) → sin alertas
20. [medial/base_mas_alineacion] mlp: RMSE 31.9% menor que el nulo; R² CV 0.45 ± 0.09, prueba 0.47; r = 0.69, NRMSE = 0.23 (igual o mejor que el rango de Lavikainen 2023) → sin alertas
21. OAI: 9378 de 9592 rodillas con entradas base completas; 15.4% con al menos una entrada fuera del rango de entrenamiento.
22. Acuerdo entre modelos en OAI (correlación de las predicciones de fuerza total): lineal–XGBoost 0.86, lineal–MLP 0.97, XGBoost–MLP 0.88.
