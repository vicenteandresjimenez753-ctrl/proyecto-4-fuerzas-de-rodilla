# Registro — Sub-etapa 1.4 (evaluación y análisis de variables)

- Entradas: edad, sexo_m, peso_kg, altura_m, vel_marcha_20m · semilla 42 · CV anidada 5×3 por sujeto
- NRMSE = RMSE / media del objetivo (misma definición que Lavikainen et al., 2023)

1. [total] 2914 ensayos, 158 sujetos distintos (dataset + índice de sujeto): {'Camargo': 21, 'Fukuchi': 42, 'Horst': 54, 'Schreiber': 41}. Ensayos por sujeto: mediana 18, rango 2–39.
2. [medial] 2904 ensayos, 158 sujetos distintos (dataset + índice de sujeto): {'Camargo': 21, 'Fukuchi': 42, 'Horst': 54, 'Schreiber': 41}. Ensayos por sujeto: mediana 18, rango 2–38.
3. [total] Partición igual a la 1.3: entrenamiento 128 sujetos / prueba 30 sujetos.
4. [medial] Partición igual a la 1.3: entrenamiento 127 sujetos / prueba 31 sujetos.
5. Validación cruzada anidada (5 externos × 3 internos, por sujeto) en 4.9 min.
6. [medial] mlp_ajustado: R² por sujeto 0.65 (por ensayo 0.51); r por sujeto 0.81; NRMSE por sujeto 0.14.
7. [medial] regresion_lineal: R² por sujeto 0.68 (por ensayo 0.53); r por sujeto 0.83; NRMSE por sujeto 0.13.
8. [medial] xgboost_ajustado: R² por sujeto 0.70 (por ensayo 0.56); r por sujeto 0.84; NRMSE por sujeto 0.13.
9. [total] mlp_ajustado: R² por sujeto 0.72 (por ensayo 0.62); r por sujeto 0.85; NRMSE por sujeto 0.12.
10. [total] regresion_lineal: R² por sujeto 0.74 (por ensayo 0.62); r por sujeto 0.86; NRMSE por sujeto 0.12.
11. [total] xgboost_ajustado: R² por sujeto 0.67 (por ensayo 0.59); r por sujeto 0.82; NRMSE por sujeto 0.13.
12. [total] Hiperparámetros elegidos para xgboost: {'learning_rate': 0.03, 'max_depth': 2, 'min_child_weight': 5, 'n_estimators': 200}
13. [total] Hiperparámetros elegidos para mlp: {'alpha': 0.001, 'hidden_layer_sizes': (32, 16)}
14. [medial] Hiperparámetros elegidos para xgboost: {'learning_rate': 0.03, 'max_depth': 2, 'min_child_weight': 5, 'n_estimators': 200}
15. [medial] Hiperparámetros elegidos para mlp: {'alpha': 0.001, 'hidden_layer_sizes': (32, 16)}
16. Rango de velocidad habitual en OAI (p5–p95): 0.97–1.68 m/s.
17. [total] completo: 158 sujetos / 2914 ensayos; regresión lineal R² 0.65 ± 0.05, r 0.81.
18. [total] A_un_ensayo_por_sujeto: 158 sujetos / 158 ensayos; regresión lineal R² 0.68 ± 0.05, r 0.85.
19. [total] B_rango_velocidad_OAI: 158 sujetos / 2196 ensayos; regresión lineal R² 0.61 ± 0.07, r 0.79.
20. [medial] completo: 158 sujetos / 2904 ensayos; regresión lineal R² 0.53 ± 0.10, r 0.73.
21. [medial] A_un_ensayo_por_sujeto: 158 sujetos / 158 ensayos; regresión lineal R² 0.56 ± 0.08, r 0.77.
22. [medial] B_rango_velocidad_OAI: 158 sujetos / 2190 ensayos; regresión lineal R² 0.50 ± 0.06, r 0.73.
23. [total] Orden de importancia (permutación, promedio de los 3 modelos): Peso 315 N, Velocidad de marcha 222 N, Altura 31 N, Sexo (hombre) 21 N, Edad 12 N.
24. [medial] Orden de importancia (permutación, promedio de los 3 modelos): Peso 162 N, Velocidad de marcha 104 N, Sexo (hombre) 12 N, Edad 10 N, Altura 3 N.
