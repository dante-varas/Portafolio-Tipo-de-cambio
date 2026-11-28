# Resumen de los modelos de pronóstico

Este archivo resume lo que muestran `resultados/metricas.csv` y `resultados/pronostico_resultados.csv`, generados con `src/modelos.py`.

## 1. Comparación de modelos

Pronosticamos la variación % mensual del tipo de cambio a un mes. Los modelos se entrenan con 2013–2019 y se evalúan desde enero de 2020, reestimando cada 12 meses con ventana expansiva. La referencia es el modelo ingenuo (paseo aleatorio), que supone que el dólar no cambia.

| Modelo | RMSE | MAE | R² OOS (%) |
|---|---|---|---|
| Ingenuo | 3.061 | 2.445 | 0.000 |
| AR(1) | 3.063 | 2.440 | -0.148 |
| Ridge | 3.045 | 2.440 | 1.021 |
| Lasso | 3.063 | 2.455 | -0.150 |
| **Random Forest** | **2.917** | **2.288** | **9.199** |
| Gradient Boosting | 2.965 | 2.316 | 6.176 |

- RMSE y MAE están en puntos porcentuales de variación mensual. Mientras más bajos, mejor.
- R² OOS compara cada modelo con el ingenuo: si es positivo, el modelo se equivoca menos que el ingenuo.

**Lectura:**

- **Random Forest** es el mejor modelo: tiene el RMSE más bajo (2.917), el MAE más bajo (2.288) y reduce el error cuadrático en 9.199% frente al ingenuo.
- **Gradient Boosting** queda segundo, con un R² OOS de 6.176%.
- **AR(1) y Lasso** no le ganan al ingenuo (R² OOS negativo) y **Ridge** casi lo empata (1.021%). Con modelos lineales, el pasado del dólar y de sus determinantes casi no ayuda a anticiparlo, como es habitual en tipo de cambio.
- Que los modelos de árboles sí mejoren sugiere que la relación del dólar con el cobre, el índice dólar y el VIX no es lineal. La mejora existe, pero es moderada.

## 2. Pronóstico (`resultados/pronostico_resultados.csv`)

El archivo tiene 18 meses y cuatro columnas en pesos por dólar: `pred_modelo` (Random Forest), `pred_ingenuo`, `ic_inf` e `ic_sup` (intervalo de 95%).

- **2025-11-01 a 2026-10-01:** son los últimos 12 meses evaluados, donde se compara el pronóstico a un mes con el ingenuo. En 2026-10-01 el modelo pronosticaba 959.3 y el ingenuo 947.3; el dólar observado de ese mes fue 982.3.
- **2026-11-01 a 2027-04-01:** es la proyección. Desde el último dato observado (982.3 en octubre de 2026), el Random Forest pronostica 998.7 para noviembre, una subida cercana a 1.7%, mientras el ingenuo se queda en 982.3.
- **Proyección plana:** desde el segundo mes se mantiene el valor de 998.7, porque no hay datos nuevos de los predictores para seguir pronosticando.
- **Bandas que se abren:** el intervalo de 95% va de 942.6–1054.9 en noviembre de 2026 a 861.2–1136.3 en abril de 2027. Se amplía con la raíz del horizonte, porque mientras más lejos está el mes, más incertidumbre hay.

**Conclusión:** el pronóstico central apunta a un dólar algo más alto en el corto plazo, pero el intervalo es amplio. Para decidir conviene mirar el rango y no solo el punto central.
