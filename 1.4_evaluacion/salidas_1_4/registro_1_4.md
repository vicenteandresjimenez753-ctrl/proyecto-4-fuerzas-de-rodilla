# Registro — Sub-etapa 1.4 (evaluación y análisis de variables)

- Entradas: edad, sexo_m, peso_kg, altura_m, vel_marcha_20m · semilla 42 · CV anidada 5×3 por sujeto
- NRMSE = RMSE / media del objetivo (misma definición que Lavikainen et al., 2023)

1. [total] 2914 ensayos, 158 sujetos distintos (dataset + índice de sujeto): {'Camargo': 21, 'Fukuchi': 42, 'Horst': 54, 'Schreiber': 41}. Ensayos por sujeto: mediana 18, rango 2–39.
2. [medial] 2904 ensayos, 158 sujetos distintos (dataset + índice de sujeto): {'Camargo': 21, 'Fukuchi': 42, 'Horst': 54, 'Schreiber': 41}. Ensayos por sujeto: mediana 18, rango 2–38.
3. [total] Partición igual a la 1.3: entrenamiento 128 sujetos / prueba 30 sujetos.
4. [medial] Partición igual a la 1.3: entrenamiento 127 sujetos / prueba 31 sujetos.
5. Validación cruzada anidada (5 externos × 3 internos, por sujeto) en 5.3 min.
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
25. Validación cruzada anidada repetida: 5 repeticiones × 5 externos × 3 internos (semillas 42–46), 26.4 min.
26. [medial] mlp_ajustado (CV repetida): R² medio entre pliegues 0.50 (DE entre pliegues 0.07); R² agrupado por ensayo 0.52 ± 0.01; R² por sujeto 0.65 ± 0.01 (± = DE entre repeticiones).
27. [medial] regresion_lineal (CV repetida): R² medio entre pliegues 0.52 (DE entre pliegues 0.07); R² agrupado por ensayo 0.53 ± 0.01; R² por sujeto 0.67 ± 0.01 (± = DE entre repeticiones).
28. [medial] xgboost_ajustado (CV repetida): R² medio entre pliegues 0.54 (DE entre pliegues 0.08); R² agrupado por ensayo 0.55 ± 0.01; R² por sujeto 0.69 ± 0.01 (± = DE entre repeticiones).
29. [total] mlp_ajustado (CV repetida): R² medio entre pliegues 0.61 (DE entre pliegues 0.08); R² agrupado por ensayo 0.63 ± 0.01; R² por sujeto 0.73 ± 0.01 (± = DE entre repeticiones).
30. [total] regresion_lineal (CV repetida): R² medio entre pliegues 0.61 (DE entre pliegues 0.07); R² agrupado por ensayo 0.63 ± 0.01; R² por sujeto 0.75 ± 0.01 (± = DE entre repeticiones).
31. [total] xgboost_ajustado (CV repetida): R² medio entre pliegues 0.60 (DE entre pliegues 0.07); R² agrupado por ensayo 0.61 ± 0.02; R² por sujeto 0.70 ± 0.02 (± = DE entre repeticiones).
32. [medial] xgboost_ajustado − regresión lineal: ΔR² +0.019 ± 0.048; mejor que la lineal en 14 de 25 pliegues.
33. [total] xgboost_ajustado − regresión lineal: ΔR² -0.010 ± 0.042; mejor que la lineal en 10 de 25 pliegues.
34. [medial] mlp_ajustado − regresión lineal: ΔR² -0.016 ± 0.032; mejor que la lineal en 7 de 25 pliegues.
35. [total] mlp_ajustado − regresión lineal: ΔR² +0.001 ± 0.030; mejor que la lineal en 15 de 25 pliegues.
36. [medial] Regresión lineal, entrenamiento_128: R² medio entre pliegues 0.518 ± 0.014 entre semillas (rango 0.495–0.530).
37. [medial] Regresión lineal, todos_158: R² medio entre pliegues 0.526 ± 0.010 entre semillas (rango 0.509–0.535).
38. [total] Regresión lineal, entrenamiento_128: R² medio entre pliegues 0.610 ± 0.020 entre semillas (rango 0.577–0.625).
39. [total] Regresión lineal, todos_158: R² medio entre pliegues 0.643 ± 0.006 entre semillas (rango 0.634–0.649).
40. [total] Importancia con objetivo en ×PC (permutación, promedio de los 3 modelos): Velocidad de marcha 0.329 ×PC, Altura 0.036 ×PC, Sexo (hombre) 0.026 ×PC, Peso 0.019 ×PC, Edad 0.011 ×PC.
41. [total] Regresión lineal con objetivo en ×PC (CV repetida): R² medio entre pliegues 0.45; R² por sujeto 0.50.
42. [medial] Importancia con objetivo en ×PC (permutación, promedio de los 3 modelos): Velocidad de marcha 0.168 ×PC, Sexo (hombre) 0.014 ×PC, Edad 0.013 ×PC, Altura 0.001 ×PC, Peso -0.013 ×PC.
43. [medial] Regresión lineal con objetivo en ×PC (CV repetida): R² medio entre pliegues 0.35; R² por sujeto 0.46.
44. Ecuación: F_total [N] = 473.1 − 2.9·edad[años] + 239.1·hombre[0/1] + 35.9·peso[kg] − 1172.3·altura[m] + 1049.6·velocidad[m/s]
45. Ecuación: F_total [×PC] = 3.8991 − 0.0037·edad[años] + 0.3224·hombre[0/1] + 0.0045·peso[kg] − 1.6294·altura[m] + 1.5233·velocidad[m/s]
46. Ecuación: F_medial [N] = 353.2 − 3.2·edad[años] + 162.0·hombre[0/1] + 23.1·peso[kg] − 692.4·altura[m] + 692.8·velocidad[m/s]
47. Ecuación: F_medial [×PC] = 2.8476 − 0.0045·edad[años] + 0.2178·hombre[0/1] + 0.0006·peso[kg] − 1.0230·altura[m] + 1.0156·velocidad[m/s]
48. [total] Cada 0,1 m/s de error en la velocidad cambia la fuerza estimada en 105 N (0.152 ×PC; 4.6% de la mediana). Para que el RMSE por sujeto (270 N) no crezca más de un 10%, el wearable debe medir la velocidad con σ ≤ 0.118 m/s.
49. [medial] Cada 0,1 m/s de error en la velocidad cambia la fuerza estimada en 69 N (0.102 ×PC; 4.4% de la mediana). Para que el RMSE por sujeto (222 N) no crezca más de un 10%, el wearable debe medir la velocidad con σ ≤ 0.147 m/s.
