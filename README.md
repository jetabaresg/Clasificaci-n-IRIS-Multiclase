# Clasificación IRIS Multiclase

## Descripción del Proyecto

Este proyecto implementa una **red neuronal** para resolver un problema de clasificación multiclase utilizando el famoso dataset **IRIS**.

El objetivo es entrenar un modelo de aprendizaje profundo capaz de clasificar correctamente cada muestra de flor en una de las tres especies posibles, basándose en sus características morfológicas.

## Dataset

El dataset **IRIS** es uno de los más utilizados en aprendizaje automático. Contiene 150 muestras de flores con las siguientes características:

- **Sepal length** (longitud del sépalo) en cm
- **Sepal width** (ancho del sépalo) en cm
- **Petal length** (longitud del pétalo) en cm
- **Petal width** (ancho del pétalo) en cm

Cada muestra pertenece a una de las tres clases:

| Clase | Especie |
|-------|---------|
| 0 | *Iris setosa* |
| 1 | *Iris versicolor* |
| 2 | *Iris virginica* |

## Modelo

Se utiliza una **red neuronal artificial (ANN)** con las siguientes características:

- **Capa de entrada**: 4 neuronas (una por cada característica del dataset)
- **Capas ocultas**: capas densas con función de activación ReLU
- **Capa de salida**: 3 neuronas con función de activación Softmax (una por cada clase)
- **Función de pérdida**: Categorical Cross-Entropy
- **Optimizador**: Adam

## Tecnologías Utilizadas

- Python
- TensorFlow / Keras
- Scikit-learn
- NumPy
- Pandas
- Matplotlib

## Resultados

La red neuronal logra una alta precisión en la clasificación de las tres especies de iris, demostrando la efectividad del aprendizaje profundo incluso en datasets pequeños.