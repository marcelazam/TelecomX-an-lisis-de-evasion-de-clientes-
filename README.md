# TelecomX – Análisis de Evasión de Clientes (Churn)

## Descripción del Proyecto
Este proyecto analiza la **evasión de clientes (Churn)** de la empresa ficticia TelecomX, utilizando técnicas de **Data Science y Machine Learning**. El objetivo es identificar patrones y factores que influyen en la cancelación de clientes, y construir modelos predictivos para ayudar a tomar decisiones estratégicas de retención.

El proyecto incluye:  
- Limpieza y tratamiento de datos.  
- Codificación de variables categóricas.  
- Análisis exploratorio y dirigido de datos.  
- Normalización de variables cuando es necesario.  
- Construcción de modelos predictivos: **Regresión Logística** y **Random Forest**.  
- Evaluación de métricas: Accuracy, Precision, Recall, F1-score y matriz de confusión.  
- Análisis de la importancia de las variables para identificar los factores más relevantes en la evasión.

---

## Datos
- Archivo principal: `TelecomX_Data.json`  
- Contiene información de clientes, incluyendo datos de contrato, servicio de internet y teléfono, facturación y historial de cancelación.  

---

## Principales Hallazgos
- Las variables más influyentes en la cancelación fueron:  
  - `tenure` (tiempo como cliente)  
  - `Contract` (tipo de contrato: One year, Two year, Month-to-month)  
  - `Charges.Total` (gasto total)  
  - `PaymentMethod` (método de pago)  
- La clase de clientes que cancelan está desbalanceada (~25%), lo que se tuvo en cuenta al evaluar los modelos.  

---

## Modelos Predictivos
| Modelo | Accuracy | Precision | Recall | F1-score |
|--------|---------|-----------|--------|----------|
| Regresión Logística | 0.80 | 0.63 | 0.53 | 0.58 |
| Random Forest | 0.78 | 0.60 | 0.47 | 0.53 |

**Conclusión:** La Regresión Logística tuvo un rendimiento ligeramente mejor, mientras que Random Forest mostró un comportamiento sólido y permitió analizar la importancia de las variables.

Autor: Marcela Zamora
LinkedIn: [Tu perfil LinkedIn aquí]---

## Estructura del Proyecto
