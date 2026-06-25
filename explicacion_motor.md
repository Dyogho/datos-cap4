# Explicación del Entregable 3 — Motor de Decisión Hipotecaria Ames + HMEQ

## 1. Objetivo del entregable

El tercer entregable integra los dos modelos construidos previamente:

1. **Modelo Ames:** estima el valor de mercado de una vivienda.
2. **Modelo HMEQ:** estima la probabilidad de default del solicitante.

La finalidad es simular un sistema académico de evaluación hipotecaria que recomiende una de tres decisiones:

```text
Aprobar
Revisión manual
Rechazar
```

La integración no se realiza uniendo filas de Ames y HMEQ, porque los datasets no representan los mismos clientes ni las mismas propiedades. La integración se hace a nivel de flujo:

```text
Ames predice valor de propiedad → se calcula LTV/CLTV → HMEQ estima default → motor decide
```

---

## 2. Inputs del motor

El motor recibe dos grupos de datos.

---

## 2.1 Inputs de propiedad — Ames

Estos datos describen la vivienda y entran al modelo de regresión Ames.

```python
{
    "GrLivArea": 1600,
    "TotalBsmtSF": 900,
    "LotArea": 8500,
    "OverallQual": 7,
    "OverallCond": 5,
    "YearBuilt": 2005,
    "YearRemodAdd": 2005,
    "GarageCars": 2,
    "GarageArea": 480,
    "FullBath": 2,
    "Neighborhood": "CollgCr",
    "MSZoning": "RL"
}
```

| Variable | Significado |
|---|---|
| `GrLivArea` | Área habitable sobre el nivel del suelo |
| `TotalBsmtSF` | Área total del sótano |
| `LotArea` | Tamaño del terreno |
| `OverallQual` | Calidad general de la vivienda |
| `OverallCond` | Condición general de la vivienda |
| `YearBuilt` | Año de construcción |
| `YearRemodAdd` | Año de remodelación |
| `GarageCars` | Capacidad del garaje en número de autos |
| `GarageArea` | Área del garaje |
| `FullBath` | Número de baños completos |
| `Neighborhood` | Barrio |
| `MSZoning` | Tipo de zonificación |

Estos inputs producen:

```text
valor_predicho
valor_conservador
```

---

## 2.2 Inputs financieros — HMEQ

Estos datos describen al solicitante y su situación crediticia.

```python
{
    "LOAN": 140000,
    "MORTDUE": 50000,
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

| Variable | Significado |
|---|---|
| `LOAN` | Monto del préstamo solicitado |
| `MORTDUE` | Deuda hipotecaria existente |
| `REASON` | Motivo del préstamo |
| `JOB` | Tipo de empleo |
| `YOJ` | Años en el empleo actual |
| `DEROG` | Reportes negativos graves |
| `DELINQ` | Líneas morosas |
| `CLAGE` | Antigüedad de la línea de crédito más antigua |
| `NINQ` | Consultas recientes de crédito |
| `CLNO` | Número de líneas de crédito |
| `DEBTINC` | Ratio deuda/ingreso |

En el motor integrado, la variable `VALUE` no se ingresa directamente desde HMEQ, sino que se reemplaza por el valor conservador estimado desde Ames:

```text
VALUE = valor_conservador Ames
```

Así se evita confiar en una valoración demasiado optimista.

---

## 3. Flujo estadístico del motor

El flujo es:

```text
1. Ingresan características de la propiedad.
2. Ames predice el valor de la vivienda.
3. Se calcula un valor conservador restando el RMSE.
4. Con ese valor se calculan LTV y CLTV conservadores.
5. Ingresan datos financieros del solicitante.
6. HMEQ estima probabilidad de default.
7. Se compara la probabilidad contra un threshold ajustado por costos.
8. El motor combina riesgo crediticio + riesgo de garantía.
9. Se emite una decisión final.
```

---

## 4. Estadísticos usados por Ames

El modelo Ames obtuvo:

```text
MAE : $17,452.33
RMSE: $27,796.49
R²  : 0.8993
```

### MAE

El MAE indica el error absoluto promedio del modelo. En este caso, el modelo se equivoca en promedio cerca de 17 mil dólares.

### RMSE

El RMSE penaliza más los errores grandes. Aquí vale aproximadamente:

```text
$27,796.49
```

Este valor se usa como margen de seguridad:

```text
valor_conservador = valor_predicho - RMSE
```

### R²

El R² fue aproximadamente 0.8993. Esto significa que el modelo explica alrededor del 89.93% de la variabilidad de los precios de vivienda.

---

## 5. Estadísticos usados por HMEQ

El modelo HMEQ obtuvo:

```text
Threshold óptimo por costo: 0.43
Precision: 0.5457
Recall:    0.8277
F1-score:  0.6578
ROC-AUC:   0.9006
PR-AUC:    0.7838
```

La matriz de confusión fue:

```text
[[790 164]
 [ 41 197]]
```

Interpretación:

| Elemento | Valor | Significado |
|---|---:|---|
| TN | 790 | Clientes buenos aprobados correctamente |
| FP | 164 | Clientes buenos marcados como riesgo |
| FN | 41 | Clientes riesgosos que el modelo dejaría pasar |
| TP | 197 | Defaults detectados correctamente |

El falso negativo es el error más peligroso, porque significa aprobar a un cliente que realmente cae en default.

---

## 6. Threshold ajustado por costos

No se usó el threshold clásico de 0.50. Se ajustó según una matriz de costos:

```text
Costo falso positivo = 1
Costo falso negativo = 5
```

Esto significa que aprobar a un cliente que cae en default se considera 5 veces más grave que rechazar a un cliente bueno.

El mejor threshold encontrado fue:

```text
0.43
```

Entonces:

```text
Si prob_default >= 0.43 → cliente riesgoso
Si prob_default < 0.43 → cliente no riesgoso según el modelo
```

---

## 7. Reglas de decisión

El motor usa reglas académicas basadas en riesgo de cliente y riesgo de garantía.

### Aprobar

Se aprueba cuando:

```text
prob_default baja
LTV conservador menor a 80%
CLTV conservador menor a 95%
```

Interpretación:

> El cliente parece poco riesgoso y la propiedad cubre adecuadamente el préstamo.

---

### Revisión manual

Se manda a revisión cuando hay señales mixtas.

Ejemplo:

```text
prob_default baja, pero CLTV conservador mayor a 100%
```

Interpretación:

> El cliente parece bueno, pero la garantía no cubre cómodamente la deuda total.

---

### Rechazar

Se rechaza cuando el riesgo es alto.

Ejemplos:

```text
prob_default >= threshold y LTV alto
LTV conservador mayor a 95%
CLTV conservador mayor a 110%
```

Interpretación:

> El cliente es riesgoso y/o la propiedad no cubre suficientemente el préstamo.

---

## 8. Resultados de los casos simulados

| Caso | Prob. default | Threshold | LTV conservador | CLTV conservador | Decisión |
|---|---:|---:|---:|---:|---|
| Caso 1 — Bajo riesgo | 2.43% | 43% | 69.23% | 80.76% | Aprobar |
| Caso 2 — Riesgo intermedio | 4.31% | 43% | 80.76% | 109.61% | Revisión manual |
| Caso 3 — Alto riesgo | 93.64% | 43% | 100.95% | 141.33% | Rechazar |

---

## 9. Por qué el caso 1 se aprueba

El caso 1 tiene:

```text
Probabilidad de default = 2.43%
Threshold = 43%
LTV conservador = 69.23%
CLTV conservador = 80.76%
```

La probabilidad de default es muy baja y está muy por debajo del threshold.

Además, el préstamo representa solo el 69.23% del valor conservador de la propiedad.

La deuda total también está por debajo del valor conservador.

Por eso:

```text
Decisión = Aprobar
```

---

## 10. Por qué el caso 2 va a revisión manual

El caso 2 tiene:

```text
Probabilidad de default = 4.31%
Threshold = 43%
LTV conservador = 80.76%
CLTV conservador = 109.61%
```

La probabilidad de default es baja, por lo tanto el cliente no parece riesgoso desde el punto de vista crediticio.

Sin embargo, el CLTV conservador es mayor a 100%:

```text
CLTV conservador = 109.61%
```

Eso significa que:

```text
LOAN + MORTDUE > valor conservador de la propiedad
```

La garantía no cubre cómodamente toda la deuda.

Por eso no se rechaza automáticamente, pero tampoco se aprueba directamente.

```text
Decisión = Revisión manual
```

---

## 11. Por qué el caso 3 se rechaza

El caso 3 tiene:

```text
Probabilidad de default = 93.64%
Threshold = 43%
LTV conservador = 100.95%
CLTV conservador = 141.33%
```

La probabilidad de default supera ampliamente el threshold:

```text
93.64% > 43%
```

Además, el préstamo solicitado es mayor que el valor conservador de la vivienda:

```text
LTV conservador > 100%
```

Y la deuda total supera ampliamente la garantía:

```text
CLTV conservador = 141.33%
```

Este caso falla tanto en riesgo crediticio como en riesgo de garantía.

```text
Decisión = Rechazar
```

---

## 12. Relación con el capítulo 4

El capítulo 4 se relaciona con la parte de **regresión**.

En este proyecto aparece en el módulo Ames:

```text
Modelo de regresión → predice SalePrice
```

Conceptos del capítulo 4 usados:

1. Variable respuesta: `SalePrice`.
2. Variables predictoras: características de la vivienda.
3. Valores ajustados: precio predicho por el modelo.
4. Residuales: diferencia entre precio real y precio predicho.
5. MAE: error absoluto promedio.
6. RMSE: error típico penalizando errores grandes.
7. R²: variabilidad explicada por el modelo.
8. Transformación logarítmica de la variable objetivo.
9. Uso del error del modelo para tomar decisiones prudentes.

La conexión más importante es:

```text
El RMSE del modelo de regresión se usa como margen conservador en el motor hipotecario.
```

---

## 13. Relación con el capítulo 5

El capítulo 5 se relaciona con la parte de **clasificación**.

En este proyecto aparece en el módulo HMEQ:

```text
Modelo de clasificación → predice BAD
```

Conceptos del capítulo 5 usados:

1. Variable objetivo binaria: `BAD`.
2. Regresión logística.
3. Probabilidad predicha de default.
4. Threshold de clasificación.
5. Matriz de confusión.
6. Verdaderos positivos.
7. Falsos positivos.
8. Falsos negativos.
9. Verdaderos negativos.
10. Precision.
11. Recall.
12. F1-score.
13. ROC-AUC.
14. PR-AUC.
15. Ajuste de threshold según costos.

La conexión más importante es:

```text
El threshold no se elige por defecto en 0.50, sino con matriz de costos.
```

---

## 14. Conclusión general

El motor integra estadística predictiva con reglas de negocio financiero.

No decide únicamente por la probabilidad de default ni únicamente por el valor de la vivienda.

Combina:

```text
Valor predicho
Valor conservador
RMSE
LTV conservador
CLTV conservador
Probabilidad de default
Threshold ajustado por costos
```

Por eso las decisiones son diferentes:

- Se **aprueba** cuando el riesgo crediticio es bajo y la garantía es suficiente.
- Se manda a **revisión manual** cuando hay señales mixtas.
- Se **rechaza** cuando hay alta probabilidad de default o garantía insuficiente.
