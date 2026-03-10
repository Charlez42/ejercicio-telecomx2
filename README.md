# Informe de análisis de churn de clientes - Telecom X - 2

Este proyecto desarrolla un ecosistema completo de análisis de datos y modelado predictivo para abordar la evasión de clientes (**Churn**) en una empresa de telecomunicaciones. El flujo de trabajo abarca desde la ingesta de datos brutos hasta la implementación de algoritmos de Machine Learning para la toma de decisiones estratégicas.

## Estructura del Proyecto

El desarrollo del proyecto se divide en cinco fases fundamentales, diseñadas para transformar datos desestructurados en insights accionables:

### 1. Preprocesamiento y Limpieza de Datos
* **Tratamiento de Datos Anidados:** Desanidado de estructuras JSON y diccionarios complejos.
* **Limpieza Técnica:** Gestión de valores nulos, corrección de tipos de datos y manejo de inconsistencias en registros financieros.
* **Estandarización:** Normalización de variables para garantizar la coherencia semántica en todo el dataset.

### 2. Análisis Exploratorio de Datos (EDA)
* **Análisis Descriptivo:** Cálculo de métricas de tendencia central y dispersión para entender el comportamiento del cliente.
* **Visualización de Distribuciones:** Uso de histogramas y gráficos de pastel para evaluar el balance de la variable objetivo.
* **Segmentación Categórica:** Exploración de patrones de evasión basados en demografía, tipos de contrato y métodos de pago.



### 3. Ingeniería de Características (Feature Engineering)
* **Codificación de Variables:** Transformación de datos categóricos a formato numérico mediante técnicas de *One-Hot Encoding*.
* **Escalado de Datos:** Aplicación de estandarización (*StandardScaler*) para modelos sensibles a la magnitud de las variables.
* **Selección de Características:** Eliminación de identificadores únicos y ruido que podrían afectar la generalización de los modelos.

### 4. Modelado Predictivo y Evaluación
* **Entrenamiento y Prueba:** División del dataset en conjuntos de *Train/Test* utilizando muestreo estratificado.
* **Implementación de Algoritmos:** Desarrollo comparativo de modelos lineales (Regresión Logística) y modelos basados en ensambles de árboles (Random Forest).
* **Métricas de Desempeño:** Evaluación rigurosa mediante Matrices de Confusión, Exactitud, Precisión, Recall y F1-Score.



### 5. Análisis de Importancia y Conclusiones
* **Interpretabilidad:** Análisis de coeficientes e importancia de impureza de Gini para identificar los principales *drivers* de cancelación.
* **Estrategias de Negocio:** Traducción de hallazgos técnicos en recomendaciones estratégicas para el departamento de retención.

---
