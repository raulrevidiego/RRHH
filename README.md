# Predicción de Abandono de Empleados (Employee Attrition)

## Descripción del proyecto

Este proyecto tiene como objetivo predecir el abandono de empleados (attrition) utilizando técnicas de Machine Learning sobre el dataset **IBM HR Analytics Employee Attrition & Performance**.

La finalidad es construir un modelo de clasificación que permita identificar empleados con alta probabilidad de abandonar la empresa, facilitando la toma de decisiones en departamentos de Recursos Humanos.

---

## Dataset

* Número de registros: 1470 empleados
* Número de variables: 35
* Tipos de variables:

  * Numéricas (edad, ingresos, años de experiencia, etc.)
  * Categóricas (departamento, rol, estado civil, etc.)

Variable objetivo:

* `Attrition` (Yes / No)

---

## Estructura del proyecto

El análisis sigue un pipeline típico de ciencia de datos:

1. **Carga y exploración inicial**

   * Inspección de tipos de datos
   * Detección de valores nulos
   * Comprensión general del dataset

2. **Análisis Exploratorio de Datos (EDA)**

   * Distribución de variables clave
   * Relación entre variables y abandono
   * Identificación de patrones relevantes

3. **Preprocesamiento**

   * Codificación de variables categóricas
   * Escalado de variables numéricas (si aplica)
   * Preparación de datos para modelado

4. **Modelado**

   * Entrenamiento de modelos de clasificación
   * Comparación de rendimiento

5. **Evaluación**

   * Métricas como accuracy, precision, recall y F1-score
   * Análisis de resultados

6. **Conclusiones**

   * Identificación de variables más influyentes
   * Posibles aplicaciones en entorno real

---

## Principales insights

* El **overtime** es uno de los factores más relacionados con el abandono
* La **satisfacción laboral** y el **work-life balance** tienen un impacto significativo
* La **distancia al trabajo** también influye en la probabilidad de salida
* El salario no es el único factor determinante

---

## Tecnologías utilizadas

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib / Seaborn

---

## Posibles mejoras

* Optimización de hiperparámetros
* Uso de modelos más avanzados (XGBoost, LightGBM)
* Interpretabilidad (SHAP, feature importance más profunda)
* Despliegue como API o dashboard

---

## Cómo ejecutar el proyecto

1. Clonar el repositorio
2. Instalar dependencias:

   ```bash
   pip install -r requirements.txt
   ```
3. Ejecutar el notebook:

   ```bash
   jupyter notebook abandono_laboral.ipynb
   ```

---

## Autor

Proyecto desarrollado como práctica de análisis de datos y machine learning aplicado a un problema de negocio real.
