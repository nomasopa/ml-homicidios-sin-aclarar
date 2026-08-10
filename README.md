# Predicción del riesgo de homicidios sin aclarar

Proyecto de Machine Learning orientado a estimar la probabilidad de que un homicidio doloso consumado permanezca **sin aclarar**, utilizando información disponible en una base pública.

El proyecto fue desarrollado con fines académicos y aplica un esquema de validación temporal para evaluar la capacidad de generalización de los modelos sobre períodos futuros.

---

## 1. Objetivo

El objetivo consiste en desarrollar un modelo de clasificación binaria que permita identificar y priorizar casos con mayor probabilidad de permanecer sin aclarar.

La variable objetivo se define como:

- `0`: ACLARADO
- `1`: SIN ACLARAR

Se comparan dos algoritmos de Machine Learning:

- Regresión Logística
- Random Forest

Como referencia se utiliza además un clasificador ingenuo (`DummyClassifier`) como línea base.

La métrica principal utilizada para la selección de modelos es **Average Precision (AP)**, complementada con:

- ROC-AUC
- Precision
- Recall
- F1-score

También se evalúa la utilidad de los modelos como herramientas de priorización mediante las métricas **Precision@k, Recall@k y Lift@k**.

---

## 2. Estructura del repositorio

```text
ml-homicidios-sin-aclarar/
│
├── data/
│   ├── README.md
│   └── raw/
│       ├── README.md
│       └── homicidios_dolosos_consumados.xlsx
│
├── notebooks/
│   ├── README.md
│   └── prediccion_riesgo_homicidio_sin_aclarar.ipynb
│
├── reports/
│   ├── README.md
│   └── Informe Técnico - Predicción de homicidios sin aclarar.pdf
│
├── .gitignore
├── README.md
└── requirements.txt
```

### Descripción de las carpetas

- `data/`: contiene los archivos relacionados con los datos utilizados en el proyecto.
- `data/raw/`: contiene la base original, que se conserva sin modificaciones.
- `notebooks/`: contiene el notebook principal con el desarrollo completo del análisis y modelado.
- `reports/`: contiene el informe técnico del proyecto.
- `requirements.txt`: contiene las dependencias necesarias para reproducir el entorno.
- `.gitignore`: especifica los archivos que Git no debe incorporar al repositorio.

Las transformaciones necesarias para el análisis y modelado se realizan de manera reproducible dentro del notebook.

---

## 3. Datos

El análisis utiliza la base:

```text
data/raw/homicidios_dolosos_consumados.xlsx
```

La base contiene registros de homicidios dolosos consumados y variables relacionadas con características temporales, territoriales y del hecho.

Entre las variables utilizadas por los modelos se encuentran:

- mes;
- día de la semana;
- franja horaria;
- departamento;
- lugar;
- arma o mecanismo;
- sexo;
- edad;
- nacionalidad;
- antecedentes;
- antecedentes por estupefacientes.

La variable objetivo se construye a partir del estado de esclarecimiento del caso:

```text
ACLARADO     → 0
SIN ACLARAR → 1
```

El archivo almacenado en `data/raw/` corresponde a la base original y no debe modificarse manualmente. Las tareas de preparación, transformación y construcción de variables se realizan dentro del notebook.

---

## 4. Diseño temporal

Dado que el objetivo consiste en evaluar la capacidad de predecir casos futuros, se utiliza una estrategia de validación que respeta el orden temporal de los datos.

El período de desarrollo comprende los años **2018–2023**.

Dentro de este período se utilizan folds temporales expansivos:

| Fold | Período de entrenamiento | Año de validación |
|---|---|---:|
| 1 | 2018–2019 | 2020 |
| 2 | 2018–2020 | 2021 |
| 3 | 2018–2021 | 2022 |
| 4 | 2018–2022 | 2023 |

El año **2024** se mantiene completamente separado durante el proceso de desarrollo y se utiliza exclusivamente como conjunto de prueba final.

Los registros correspondientes a **2025 y 2026** quedan fuera del análisis principal.

Esta estrategia permite aproximar mejor una situación real en la cual un modelo entrenado con información histórica debe aplicarse sobre observaciones futuras.

---

## 5. Pipeline de Machine Learning

El notebook implementa el flujo completo del proyecto:

1. carga de los datos;
2. control inicial de calidad;
3. análisis exploratorio;
4. construcción de la variable objetivo;
5. preparación de los datos y feature engineering;
6. separación temporal entre desarrollo y prueba;
7. definición del preprocesamiento;
8. construcción de una línea base mediante `DummyClassifier`;
9. optimización de hiperparámetros;
10. comparación entre Regresión Logística y Random Forest;
11. evaluación de configuraciones alternativas de variables;
12. generación de predicciones fuera de fold;
13. selección de thresholds;
14. análisis de priorización mediante métricas @k;
15. entrenamiento final con el período 2018–2023;
16. evaluación fuera de muestra sobre 2024;
17. interpretación de los modelos.

El preprocesamiento y los modelos se integran mediante herramientas de `scikit-learn`, principalmente `Pipeline` y `ColumnTransformer`.

Esto permite aplicar las transformaciones de forma consistente dentro de cada etapa de entrenamiento y validación y reduce el riesgo de fuga de información (`data leakage`).

---

## 6. Reproducir el entorno

### Opción recomendada: Google Colab

El proyecto fue desarrollado para poder ejecutarse en Google Colab.

El notebook principal se encuentra en:

```text
notebooks/prediccion_riesgo_homicidio_sin_aclarar.ipynb
```

Para reproducir el análisis:

1. Abrir el notebook desde el repositorio.
2. Seleccionar la opción para abrirlo en Google Colab.
3. Iniciar un entorno de ejecución.
4. Ejecutar todas las celdas secuencialmente desde el comienzo.

En Google Colab puede utilizarse:

```text
Entorno de ejecución > Ejecutar todas
```

El notebook obtiene la base de datos desde el repositorio, por lo que no es necesario cargar manualmente el archivo Excel en el entorno de Colab.

---

### Ejecución local

También es posible ejecutar el proyecto en un entorno local con Python.

#### 1. Clonar el repositorio

```bash
git clone https://github.com/nomasopa/ml-homicidios-sin-aclarar.git
```

Ingresar al directorio:

```bash
cd ml-homicidios-sin-aclarar
```

#### 2. Crear un entorno virtual

```bash
python -m venv .venv
```

#### 3. Activar el entorno

En Linux o macOS:

```bash
source .venv/bin/activate
```

En Windows:

```bash
.venv\Scripts\activate
```

#### 4. Instalar las dependencias

```bash
pip install -r requirements.txt
```

#### 5. Abrir el notebook

El notebook se encuentra en:

```text
notebooks/prediccion_riesgo_homicidio_sin_aclarar.ipynb
```

Las celdas deben ejecutarse secuencialmente desde el comienzo.

---

## 7. Ejecución del pipeline de entrenamiento

Para reproducir correctamente los resultados, el notebook debe ejecutarse **completo y en orden**, preferentemente comenzando desde una sesión limpia.

No se recomienda ejecutar únicamente celdas intermedias, ya que distintas etapas dependen de objetos construidos previamente.

El flujo general es:

```text
Datos originales
      │
      ▼
Control de calidad y EDA
      │
      ▼
Preparación y feature engineering
      │
      ▼
Separación temporal
      │
      ▼
Preprocesamiento
      │
      ▼
Línea base
      │
      ▼
Validación temporal
      │
      ▼
Optimización de hiperparámetros
      │
      ▼
Comparación de modelos
      │
      ▼
Selección de threshold
      │
      ▼
Entrenamiento final 2018–2023
      │
      ▼
Evaluación final 2024
      │
      ▼
Interpretación
```

Una condición metodológica fundamental es que **el conjunto correspondiente a 2024 no interviene en la selección de variables, hiperparámetros ni thresholds**.

De esta forma, 2024 funciona como una evaluación final fuera de muestra.

---

## 8. Modelos

### Línea base

Se utiliza un `DummyClassifier` como modelo ingenuo de referencia.

Su función es establecer un desempeño mínimo contra el cual comparar los modelos de Machine Learning.

En validación temporal, la línea base presenta:

- Average Precision promedio: aproximadamente `0.415`
- ROC-AUC: `0.500`

---

### Regresión Logística

La mejor configuración encontrada durante la optimización fue:

| Hiperparámetro | Valor |
|---|---:|
| `C` | 0.01 |
| `penalty` | `l2` |

Esta configuración alcanzó un **Average Precision (AP) promedio de aproximadamente 0.665** durante la validación temporal.

---

### Random Forest

La mejor configuración encontrada fue:

| Hiperparámetro | Valor |
|---|---:|
| `n_estimators` | 200 |
| `max_depth` | 12 |
| `min_samples_split` | 5 |
| `min_samples_leaf` | 12 |
| `max_features` | `sqrt` |

Esta configuración alcanzó un **Average Precision (AP) promedio de aproximadamente 0.673** durante la validación temporal.

---

## 9. Comparación durante la validación temporal

Los resultados promedio obtenidos sobre los folds temporales fueron:

| Modelo | Accuracy | Precision | Recall | F1 | ROC-AUC | AP |
|---|---:|---:|---:|---:|---:|---:|
| Random Forest | 0.713 | 0.684 | 0.564 | 0.616 | 0.770 | 0.673 |
| Regresión Logística | 0.700 | 0.681 | 0.523 | 0.588 | 0.759 | 0.665 |

Ambos modelos superan ampliamente la línea base.

Random Forest presenta una pequeña ventaja promedio durante la validación temporal, aunque la diferencia respecto de la Regresión Logística es reducida.

---

## 10. Selección del threshold

Además del threshold convencional de `0.50`, se analizaron thresholds alternativos utilizando exclusivamente las predicciones obtenidas durante la validación temporal.

Los thresholds seleccionados fueron:

| Modelo | Threshold seleccionado |
|---|---:|
| Random Forest | 0.38 |
| Regresión Logística | 0.43 |

La reducción del threshold aumenta la capacidad de detectar casos `SIN ACLARAR`, aunque también incrementa la cantidad de casos clasificados como positivos.

Por este motivo, la selección del threshold se interpreta como una decisión operativa que implica un trade-off entre:

- recall;
- precision;
- especificidad;
- tasa de alertas.

---

## 11. Evaluación final sobre 2024

El conjunto de prueba final contiene **383 registros correspondientes a 2024**, con una prevalencia de `SIN ACLARAR` de aproximadamente **33.4 %**.

Los resultados de discriminación y ranking fueron:

| Modelo | AP validación | AP test 2024 | ROC-AUC validación | ROC-AUC test 2024 |
|---|---:|---:|---:|---:|
| Random Forest | 0.673 | 0.549 | 0.770 | 0.717 |
| Regresión Logística | 0.665 | 0.552 | 0.759 | 0.714 |

Ambos modelos mantienen capacidad discriminante sobre 2024, aunque su desempeño disminuye respecto de la validación temporal.

La caída de desempeño indica que la relación entre las variables predictoras y el estado de esclarecimiento no es completamente estable en el tiempo.

Este resultado refuerza la importancia de utilizar validación temporal y un conjunto de prueba futuro en lugar de depender únicamente de particiones aleatorias.

---

## 12. Resultados con los thresholds seleccionados

Aplicando los thresholds definidos durante la etapa de validación temporal:

| Modelo | Threshold | Precision | Recall | F1 | Especificidad | Tasa de alertas |
|---|---:|---:|---:|---:|---:|---:|
| Random Forest | 0.38 | 0.417 | 0.820 | 0.553 | 0.424 | 0.658 |
| Regresión Logística | 0.43 | 0.432 | 0.766 | 0.552 | 0.494 | 0.593 |

La reducción del threshold respecto de `0.50` aumenta considerablemente el recall, pero también incrementa la cantidad de casos priorizados.

Esto representa un compromiso operativo: detectar una mayor proporción de los casos que finalmente permanecen sin aclarar requiere revisar una mayor cantidad de casos.

---

## 13. Análisis de priorización

Además de clasificar los registros mediante un threshold fijo, los modelos pueden utilizarse como herramientas de **ranking de riesgo**.

Para evaluar esta aplicación se calcularon:

- Precision@k
- Recall@k
- Lift@k

sobre distintos porcentajes de casos priorizados.

En el conjunto de prueba 2024 se obtuvieron los siguientes resultados:

| Modelo | Porcentaje priorizado | Precision@k | Recall@k | Lift@k |
|---|---:|---:|---:|---:|
| Random Forest | 10 % | 0.667 | 0.203 | 1.995 |
| Random Forest | 20 % | 0.610 | 0.367 | 1.826 |
| Random Forest | 30 % | 0.557 | 0.500 | 1.665 |
| Regresión Logística | 10 % | 0.795 | 0.242 | 2.378 |
| Regresión Logística | 20 % | 0.636 | 0.383 | 1.904 |
| Regresión Logística | 30 % | 0.557 | 0.500 | 1.665 |

En particular, al priorizar el **10 % de los casos con mayor riesgo estimado**, la Regresión Logística alcanza una Precision@10 % de aproximadamente **0.795** y un Lift@10 % de aproximadamente **2.38**.

Esto indica que la concentración de casos `SIN ACLARAR` dentro de ese grupo es más de dos veces superior a la prevalencia general observada en 2024.

---

## 14. Interpretación de los modelos

La interpretación del Random Forest mediante importancia por permutación sobre 2024 identifica como variables de mayor aporte predictivo:

1. `DEPARTAMENTO`
2. `ARMAREC`
3. `ANTECEDENTES`
4. `FRANJA_HORARIA`
5. `LUGAR`

La importancia por permutación mide cuánto disminuye el desempeño del modelo al alterar aleatoriamente una variable. Por lo tanto, una mayor caída indica una mayor contribución predictiva.

En la Regresión Logística, los coeficientes y odds ratios permiten analizar la dirección de las asociaciones estimadas respecto de las categorías de referencia.

Estas relaciones deben interpretarse como **asociaciones predictivas y no como relaciones causales**.

---

## 15. Informe técnico

El desarrollo metodológico completo se encuentra documentado en la carpeta:

```text
reports/
```

El informe técnico incluye:

- formulación del problema;
- análisis exploratorio;
- diseño del pipeline;
- estrategia de validación temporal;
- optimización de hiperparámetros;
- comparación de modelos;
- curvas y métricas de rendimiento;
- selección de thresholds;
- análisis de priorización;
- evaluación final sobre 2024;
- interpretación de los modelos;
- análisis de costos;
- limitaciones;
- consideraciones éticas.

---

## 16. Reproducibilidad

Para favorecer la reproducibilidad del proyecto:

- los datos originales se conservan sin modificaciones;
- las transformaciones se realizan dentro del notebook;
- el preprocesamiento se integra con los modelos mediante pipelines;
- la validación respeta el orden temporal de los datos;
- el año 2024 se reserva exclusivamente para la evaluación final;
- se utilizan semillas aleatorias cuando corresponde;
- las dependencias necesarias se documentan en `requirements.txt`.

Para verificar la reproducibilidad se recomienda iniciar una sesión limpia y ejecutar el notebook completo desde la primera hasta la última celda.

---

## 17. Consideraciones éticas

Este proyecto constituye un **ejercicio académico realizado con datos públicos**.

En contextos operativos reales, este tipo de análisis normalmente se realiza utilizando información institucional o administrativa de mayor detalle que no se encuentra disponible públicamente. Por lo tanto, los resultados obtenidos están condicionados por el alcance y nivel de información de la base utilizada.

Los resultados deben interpretarse como estimaciones estadísticas y no como determinaciones causales. El modelo identifica asociaciones presentes en los datos disponibles, pero no permite establecer las causas por las cuales un caso permanece sin aclarar.

Asimismo, las variables utilizadas pueden reflejar características del fenómeno estudiado, de los procesos institucionales y del propio sistema de registro de la información.

Por estas razones, un modelo de este tipo debería considerarse únicamente como una herramienta de apoyo para la priorización y no como sustituto del criterio profesional o institucional.

---

## 18. Tecnologías utilizadas

El proyecto utiliza principalmente:

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- Jupyter Notebook / Google Colab
- Git
- GitHub

---

## Autor

Proyecto desarrollado por Edgardo García Velázquez en el marco de una actividad académica de la materia Machine Learning en la Maesría de Ciencia de Datos de la Universidad Católica del Uruguay.

