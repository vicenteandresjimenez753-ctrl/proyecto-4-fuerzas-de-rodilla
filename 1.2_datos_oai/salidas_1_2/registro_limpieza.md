# Registro de limpieza — Sub-etapa 1.2 (OAI vía NDA, visita V00; HKA desde el seguimiento)

Fuente: NDA colección 2343, paquete 1251247.

1. Se conservó solo la visita basal (V00) en todas las tablas.
2. Faltantes: vacío, prefijo '.', códigos centinela (-999, -888, -777…) y texto no numérico → NaN. Respuestas 'n: etiqueta' → n. Detalle en diagnostico_codificacion.csv.
3. Tabla por persona: 4796 participantes inscritos (oai_enrollee01).
4. kxr_sq: 3978 rodillas con más de una lectura en V00; resumidas con la mediana.
5. kxr_jsw: 272 rodillas con más de una lectura en V00; resumidas con la mediana.
6. xr_align: 0 rodillas con más de una lectura en V00; resumidas con la mediana.
7. Datos reorganizados por rodilla: 9592 rodillas de 4796 participantes.
8. HKA recuperado desde el seguimiento para 7475 de 9592 rodillas (77.9%); meses desde la basal → n rodillas: {12.0: 2903, 24.0: 2476, 36.0: 1776, 48.0: 320}. Se usó la primera visita disponible y la mediana si había varias lecturas.
9. Altura convertida de mm a metros.
10. IMC faltante completado con peso/altura² en 0 rodillas.
11. Ángulo HKA: mediana = -1.2°, se usa rango plausible (-20, 20).
12. Rango plausible edad: [45, 79] → 0 valores fuera de rango pasados a NaN.
13. Rango plausible imc: [15, 60] → 0 valores fuera de rango pasados a NaN.
14. Rango plausible peso_kg: [35, 200] → 0 valores fuera de rango pasados a NaN.
15. Rango plausible altura_m: [1.3, 2.1] → 0 valores fuera de rango pasados a NaN.
16. Rango plausible vel_marcha_20m: [0.3, 2.5] → 2 valores fuera de rango pasados a NaN.
17. Rango plausible ritmo_silla: [0.05, 2.0] → 0 valores fuera de rango pasados a NaN.
18. Rango plausible fuerza_extension_N: [10, 1500] → 0 valores fuera de rango pasados a NaN.
19. Rango plausible fuerza_flexion_N: [5, 1000] → 14 valores fuera de rango pasados a NaN.
20. Rango plausible alineacion_clinica_grados: [-30, 30] → 0 valores fuera de rango pasados a NaN.
21. Rango plausible flexo_grados: [-20, 60] → 0 valores fuera de rango pasados a NaN.
22. Rango plausible womac_dolor: [0, 20] → 0 valores fuera de rango pasados a NaN.
23. Rango plausible womac_rigidez: [0, 8] → 0 valores fuera de rango pasados a NaN.
24. Rango plausible womac_funcion: [0, 68] → 0 valores fuera de rango pasados a NaN.
25. Rango plausible womac_total: [0, 96] → 0 valores fuera de rango pasados a NaN.
26. Rango plausible grado_kl: [0, 4] → 0 valores fuera de rango pasados a NaN.
27. Rango plausible jsn_medial: [0, 3] → 0 valores fuera de rango pasados a NaN.
28. Rango plausible jsn_lateral: [0, 3] → 0 valores fuera de rango pasados a NaN.
29. Rango plausible mjsw_medial_mm: [0, 12] → 0 valores fuera de rango pasados a NaN.
30. Rango plausible hka_grados: [-20, 20] → 0 valores fuera de rango pasados a NaN.
31. Rango plausible fta_grados: [-20, 20] → 0 valores fuera de rango pasados a NaN.
32. Signo de fta_grados: ρ con estrechamiento medial = -0.54, con lateral = 0.45 → valores mayores = más valgo; valores menores (más negativos) = más varo. Mediana = -5.5°.
33. Signo de hka_grados: ρ con estrechamiento medial = -0.35, con lateral = 0.29 → valores mayores = más valgo; valores menores (más negativos) = más varo. Mediana = -1.2°.
34. Signo de alineacion_clinica_grados: ρ con estrechamiento medial = 0.12, con lateral = -0.11 → valores mayores = más varo; valores menores (más negativos) = más valgo. Mediana = 0.0°.
35. Variables descartadas por >40% de faltantes: ninguna.
36. Rodillas con todas las variables basales completas: 4926 de 9592 (51.4%); incluyendo además el HKA: 4232 (44.1%).
37. Outliers IQR (marcados, no eliminados): {'edad': 0, 'peso_kg': 52, 'imc': 82, 'vel_marcha_20m': 134, 'ritmo_silla': 230, 'alineacion_clinica_grados': 294, 'flexo_grados': 539, 'fuerza_extension_N': 148, 'fuerza_flexion_N': 166, 'womac_dolor': 356, 'womac_rigidez': 210, 'womac_funcion': 474, 'womac_total': 412, 'mjsw_medial_mm': 234, 'fta_grados': 224, 'hka_grados': 154, 'altura_m': 0}.
38. Subcohortes (participantes / rodillas): 2: 3284 / 6568; 1: 1390 / 2780; 3: 122 / 244.
