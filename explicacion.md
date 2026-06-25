# Explicación del Entregable 1 — Regresión Ames Housing

## 1. Objetivo del entregable

El objetivo del primer entregable es construir un módulo de **valoración automática de viviendas** usando el dataset **Ames Housing**.

La idea es estimar el valor de mercado de una propiedad a partir de sus características físicas, ubicación y calidad. Este valor estimado luego servirá para calcular indicadores financieros como el **LTV** (*Loan-to-Value*) dentro del sistema hipotecario.

---

## 2. Dataset utilizado

El archivo usado fue:

```text
ames/train.csv
```

Este archivo contiene información de viviendas y su precio real de venta.

No se usó `ames/test.csv` para evaluación porque el archivo de prueba de Kaggle no contiene la variable objetivo `SalePrice`. Por eso, el archivo `train.csv` se dividió internamente en:

- **80% entrenamiento**: datos usados para ajustar el modelo.
- **20% prueba**: datos no vistos usados para evaluar el modelo.

---

## 3. Variable objetivo

La variable que se quiere predecir es:

```python
SalePrice
```

Esta representa el **precio final de venta de la vivienda**.

En términos estadísticos:

```text
SalePrice = variable respuesta / variable dependiente / target
```

---

## 4. Modelo 1: regresión lineal simple

El primer modelo fue una regresión lineal simple:

```text
SalePrice = β0 + β1 * GrLivArea + error
```

La única variable de entrada fue:

```python
GrLivArea
```

Significado:

> Área habitable sobre el nivel del suelo.

Este modelo se incluyó principalmente por valor académico, porque permite explicar los conceptos esenciales de regresión:

- Intercepto.
- Pendiente.
- Valor ajustado.
- Residuo.
- Error de predicción.
- R².

### Interpretación estadística

En una regresión simple:

- `β0` es el **intercepto**. Representa el valor esperado de `SalePrice` cuando `GrLivArea` es 0. En la práctica puede no tener interpretación realista, pero es necesario matemáticamente para construir la recta.
- `β1` es la **pendiente**. Indica cuánto cambia el precio esperado de la vivienda por cada unidad adicional de área habitable.
- El `error` representa la parte del precio que el modelo no logra explicar.

---

## 5. Modelo 2: regresión lineal múltiple

El segundo modelo fue una regresión lineal múltiple. A diferencia del modelo simple, este usa varias variables predictoras.

La forma general es:

```text
SalePrice = β0 + β1X1 + β2X2 + ... + βkXk + error
```

Este modelo mejora la predicción porque el precio de una vivienda no depende solo del tamaño, sino también de la calidad, ubicación, antigüedad y comodidades.

---

## 6. Variables utilizadas en la regresión múltiple

### Variables numéricas

```python
GrLivArea
TotalBsmtSF
LotArea
OverallQual
OverallCond
YearBuilt
YearRemodAdd
GarageCars
GarageArea
FullBath
```

| Variable | Significado |
|---|---|
| `GrLivArea` | Área habitable sobre el nivel del suelo |
| `TotalBsmtSF` | Área total del sótano |
| `LotArea` | Tamaño del lote o terreno |
| `OverallQual` | Calidad general de materiales y acabado |
| `OverallCond` | Condición general de la vivienda |
| `YearBuilt` | Año de construcción |
| `YearRemodAdd` | Año de remodelación |
| `GarageCars` | Capacidad del garaje medida en número de autos |
| `GarageArea` | Área del garaje |
| `FullBath` | Número de baños completos |

### Variables categóricas

```python
Neighborhood
MSZoning
```

| Variable | Significado |
|---|---|
| `Neighborhood` | Barrio o zona donde se encuentra la vivienda |
| `MSZoning` | Clasificación general de zonificación |

Estas variables no son numéricas, por lo que se transformaron con **One-Hot Encoding**.

---

## 7. ¿Qué es One-Hot Encoding?

La regresión lineal necesita trabajar con números. Por eso, una variable como:

```python
Neighborhood = "CollgCr"
```

no puede entrar directamente al modelo.

El **One-Hot Encoding** convierte una variable categórica en varias columnas binarias.

Ejemplo simplificado:

| Neighborhood | Neighborhood_CollgCr | Neighborhood_NAmes | Neighborhood_OldTown |
|---|---:|---:|---:|
| CollgCr | 1 | 0 | 0 |
| NAmes | 0 | 1 | 0 |
| OldTown | 0 | 0 | 1 |

Así el modelo puede incorporar el efecto de pertenecer a un barrio específico.

---

## 8. Modelo 3: regresión múltiple con logaritmo

El tercer modelo usó las mismas variables de la regresión múltiple, pero transformó la variable objetivo.

En lugar de predecir directamente:

```python
SalePrice
```

se predijo:

```python
log(SalePrice)
```

En código:

```python
y_train_log = np.log1p(y_train)
```

Luego, para volver a dólares, se aplicó:

```python
np.expm1(prediccion)
```

### ¿Por qué usar logaritmo?

Los precios de viviendas suelen tener una distribución sesgada hacia la derecha. Es decir, hay muchas casas de precio medio y pocas casas extremadamente caras.

La transformación logarítmica ayuda a:

- Reducir el efecto de valores extremos.
- Hacer los errores más proporcionales.
- Mejorar el comportamiento de los residuales.
- Obtener predicciones más estables.

Este fue el mejor modelo en la evaluación.

---

## 9. Métricas obtenidas

Los resultados fueron:

| Modelo | MAE | RMSE | R² |
|---|---:|---:|---:|
| Regresión simple: `GrLivArea` | 38,341 | 58,472 | 0.554 |
| Regresión múltiple | 20,192 | 34,795 | 0.842 |
| Regresión múltiple con `log(SalePrice)` | 17,452 | 27,796 | 0.899 |

El mejor modelo fue:

```text
Regresión múltiple con log(SalePrice)
```

porque tuvo:

- Menor MAE.
- Menor RMSE.
- Mayor R².

---

## 10. Explicación de las métricas

### MAE — Mean Absolute Error

El MAE mide el error absoluto promedio:

```text
MAE = promedio(|valor real - valor predicho|)
```

Interpretación:

> En promedio, cuánto se equivoca el modelo en dólares.

En el mejor modelo:

```text
MAE ≈ $17,452
```

Esto significa que, en promedio, el modelo se equivoca alrededor de 17 mil dólares.

---

### RMSE — Root Mean Squared Error

El RMSE también mide error, pero penaliza más los errores grandes:

```text
RMSE = raíz del promedio de los errores al cuadrado
```

Interpretación:

> Es una medida de error típica, especialmente sensible a equivocaciones grandes.

En el mejor modelo:

```text
RMSE ≈ $27,796
```

Este valor es importante en el contexto hipotecario porque una sobreestimación grande puede generar una mala decisión financiera.

---

### R² — Coeficiente de determinación

El R² mide qué proporción de la variabilidad de la variable objetivo es explicada por el modelo.

En el mejor modelo:

```text
R² ≈ 0.899
```

Interpretación:

> El modelo explica aproximadamente el 89.9% de la variabilidad observada en los precios de venta.

Un R² más alto suele indicar mejor ajuste, aunque no debe analizarse solo. También hay que revisar errores y residuales.

---

## 11. Valores ajustados y residuales

### Valor ajustado

El valor ajustado, o *fitted value*, es la predicción que hace el modelo para una observación.

```text
valor ajustado = valor predicho por el modelo
```

Ejemplo:

```text
Casa real: $200,000
Predicción del modelo: $190,000
Valor ajustado: $190,000
```

### Residual

El residual es la diferencia entre el valor real y el valor predicho:

```text
residual = valor real - valor predicho
```

Ejemplo:

```text
residual = 200,000 - 190,000 = 10,000
```

Si el residual es positivo, el modelo subestimó la vivienda.

Si el residual es negativo, el modelo sobreestimó la vivienda.

---

## 12. Importancia de los residuales

Los residuales permiten revisar si el modelo está cometiendo errores sistemáticos.

Se usaron gráficos como:

- Valor real vs valor predicho.
- Valores ajustados vs residuales.
- Histograma de residuales.

Un buen modelo debería tener residuales relativamente centrados alrededor de cero, sin patrones muy claros.

Si los residuales muestran una curva, puede indicar que la relación no es completamente lineal.

Si los residuales aumentan mucho para casas caras, puede indicar heterocedasticidad, es decir, errores más grandes en ciertos rangos de precio.

---

## 13. Función final de predicción

El notebook construyó una función conceptual:

```python
predecir_valor_propiedad(datos_propiedad)
```

Esta función recibe las características de una vivienda y devuelve:

```python
valor_predicho
valor_conservador
margen_error
```

---

## 14. Inputs de la función final

Ejemplo de entrada:

```python
casa_ejemplo = {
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

Estas son las mismas variables usadas en la regresión múltiple y en el modelo logarítmico.

---

## 15. Resultado del ejemplo

Para el caso simulado, se obtuvo:

```text
Préstamo solicitado: $140,000.00
Valor predicho:       $201,144.09
Valor conservador:   $173,347.60
LTV con predicción:  69.60%
LTV conservador:     80.76%
```

---

## 16. Interpretación financiera del resultado

El modelo estima que la propiedad vale aproximadamente:

```text
$201,144.09
```

Si el cliente solicita:

```text
$140,000
```

entonces el LTV usando el valor predicho es:

```text
LTV = 140,000 / 201,144.09 = 69.60%
```

A primera vista, parece un préstamo relativamente seguro porque el préstamo representa menos del 80% del valor estimado.

Sin embargo, el modelo puede equivocarse. Por eso se calcula un valor conservador:

```text
Valor conservador = Valor predicho - RMSE
```

En este caso:

```text
Valor conservador = 201,144.09 - 27,796.49 = 173,347.60
```

Con ese valor conservador:

```text
LTV conservador = 140,000 / 173,347.60 = 80.76%
```

La interpretación cambia: el préstamo ya no está por debajo del 80%, sino ligeramente por encima. Esto podría llevar el caso a revisión manual o a pedir mayor cuota inicial.

---

## 17. ¿Qué es LTV?

LTV significa **Loan-to-Value**.

Mide qué proporción del valor de la propiedad representa el préstamo solicitado.

```text
LTV = monto del préstamo / valor de la propiedad
```

Ejemplo:

```text
Préstamo = $80,000
Valor de propiedad = $100,000
LTV = 80,000 / 100,000 = 0.80 = 80%
```

Mientras más alto el LTV, mayor riesgo para el banco.

---

## 18. Riesgo de sobreestimación

El caso crítico del proyecto es el siguiente:

```text
El cliente pide $80,000.
El modelo predice que la casa vale $100,000.
LTV aparente = 80%.
```

Pero si la casa realmente vale solo:

```text
$70,000
```

entonces:

```text
LTV real = 80,000 / 70,000 = 114%
```

Esto significa que, si el cliente no paga y el banco embarga la casa, la propiedad no alcanza para recuperar todo el préstamo.

Por eso, en un sistema financiero, no se debe usar únicamente el valor predicho. Se necesita un margen de seguridad.

---

## 19. Valor conservador

Para controlar el riesgo de sobreestimación, se definió:

```text
valor conservador = valor predicho - RMSE
```

Este método es simple y académico, pero útil para explicar el riesgo.

En el proyecto:

```text
RMSE ≈ $27,796.49
```

Por lo tanto, al valor predicho se le resta ese margen de error.

Esto ayuda a construir un LTV más prudente:

```text
LTV conservador = préstamo / valor conservador
```

---

## 20. Conclusión del entregable

El Entregable 1 construye el primer módulo del sistema hipotecario: el módulo de valoración de propiedad.

Los aprendizajes principales son:

1. Una regresión simple permite explicar los conceptos básicos de ajuste y residuales.
2. Una regresión múltiple mejora la predicción al incorporar más factores.
3. La transformación logarítmica de `SalePrice` produjo el mejor desempeño.
4. El RMSE no solo sirve como métrica estadística, también puede usarse como margen conservador de riesgo.
5. En finanzas, una predicción demasiado optimista puede llevar a aprobar préstamos peligrosos.
6. El LTV debe calcularse idealmente con un valor conservador, no solo con el valor predicho.

Este módulo alimentará los siguientes entregables, especialmente el cálculo de LTV/CLTV y el motor de decisión hipotecaria.
