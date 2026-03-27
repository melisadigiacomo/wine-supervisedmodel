# 🍷 Wine Quality Prediction: Clasificación y Regresión

Este repositorio contiene el desarrollo del **Trabajo Final de la Unidad 2** de la Diplomatura de Data Science en ICARO. El objetivo principal es aplicar un flujo de trabajo completo de Machine Learning Supervisado utilizando el famoso dataset **"Wine Quality"** (Vinho Verde de Portugal).

El proyecto aborda dos problemas fundamentales:
1.  **Clasificación:** Predecir si un vino es Tinto o Blanco.
2.  **Regresión:** Estimar la calidad del vino (puntaje) basada en sus propiedades fisicoquímicas.

## 🎯 Objetivos del Proyecto

* Implementar un pipeline de preprocesamiento robusto (escalado, manejo de outliers).
* Comparar modelos base vs. modelos avanzados.
* Optimizar hiperparámetros mediante **GridSearchCV**.
* Analizar la importancia de las variables en la determinación de la calidad.

## 📊 Resultados Destacados

El proyecto arrojó conclusiones muy interesantes sobre la relación entre la química del vino y la percepción humana:

| Tarea | Modelo Ganador | Métrica Clave |
| :--- | :--- | :--- |
| **Clasificación (Tipo)** | Regresión Logística | **~99% Exactitud** |
| **Regresión (Calidad)** | XGBoost (Optimizado) | **R² = 0.49** |


Mientras que clasificar el tipo de vino resultó ser una tarea trivial, predecir la calidad exacta es un reto mayor, ya que las propiedades fisicoquímicas no determinan linealmente el gusto humano. Sin embargo, logramos duplicar el rendimiento del modelo base mediante la optimización de un **Random Forest**.

## 💡 Business Insights & Recomendaciones

Más allá del desempeño técnico de los modelos, este análisis permite extraer conclusiones estratégicas para la optimización de procesos en una bodega o distribuidora:

### 1. Automatización de Catalogación (Eficiencia Operativa)
El modelo de **Regresión Logística** alcanzó una precisión cercana al **99%** para diferenciar entre vino tinto y blanco. 
* **Insight:** Este proceso puede automatizarse completamente en la línea de recepción de materia prima o etiquetado, eliminando el error humano y reduciendo tiempos operativos en la clasificación de stock.

### 2. Soporte a la Toma de Decisiones en Control de Calidad
Predecir la calidad exacta (puntaje de los sommeliers) resultó ser un desafío mayor debido a la subjetividad del gusto humano. Sin embargo, el modelo **XGBoost** logró capturar tendencias clave.
* **Insight:** El modelo no debe reemplazar al experto, sino actuar como un **filtro de pre-clasificación**. 
* **Acción:** Implementar el modelo como una "segunda opinión" para identificar lotes que podrían tener defectos químicos antes de pasar a la cata profesional, optimizando la agenda de los especialistas.

### 3. Drivers Químicos de la Calidad
A través del análisis de importancia de variables (*Feature Importance*), se identificó que el **alcohol** y la **acidez volátil** son los principales predictores de la percepción de calidad.
* **Recomendación:** Los enólogos pueden utilizar estas métricas como KPIs críticos durante el proceso de fermentación para ajustar proactivamente la composición y asegurar que el producto final se mantenga en los estándares de "Alta Calidad" (Puntajes 7-9).


## 🛠️ Stack Tecnológico

* **Lenguaje:** Python
* **Análisis y Procesamiento:** `Pandas`, `Numpy`
* **Visualización:** `Seaborn`, `Matplotlib` (Paletas personalizadas)
* **Machine Learning:**
    * `Scikit-learn` (StandardScaler, Logistic Regression, Random Forest, GridSearch)
    * `XGBoost`

## 📈 Flujo de Trabajo

1.  **EDA Profundo:** Análisis de correlaciones entre alcohol, acidez volátil, sulfatos y calidad.
2.  **Preprocesamiento:** Aplicación de `StandardScaler` para modelos lineales.
3.  **Modelado de Clasificación:** Evaluación de modelos para separar tintos de blancos.
4.  **Modelado de Regresión:** Desde árboles de decisión simples hasta ensambles complejos.
5.  **Optimización:** Ajuste fino de hiperparámetros para maximizar el coeficiente de determinación.

## 📂 Contenido del Repo

* `wine-quality-ml.ipynb`: Notebook con el código completo, explicaciones y visualizaciones.
* `winequality-red.csv` and `winequality-white.csv`: Datasets utilizados.

## ✍️ Autores

* **Melisa Di Giacomo** - [GitHub](https://github.com/melisadigiacomo)
* **Ignacio Giggiaro** - [GitHub](https://github.com/IgnacioGiggiaro)