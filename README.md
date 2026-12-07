# Análisis y clasificación del riesgo de diabetes tipo 2 en población mexicana

Nota: Este proyecto tiene fines académicos y exploratorios; los modelos desarrollados no constituyen herramientas de diagnóstico médico ni de predicción clínica.

## Descripción del proyecto

Este proyecto de Ciencia de Datos tiene como objetivo analizar indicadores sociodemográficos, antropométricos y bioquímicos de la población mexicana para identificar patrones asociados con diferentes categorías de riesgo de diabetes mellitus tipo 2.

Se utilizan datos derivados de la **Encuesta Nacional de Salud y Nutrición (ENSANUT) 2024**, publicada por el Instituto Nacional de Salud Pública (INSP), para desarrollar modelos de Machine Learning capaces de clasificar a los individuos en tres categorías de riesgo.

El proyecto contempla un flujo de trabajo de Ciencia de Datos que incluye exploración, limpieza y transformación de datos, análisis exploratorio, entrenamiento de modelos y evaluación de resultados.

## Objetivos

- Explorar las características sociodemográficas, antropométricas y bioquímicas de los individuos.
- Identificar patrones y relaciones entre indicadores de salud y las categorías de riesgo de diabetes.
- Analizar las diferencias entre los grupos de riesgo.
- Desarrollar modelos de clasificación mediante algoritmos de Machine Learning.
- Evaluar el desempeño de los modelos e identificar las variables con mayor influencia en sus resultados.

## Fuente de datos

**Encuesta Nacional de Salud y Nutrición (ENSANUT) 2024**

Instituto Nacional de Salud Pública (INSP), México.

[Consultar los datos originales de ENSANUT 2024](https://ensanut.insp.mx/encuestas/ensanutcontinua2024/descargas.php)

El conjunto de datos utilizado fue construido a partir de la integración y depuración de información procedente de distintos módulos de ENSANUT 2024, principalmente antropometría, actividad física y determinaciones bioquímicas.

La variable objetivo es `riesgo_diabetes_cat`, que contiene tres categorías:

| Valor | Categoría |
|---|---|
| 0 | Riesgo bajo o sin riesgo |
| 1 | Riesgo moderado |
| 2 | Riesgo alto |

Estas categorías fueron construidas a partir de criterios clínicos de la American Diabetes Association (ADA), de acuerdo con la documentación del conjunto de datos.

## Tecnologías y herramientas

- **Python:** lenguaje de programación.
- **Pandas y NumPy:** manipulación y transformación de datos.
- **Matplotlib y Seaborn:** visualización y análisis exploratorio.
- **Scikit-learn:** preparación de datos, entrenamiento y evaluación de modelos.
- **Jupyter Notebook:** desarrollo y documentación del análisis.

## Metodología

El proyecto se desarrollará mediante las siguientes etapas:

1. **Comprensión de los datos:** revisión de estructura, dimensiones, tipos de variables y diccionario de datos.
2. **Limpieza y preparación:** identificación de valores faltantes, registros duplicados, inconsistencias y transformación de variables.
3. **Análisis exploratorio (EDA):** distribución de variables, análisis de correlaciones y comparación entre categorías de riesgo.
4. **Ingeniería de características:** selección y transformación de variables relevantes.
5. **Modelado:** entrenamiento y comparación de algoritmos de clasificación.
6. **Evaluación:** análisis del desempeño mediante métricas como precisión, recall, F1-score y matriz de confusión.
7. **Interpretación:** identificación de variables relevantes y análisis de los resultados obtenidos.

## Estructura del proyecto

```text
├── data/
│   └── README.md
├── notebooks/
│   └── analisis_riesgo_diabetes.ipynb
├── README.md
└── requirements.txt
```

## Resultados


Se compararon tres modelos de clasificación: Random Forest, Regresión Logística y Decision Tree. La Regresión Logística obtuvo el mejor equilibrio general (Macro F1: 0.39), mientras que Random Forest alcanzó la mayor exactitud (54.14 %). Los resultados evidenciaron limitaciones relacionadas con el desequilibrio de clases y la cantidad reducida de registros de riesgo moderado.

## Consideraciones y limitaciones

- El análisis utiliza información derivada de ENSANUT 2024.
- Las categorías de riesgo no representan un diagnóstico médico.
- Los modelos tienen fines académicos y exploratorios, no están diseñados para tomar decisiones clínicas.
- La calidad y representatividad de las conclusiones dependen del diseño muestral, la selección de registros y el tratamiento de los datos.
- La clasificación de riesgo no debe interpretarse como una predicción de que una persona desarrollará diabetes en el futuro.

## Autor

Proyecto desarrollado como parte de mi formación y práctica en Ciencia de Datos, con enfoque en el análisis de información relacionada con la salud pública en México.
