# Explicación del Entregable 2 — Clasificación HMEQ

## 1. Objetivo del entregable

El objetivo del segundo entregable es construir un módulo de **riesgo crediticio hipotecario** usando el dataset **HMEQ**.

Este módulo estima la probabilidad de que un solicitante caiga en default o morosidad severa.

En el sistema completo, este modelo se conectará con el módulo Ames de valoración de propiedades. Ames estima el valor de la vivienda y HMEQ estima el riesgo financiero del solicitante.

---

## 2. Dataset utilizado

El archivo usado fue:

```text
hmeq/hmeq.xls
```

Aunque el archivo tiene extensión `.xls`, en este proyecto su contenido está en formato CSV. Por eso el notebook primero intenta leerlo con:

```python
pd.read_csv()
```

Si eso falla, intenta usar:

```python
pd.read_excel()
```

---

## 3. Variable objetivo

La variable objetivo es:

```python
BAD
```

Codificación:

| Valor | Significado |
|---:|---|
| 0 | Cliente pagó correctamente |
| 1 | Cliente cayó en default o morosidad severa |

En términos estadísticos:

```text
BAD = variable respuesta binaria / target de clasificación
```

Este ya no es un problema de regresión, porque no queremos predecir un valor continuo. Queremos clasificar al cliente en una de dos clases:

```text
Paga / Default
```

---

## 4. Variables originales utilizadas

Las variables predictoras originales del dataset fueron:

| Variable | Significado |
|---|---|
| `LOAN` | Monto del préstamo solicitado |
| `MORTDUE` | Monto pendiente de hipoteca existente |
| `VALUE` | Valor actual de la propiedad |
| `REASON` | Motivo del préstamo |
| `JOB` | Categoría laboral del solicitante |
| `YOJ` | Años en el empleo actual |
| `DEROG` | Reportes negativos graves |
| `DELINQ` | Líneas de crédito morosas |
| `CLAGE` | Antigüedad de la línea de crédito más antigua |
| `NINQ` | Consultas recientes de crédito |
| `CLNO` | Número de líneas de crédito |
| `DEBTINC` | Ratio deuda/ingreso |

---

## 5. Variables derivadas creadas

Además de las variables originales, se crearon variables financieras nuevas.

### 5.1 LTV — Loan-to-Value

```text
LTV = LOAN / VALUE
```

Mide qué proporción del valor de la propiedad representa el préstamo solicitado.

Ejemplo:

```text
LOAN = 80,000
VALUE = 100,000
LTV = 80,000 / 100,000 = 0.80 = 80%
```

Mientras más alto el LTV, mayor exposición para el banco.

---

### 5.2 CLTV — Combined Loan-to-Value

```text
CLTV = (LOAN + MORTDUE) / VALUE
```

Este indicador considera no solo el nuevo préstamo, sino también la deuda hipotecaria existente.

Ejemplo:

```text
LOAN = 80,000
MORTDUE = 40,000
VALUE = 150,000
CLTV = (80,000 + 40,000) / 150,000 = 0.80 = 80%
```

El CLTV es importante porque mide la carga hipotecaria total contra la propiedad.

---

### 5.3 Indicadores de riesgo

Se crearon tres variables binarias:

```python
has_derog
has_delinquency
high_debtinc
```

| Variable | Regla | Interpretación |
|---|---|---|
| `has_derog` | `DEROG > 0` | Tiene reportes negativos graves |
| `has_delinquency` | `DELINQ > 0` | Tiene líneas morosas |
| `high_debtinc` | `DEBTINC > percentil 75` | Tiene deuda/ingreso alto |

Estas variables ayudan a que el modelo capture señales de riesgo de manera más directa.

---

## 6. División entrenamiento/prueba

Se dividió el dataset en:

```text
80% entrenamiento
20% prueba
```

La división fue **estratificada** usando `BAD`.

Esto significa que se mantuvo una proporción similar de clientes buenos y clientes en default tanto en train como en test.

Esto es importante porque en problemas de default normalmente hay desbalance de clases: la mayoría de clientes pagan y una minoría cae en default.

---

## 7. Preprocesamiento aplicado

El modelo usó un `Pipeline` para evitar fuga de datos.

### Variables numéricas

Variables numéricas usadas:

```python
LOAN
MORTDUE
VALUE
YOJ
DEROG
DELINQ
CLAGE
NINQ
CLNO
DEBTINC
LTV
CLTV
has_derog
has_delinquency
high_debtinc
```

Preprocesamiento aplicado:

1. Imputación con mediana.
2. Indicadores de valores faltantes.
3. Estandarización con `StandardScaler`.

---

### Variables categóricas

Variables categóricas usadas:

```python
REASON
JOB
```

Preprocesamiento aplicado:

1. Imputación con `Unknown`.
2. One-Hot Encoding.

---

## 8. Modelo utilizado: regresión logística

El modelo principal fue:

```python
LogisticRegression(class_weight="balanced")
```

La regresión logística es adecuada porque:

1. Sirve para clasificación binaria.
2. Estima probabilidades.
3. Es interpretable.
4. Permite analizar coeficientes y odds ratios.
5. Es coherente con un enfoque académico y estadístico.

La regresión logística estima:

```text
P(BAD = 1 | X)
```

Es decir:

```text
Probabilidad de default dado el perfil financiero del solicitante
```

---

## 9. ¿Qué significa class_weight="balanced"?

En HMEQ, la clase `BAD = 1` suele ser minoritaria.

Si el modelo solo buscara maximizar accuracy, podría favorecer demasiado la clase mayoritaria `BAD = 0`.

Por eso se usó:

```python
class_weight="balanced"
```

Esto le da más peso relativo a la clase minoritaria durante el entrenamiento.

En términos prácticos:

> El modelo presta más atención a detectar defaults.

---

## 10. Threshold de clasificación

La regresión logística devuelve una probabilidad, no una decisión directa.

Ejemplo:

```text
prob_default = 0.37
```

Para convertir esa probabilidad en clase, se usa un threshold:

```text
Si prob_default >= threshold → predecir default
Si prob_default < threshold → predecir paga
```

El threshold clásico es:

```text
0.50
```

Pero en finanzas no siempre conviene usar 0.50, porque los errores tienen costos distintos.

---

## 11. Matriz de confusión

La matriz de confusión permite analizar los aciertos y errores del modelo.

| Caso | Significado | Impacto financiero |
|---|---|---|
| TN | Predice paga y realmente paga | Buen cliente aprobado |
| FP | Predice default, pero realmente paga | Se pierde un buen cliente |
| FN | Predice paga, pero realmente cae en default | El banco aprueba un cliente riesgoso |
| TP | Predice default y realmente cae en default | Riesgo detectado correctamente |

El error más grave es:

```text
Falso negativo
```

Porque significa aprobar un crédito que termina en default.

---

## 12. Resultados con threshold 0.50

Con threshold 0.50 se obtuvo:

```text
Matriz de confusión:
[[827 127]
 [ 51 187]]
```

Desglose:

| Métrica | Valor |
|---|---:|
| TN | 827 |
| FP | 127 |
| FN | 51 |
| TP | 187 |
| Precision | 0.5955 |
| Recall | 0.7857 |
| F1-score | 0.6775 |
| ROC-AUC | 0.9006 |
| PR-AUC | 0.7837 |

Interpretación:

- El modelo detectó el 78.57% de los defaults reales.
- Hubo 51 falsos negativos.
- Esos 51 casos son clientes que el modelo habría aprobado, pero realmente cayeron en default.

---

## 13. Precision, recall y F1-score

### Precision

```text
Precision = TP / (TP + FP)
```

Responde:

> De todos los clientes que marqué como default, ¿cuántos realmente eran default?

Con threshold 0.50:

```text
Precision = 0.5955
```

---

### Recall

```text
Recall = TP / (TP + FN)
```

Responde:

> De todos los defaults reales, ¿cuántos logró detectar el modelo?

Con threshold 0.50:

```text
Recall = 0.7857
```

En este proyecto, el recall es especialmente importante porque queremos reducir falsos negativos.

---

### F1-score

```text
F1 = promedio armónico entre precision y recall
```

Sirve como balance entre ambas métricas.

Con threshold 0.50:

```text
F1 = 0.6775
```

---

## 14. ROC-AUC y PR-AUC

### ROC-AUC

El ROC-AUC mide la capacidad general del modelo para separar buenos y malos clientes.

Resultado:

```text
ROC-AUC = 0.9006
```

Interpretación:

> El modelo tiene buena capacidad de discriminación entre clientes que pagan y clientes que caen en default.

---

### PR-AUC

El PR-AUC es útil cuando hay clases desbalanceadas.

Resultado:

```text
PR-AUC = 0.7837
```

Interpretación:

> El modelo mantiene un desempeño razonable al enfocarse en la clase positiva `BAD = 1`.

---

## 15. Ajuste de threshold por matriz de costos

Se definió una matriz de costos académica:

```text
Costo falso positivo = 1
Costo falso negativo = 5
```

Esto significa que aprobar erróneamente a un cliente que cae en default cuesta 5 veces más que rechazar erróneamente a un cliente bueno.

El notebook probó thresholds entre 0.01 y 0.99 y eligió el que minimizó:

```text
costo_total = FP * costo_FP + FN * costo_FN
```

El mejor threshold fue:

```text
threshold = 0.43
```

---

## 16. Resultados con threshold ajustado por costo

Con threshold 0.43 se obtuvo:

```text
Matriz de confusión:
[[791 163]
 [ 41 197]]
```

Desglose:

| Métrica | Valor |
|---|---:|
| TN | 791 |
| FP | 163 |
| FN | 41 |
| TP | 197 |
| Precision | 0.5472 |
| Recall | 0.8277 |
| F1-score | 0.6589 |
| ROC-AUC | 0.9006 |
| PR-AUC | 0.7837 |

---

## 17. Comparación entre threshold 0.50 y 0.43

| Threshold | TN | FP | FN | TP | Precision | Recall | F1 |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0.50 | 827 | 127 | 51 | 187 | 0.5955 | 0.7857 | 0.6775 |
| 0.43 | 791 | 163 | 41 | 197 | 0.5472 | 0.8277 | 0.6589 |

Al bajar el threshold de 0.50 a 0.43:

- Aumentaron los verdaderos positivos: de 187 a 197.
- Bajaron los falsos negativos: de 51 a 41.
- Aumentaron los falsos positivos: de 127 a 163.
- Subió el recall: de 0.7857 a 0.8277.
- Bajó la precision: de 0.5955 a 0.5472.

Interpretación financiera:

> El modelo se volvió más estricto. Detecta más defaults, aunque también rechaza más clientes que realmente habrían pagado.

Esto es coherente con el objetivo del negocio: reducir falsos negativos.

---

## 18. Ejemplo de predicción individual

Se probó un solicitante de ejemplo:

```python
solicitante_ejemplo = {
    "LOAN": 140000,
    "MORTDUE": 50000,
    "VALUE": 201144.09,
    "REASON": "DebtCon",
    "JOB": "Other",
    "YOJ": 8,
    "DEROG": 0,
    "DELINQ": 0,
    "CLAGE": 180,
    "NINQ": 1,
    "CLNO": 20,
    "DEBTINC": 32
}
```

Resultado:

```python
{
    'prob_default': 0.04544929031272831,
    'pred_default': 0,
    'threshold': 0.43
}
```

Interpretación:

```text
Probabilidad estimada de default ≈ 4.54%
```

Como:

```text
4.54% < 43%
```

el modelo clasifica al solicitante como:

```text
pred_default = 0
```

Es decir, según el modelo HMEQ, el solicitante no parece riesgoso.

---

## 19. Conexión con el módulo Ames

En HMEQ existe una variable:

```python
VALUE
```

que representa el valor de la propiedad.

En el sistema completo, ese valor puede ser reemplazado o complementado por el valor estimado en Ames:

```text
valor_predicho Ames
valor_conservador Ames
```

Así se pueden calcular:

```text
LTV = LOAN / valor_propiedad
CLTV = (LOAN + MORTDUE) / valor_propiedad
```

Pero por prudencia financiera, se recomienda usar:

```text
LTV conservador = LOAN / valor_conservador
CLTV conservador = (LOAN + MORTDUE) / valor_conservador
```

Esto evita confiar demasiado en una posible sobreestimación del valor de la vivienda.

---

## 20. Conclusión del entregable

El Entregable 2 construye el módulo de clasificación crediticia del sistema.

Los aprendizajes principales son:

1. HMEQ permite modelar riesgo de default con `BAD`.
2. La regresión logística estima probabilidades de default.
3. Accuracy no es la métrica principal en este problema.
4. La matriz de confusión es central para entender el costo de los errores.
5. El falso negativo es el error más peligroso para el banco.
6. El threshold debe ajustarse por matriz de costos.
7. El modelo con threshold 0.43 reduce falsos negativos frente al threshold 0.50.
8. LTV y CLTV conectan el riesgo financiero con el valor de la propiedad.
9. Este módulo se integrará con Ames en el motor de decisión hipotecaria.

---

## 21. Prueba de ejecución

El notebook fue ejecutado correctamente y se generó la versión:

```text
Entregable_2_HMEQ_Clasificacion_ejecutado.ipynb
```

La ejecución terminó sin errores.
