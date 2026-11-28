# Portafolio Tipo de Cambio

Proyecto semestral del curso **Ciencia de Datos para Economía (ICO09425)**, Universidad Diego Portales.

Construimos un **Monitor de Coyuntura y Proyección Macroeconómica** cuya variable objetivo es el **tipo de cambio observado (pesos por dólar)**. Los datos se descargan desde las APIs del Banco Central de Chile y de FRED, se guardan en una base SQLite, se consultan con SQL y se analizan en Python. En el Hito 3 agregamos el pronóstico fuera de muestra y un dashboard hecho en Python.

**Flujo de trabajo:** API → Python → SQLite → SQL → Python (análisis, modelos y dashboard)

---

## Pregunta

¿Cómo está hoy el tipo de cambio en Chile comparado con su historia, y se puede pronosticar a un mes mejor que con un paseo aleatorio usando el cobre, el índice dólar y el VIX?

---

## Estructura del repositorio

```
Portafolio-Tipo-de-cambio/
├── sql/
│   ├── chequeo.sql              # revisa que la carga esté completa
│   ├── consolidacion.sql        # crea la vista vista_monitor
│   └── consultas.sql            # consultas de resumen
├── src/
│   ├── config.py                # códigos y nombres de las series
│   ├── carga_db.py              # descarga los datos y crea coyuntura.db
│   ├── analisis_coyuntura.py    # gráficos de coyuntura
│   ├── modelos.py               # pronóstico fuera de muestra (Hito 3)
│   ├── Modelos_pronosticos.py   # versión alternativa con proyección iterativa
│   └── dashboard.py             # dashboard en Python (Hito 3)
├── figuras/                     # gráficos de coyuntura e interpretaciones.md
├── resultados/                  # metricas.csv, pronostico_resultados.csv y resumen_modelos.md
├── dashboard/                   # imagen del dashboard
├── requirements.txt             # librerías necesarias
├── .env.example                 # modelo para las credenciales
├── .gitignore                   # excluye .env, data/ y la base de datos
└── README.md
```

---

## Cómo ejecutar el proyecto

Los comandos en bloques se escriben en la terminal, en el orden indicado, desde la carpeta principal del repositorio.

### 1. Requisitos

- Python 3.12 o superior
- Una cuenta en la Base de Datos Estadísticos del Banco Central de Chile, con el acceso a la API activado

### 2. Clonar el repositorio

```
git clone https://github.com/dante-varas/Portafolio-Tipo-de-cambio.git
cd Portafolio-Tipo-de-cambio
```

### 3. Instalar las librerías

```
python -m pip install -r requirements.txt
```

### 4. Configurar las credenciales

Crear el archivo `.env` a partir del modelo (en la terminal):

```
copy .env.example .env
```

Abrir `.env` **en el editor** (no en la terminal), escribir el usuario y la clave propios del Banco Central y guardar:

```
USER_BCCH="correo@mail.com"
PASS_BCCH="clave"
```

El `.env` está en el `.gitignore`, así que las credenciales no se suben al repositorio.

### 5. Descargar los datos y crear la base

```
python src/carga_db.py
```

Cada serie descargada muestra `[OK]`. Si una falla aparece `[ERROR]` y el script sigue con las demás; en ese caso conviene volver a correrlo. Al terminar se crea `coyuntura.db`.

### 6. Crear la vista

```
python -c "import sqlite3; c=sqlite3.connect('coyuntura.db'); c.executescript(open('sql/consolidacion.sql',encoding='utf-8').read()); c.commit()"
```

### 7. Análisis de coyuntura

```
python src/analisis_coyuntura.py
```

Genera los gráficos en `figuras/`. La lectura de cada gráfico está en `figuras/interpretaciones.md`.

### 8. Modelos de pronóstico

```
python src/modelos.py
```

Genera `resultados/metricas.csv` (tabla comparativa) y `data/pronostico_resultados.csv` (pronóstico en pesos con intervalo de 95%, que usa el dashboard). Una copia del pronóstico queda en `resultados/pronostico_resultados.csv`. El resumen de los resultados está en `resultados/resumen_modelos.md`.

`src/Modelos_pronosticos.py` es una versión alternativa que proyecta los 6 meses de forma iterativa. Escribe el mismo archivo `data/pronostico_resultados.csv`, así que el dashboard usa el pronóstico del último script que se haya corrido. Los resultados de este README corresponden a `src/modelos.py`.

### 9. Dashboard

```
python src/dashboard.py
```

Se guarda en `dashboard/dashboard_hito3.png`. Hay que correr antes el paso 8, porque el panel de proyección lee el pronóstico.

---

## Datos

12 series mensuales desde enero de 2013.

| Serie | Código | Fuente |
|---|---|---|
| Tipo de cambio observado | F073.TCO.PRE.HIST.M | BCCh |
| Tasa de Política Monetaria | F022.TPM.TIN.D001.NO.Z.D | BCCh |
| IPC | F074.IPC.IND.Z.EP09.C.M | BCCh |
| Imacec | F032.IMC.IND.Z.Z.EP18.Z.Z.0.M | BCCh |
| Precio del cobre | F019.PPB.PRE.40.M | BCCh |
| Tipo de cambio real | F073.TCR.IND.199101.M | BCCh |
| Reservas internacionales | F051.H121.STO.H.C.CLP.M | BCCh |
| Tasa de desempleo | F049.DES.TAS.INE9.10.M | BCCh |
| Tasa FED | FEDFUNDS | FRED |
| IPC EE.UU. | CPIAUCSL | FRED |
| Índice dólar (amplio) | DTWEXBGS | FRED |
| Índice VIX | VIXCLS | FRED |

Las series diarias (TPM, índice dólar y VIX) se llevan a frecuencia mensual con el promedio del mes en la vista.

---

## Base de datos (`coyuntura.db`)

| Tabla | Columnas | Llaves |
|---|---|---|
| `temas` | id_tema, tema | PK: id_tema |
| `series` | id_serie, nombre, fuente, id_tema | PK: id_serie · FK: id_tema → temas |
| `observaciones` | id_serie, fecha, valor | PK: (id_serie, fecha) · FK: id_serie → series |

La vista **`vista_monitor`** une las tres tablas y agrega, para cada serie y mes, la variación interanual y el promedio móvil de 3 meses. Es la fuente del análisis, de los modelos y del dashboard.

La base no se sube al repositorio: cada integrante la genera con `carga_db.py`.

---

## Pronóstico (resumen)

- **Variable:** variación % mensual del dólar, 100·[log(TCₜ) − log(TCₜ₋₁)], porque el nivel tiene tendencia.
- **Predictores:** rezagos de 1 a 3 meses del dólar, el cobre, el índice dólar y el VIX.
- **Entrenamiento:** 2013–2019. **Evaluación:** desde enero de 2020, reestimando cada 12 meses con ventana expansiva.
- **Modelos:** paseo aleatorio (benchmark ingenuo), AR(1), Ridge, Lasso, Random Forest y Gradient Boosting.
- **Métricas:** RMSE, MAE y R² fuera de muestra frente al ingenuo.

| Modelo | RMSE | MAE | R² OOS (%) |
|---|---|---|---|
| Ingenuo | 3,061 | 2,445 | 0,0 |
| AR(1) | 3,063 | 2,440 | −0,1 |
| Ridge | 3,045 | 2,440 | 1,0 |
| Lasso | 3,063 | 2,455 | −0,2 |
| Random Forest | 2,917 | 2,288 | 9,2 |
| Gradient Boosting | 2,965 | 2,316 | 6,2 |

Los modelos lineales no le ganan al paseo aleatorio. Los de árboles sí, con una mejora moderada: el Random Forest baja el error cuadrático en 9,2%, por eso es el modelo que usa el dashboard.

---
## Conclusiones y limitaciones

**Qué responde el análisis.** A octubre de 2026 el dólar está en 982,3 pesos, con un alza interanual de 3,0% y por sobre su promedio móvil de 3 meses, después de varios meses de caídas. El repunte coincide con un dólar global más fuerte y un diferencial de tasas más estrecho. Para pronosticar a un mes, los modelos lineales no le ganan al paseo aleatorio, pero los de árboles sí: el Random Forest reduce el error cuadrático en 9,2%. El tipo de cambio sigue siendo muy difícil de anticipar y la mejora es moderada.

**Qué no responde.** El modelo no explica causas: muestra qué variables ayudan a pronosticar, no por qué se mueve el dólar. Tampoco sirve para horizontes largos: después del primer mes la proyección se mantiene plana y el intervalo se abre de ±56 a ±138 pesos.

**Limitaciones.**
- La muestra es mensual y empieza en 2013, por lo que hay pocas observaciones para entrenar.
- La TPM no entró como predictor, porque su descarga desde la API del BCCh falló en algunos computadores del grupo.
- Los datos son los publicados hoy, con revisiones, y no los que se conocían en cada fecha.
- El resultado depende del período evaluado (2020-2026), que incluye la pandemia.

**Con más tiempo o datos.** Usaríamos datos diarios o semanales, expectativas de mercado (forwards o la Encuesta de Expectativas Económicas) y la TPM, y probaríamos horizontes de 3 y 6 meses.

---

## Integrantes

| Integrante | Hito 2 | Hito 3 |
|---|---|---|
| Dante Varas | Extracción de datos y consultas (`consultas.sql`) | Dashboard en Python (`dashboard.py`) |
| Cristóbal Villanueva | Chequeo de la carga (`chequeo.sql`) | Análisis de coyuntura y figuras (`analisis_coyuntura.py`) |
| Kimberly Cerda | Base SQLite y vista (`consolidacion.sql`) | Modelos de pronóstico (`modelos.py`) |
| Micaela Villarroel | Documentación (`README.md`) | README final, informe y presentación |

## Referencias

- Banco Central de Chile. Base de Datos Estadísticos (BDE), API SieteRestWS. https://si3.bcentral.cl
- Federal Reserve Bank of St. Louis. FRED Economic Data. https://fred.stlouisfed.org
- Meese, R. y Rogoff, K. (1983). Empirical exchange rate models of the seventies: Do they fit out of sample? *Journal of International Economics*, 14(1-2), 3-24.
- Pedregosa, F. et al. (2011). Scikit-learn: Machine Learning in Python. *Journal of Machine Learning Research*, 12, 2825-2830.
- Cuevas, L. (2026). Material del curso Ciencia de Datos para la Economía, unidades 2 y 4. Universidad Diego Portales.

---
**Profesor:** Luis Cuevas Parra
