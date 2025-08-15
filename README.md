# 📄 Análisis de Evasión de Clientes

## 🎯 Propósito del Análisis
El objetivo principal de este proyecto es **predecir la cancelación de clientes (churn)** en una empresa de telecomunicaciones a partir de variables relevantes de uso, facturación y características del contrato.  
Con esta predicción, la empresa puede identificar clientes con alta probabilidad de cancelar y diseñar estrategias de retención más efectivas.

---

## 📂 Estructura del Proyecto

├── datos_tratados.csv
├── TelecomX_LATAM_parte2.ipynb
├── README.md

---

## 🔍 Preparación de los Datos

1. **Carga y limpieza de datos**
   - Archivo cargado: `datos_tratados.csv`.
   - Eliminación de la columna `customerID` (identificador sin valor predictivo).
   - Eliminación de valores nulos en la variable objetivo `Churn`.

2. **Clasificación de variables**
   - **Categóricas:** Tipo de contrato, métodos de pago, servicios adicionales, etc.
   - **Numéricas:** Tiempo de contrato (`customer.tenure`), gasto mensual, gasto total (`account.Charges.Total`), etc.

3. **Codificación de variables categóricas**
   - Aplicación de **One-Hot Encoding** con `pd.get_dummies(drop_first=True)` para convertir categorías a variables binarias.

4. **Normalización**
   - Estandarización con `StandardScaler` **solo para la Regresión Logística**, manteniendo las variables originales para Random Forest.

5. **Balanceo de clases**
   - Uso de **SMOTE** para aumentar la representación de la clase minoritaria en el conjunto de entrenamiento.

6. **Separación en entrenamiento y prueba**
   - `train_test_split` con un **70% para entrenamiento** y **30% para prueba**, asegurando reproducibilidad con `random_state=42`.

---

## 📊 Análisis Exploratorio de Datos (EDA)

- **Matriz de correlación**: Identificación de relaciones entre variables y con la variable objetivo.
- **Boxplots**:
  - Tiempo de contrato vs cancelación.
  - Gasto total vs cancelación.
- **Gráfico de dispersión**:
  - Relación entre tiempo de contrato y gasto total, segmentado por churn.

**Insights principales del EDA:**
- Clientes con menor tiempo de permanencia presentan mayor tasa de cancelación.
- Mayores gastos totales tienden a estar asociados a clientes de larga permanencia.
- Algunas variables categóricas (tipo de contrato, método de pago) muestran influencia notable sobre la cancelación.

---

## 🤖 Modelos de Machine Learning

Se entrenaron y evaluaron dos modelos:

1. **Regresión Logística**
   - Escalado de variables.
   - Interpretabilidad alta gracias a los coeficientes.
   - Variables más influyentes incluyen tiempo de contrato, tipo de contrato y cargo mensual.

2. **Random Forest Classifier**
   - No requiere escalado.
   - Mejor manejo de relaciones no lineales.
   - Variables más importantes: tipo de contrato, gasto total, tiempo de contrato.

**Métricas evaluadas:**
- Accuracy
- Precisión
- Recall
- F1-score

**Matrices de confusión** incluidas para evaluar errores tipo I y tipo II.

---

## 🛠️ Instrucciones de Ejecución

1. **Requisitos previos**  
   Instalar las bibliotecas necesarias

2. **Ejecución del cuaderno** 
  - Abrir churn_analysis.ipynb en Jupyter Notebook, Google Colab o entorno similar.
  - Asegurar que datos_tratados.csv esté en la ruta correcta

3. **Generación de resultados**
   El cuaderno genera automáticamente las visualizaciones y métricas.

## 📌 Justificación de decisiones de modelado
  - SMOTE se utilizó para tratar el desbalance de clases, mejorando el recall para la clase minoritaria.
  - Regresión Logística elegida por su interpretabilidad.
  - Random Forest elegido por su robustez frente a datos no lineales y su capacidad de manejar variables sin escalado previo.
  - Se mantuvieron las dos aproximaciones para comparar rendimiento y capacidad de interpretación.
   
  
