# Predicción de Recuperación de Oro

[🇬🇧 Read in English](README.md)

Proyecto de machine learning (bootcamp de Data Science de TripleTen) que predice la cantidad de oro recuperada en dos etapas de un proceso de purificación de mineral, para ayudar a optimizar la producción y evitar operar la planta con parámetros no rentables.

## Objetivo

Predecir dos variables objetivo a partir de datos del proceso:

- `rougher.output.recovery`: recuperación de oro tras la etapa de flotación rougher (primera etapa).
- `final.output.recovery`: recuperación de oro en el concentrado final.

Los modelos se comparan con un **sMAPE** combinado que pondera ambos objetivos:

`sMAPE final = 25% × sMAPE(rougher) + 75% × sMAPE(final)`

## Contexto del proceso

El mineral de oro se procesa en dos grandes pasos:

1. **Flotación (rougher):** la mezcla de mineral (*alimentación rougher*) entra a las plantas de flotación junto con reactivos: xantato (promotor de la flotación), sulfuro de sodio (sulfato) y silicato de sodio (depresante). El resultado es un *concentrado de oro rougher* y *colas rougher* (residuos con poco metal valioso). La estabilidad depende del estado fisicoquímico de la pulpa de flotación.
2. **Purificación (cleaner):** el concentrado rougher pasa por dos etapas de purificación (primaria y secundaria), que producen el *concentrado final* y nuevas colas.

Las columnas siguen el patrón `[etapa].[tipo_de_parámetro].[nombre]` (por ejemplo `rougher.input.feed_ag`), donde el tipo es `input`, `output`, `state` o `calculation`.

La **recuperación** mide cuánto del oro de la alimentación termina en el concentrado de una etapa: `recuperación = C·(F−T) / (F·(C−T)) · 100`, con C, F y T la proporción de oro en el concentrado, la alimentación y las colas de esa etapa. Predecirla ayuda a optimizar la producción y a evitar operar la planta con parámetros no rentables.

El **sMAPE** (error porcentual absoluto medio simétrico) es un error relativo que considera la escala tanto del valor real como de la predicción.

## Enfoque

1. **Carga y revisión de datos:** conjuntos train, test y full, revisión de duplicados y nulos.
2. **Verificación de la métrica:** recalculé `rougher.output.recovery` con la fórmula `C·(F−T) / (F·(C−T)) · 100` y la comparé con la columna del dataset (error absoluto medio ≈ 0).
3. **Características train vs. test:** identifiqué las columnas ausentes en test (salidas intermedias y valores calculados, no disponibles al momento de predecir).
4. **Valores nulos:** relleno hacia adelante (`ffill`) en las características de entrada, dado que son series temporales. Las columnas objetivo **no** se imputan: se excluyen las filas sin objetivo medido.
5. **Análisis exploratorio:** concentraciones de metales (Au, Ag, Pb) por etapa de purificación, distribución del tamaño de partícula de la alimentación en train vs. test y concentraciones totales por etapa.
6. **Anomalías:** eliminé filas con concentración total igual a cero en la alimentación y filas con recuperación igual a cero (paradas de planta o fallas de sensores), tanto en el entrenamiento como en la evaluación.
7. **Modelado:** Decision Tree, Random Forest y Regresión Lineal (con `StandardScaler`), validados con validación cruzada de 5 folds y comparados con un modelo base Dummy. El modelo de recuperación rougher usa solo las características de la etapa rougher (esa recuperación no depende de etapas posteriores); el de recuperación final usa todas.
8. **Evaluación final** del mejor modelo con el conjunto de prueba.

## Resultados

| Modelo | sMAPE (validación cruzada) |
|---|---|
| Decision Tree | 14.01 |
| Regresión Lineal | 9.89 |
| Dummy (media) | 9.79 |
| **Random Forest** (`n_estimators=100`, `max_depth=10`) | **8.87** |

En el conjunto de prueba (5,154 de 5,485 filas evaluadas, tras excluir objetivos sin medir y recuperaciones en cero), el Random Forest alcanzó un **sMAPE combinado de 7.25** (rougher 4.36, final 8.22), frente a **7.77** del modelo Dummy evaluado sobre las mismas filas. La mejora es consistente pero moderada (cerca de 0.5 puntos): la recuperación rougher se predice mejor, mientras que la final, que pesa 75% de la métrica, sigue siendo la más difícil.

Posibles próximos pasos: características con rezagos y promedios móviles (el proceso es una serie temporal) y razones entre reactivos o metales, principalmente para mejorar la predicción de la etapa final. El notebook tarda cerca de 4 minutos en ejecutarse por la validación cruzada del Random Forest más grande.

## Tecnologías

Python, pandas, NumPy, SciPy, scikit-learn, matplotlib. Jupyter Notebook.

## Contenido del repositorio

- `recuperacion_oro.ipynb`: análisis completo y modelos.

## Datos

El notebook lee `gold_recovery_train.csv`, `gold_recovery_test.csv` y `gold_recovery_full.csv` desde una carpeta `data/`. Los archivos de datos provienen del bootcamp de TripleTen y no están incluidos en este repositorio. Para ejecutarlo, coloca los tres CSV en `data/`, instala las dependencias con `pip install -r requirements.txt` y corre el notebook desde la raíz del repositorio.

## Autora

Gladys Vanesa M. G. — [LinkedIn](https://www.linkedin.com/in/gladysvanesamg) · [GitHub](https://github.com/gladysv56)
