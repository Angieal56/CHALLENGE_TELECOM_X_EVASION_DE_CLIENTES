📊 TELECOM X: PARTE2 -  Predicción de Cancelación de Clientes (Churn)

Este proyecto forma parte del desafío de Ciencia de Datos – Telecom X, cuyo objetivo es predecir qué clientes tienen mayor probabilidad de cancelar sus servicios.

Se desarrolló un pipeline de machine learning completo: desde la carga y limpieza de datos, hasta la construcción, evaluación e interpretación de modelos predictivos. Además, se generaron visualizaciones para apoyar la toma de decisiones estratégicas.

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------
🧠 OBJETIVO

Predecir la cancelación de clientes mediante modelos de clasificación.

Identificar los factores clave que influyen en la pérdida de clientes.

Proponer estrategias de retención basadas en hallazgos cuantitativos.

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------
🛠️ HERRAMIENTAS Y LIBRERIAS

Lenguaje: Python 3

Entorno: Google Colab | GitHub (documentación y publicación)

Bibliotecas:

pandas, numpy

matplotlib, seaborn, plotly

scikit-learn (modelos, métricas y preprocesamiento)

imbalanced-learn (SMOTE para balanceo de clases)

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------
📂 ESTRUCTURA DEL PROYECTO
1️⃣ Carga y Preprocesamiento

Carga del archivo TelecomX_Data.json.

Normalización de la estructura anidada.

Conversión de datos numéricos y limpieza de valores nulos.

Eliminación de columnas irrelevantes (customerID).

Codificación de variables categóricas (One-Hot Encoding).

2️⃣ Análisis Exploratorio

Análisis de correlación con la variable objetivo (Churn).

Visualizaciones clave:

Relación tenencia – cancelación.

Relación gasto total – cancelación.

Relación tipo de contrato – cancelación.

3️⃣ Balanceo de Clases

Uso de SMOTE para corregir el desbalance entre Churn: Yes / No.

4️⃣ Normalización de Datos

Aplicación de StandardScaler para modelos sensibles a la escala (ej. Regresión Logística, KNN).

5️⃣ Modelado Predictivo

División del dataset en 80% entrenamiento / 20% prueba.

Modelos implementados:

Regresión Logística (requiere normalización).

Random Forest (robusto sin normalización).

Métricas de evaluación:

Accuracy

Precision

Recall

F1-score

Matriz de confusión

6️⃣ Interpretación de Resultados

Coeficientes (Regresión Logística).

Importancia de variables (Random Forest).

Comparación entre modelos.

Identificación de factores clave en la fuga de clientes.

📋 Conclusiones Estratégicas

🔑 Principales variables asociadas al churn:

Tipo de contrato: Month-to-Month.

Forma de pago: Electronic Check.

Tenencia baja (clientes con poca antigüedad).

Bajo gasto total acumulado.

✅ Recomendaciones de Retención:

Incentivar contratos de mayor duración con beneficios adicionales.

Detectar clientes nuevos y ofrecer bonos de fidelización.

Mejorar la experiencia de pago, promoviendo métodos más estables.

Implementar campañas personalizadas para clientes con alto riesgo de fuga.

📂 Archivos del Repositorio

TelecomX_Churn_Analysis.ipynb: Notebook con el análisis completo.

README.md: Documentación del proyecto.

✨ Autor

Angie Nicole A.
