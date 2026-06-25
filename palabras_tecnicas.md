# Palabras técnicas del proyecto Ames + HMEQ

## 1. Regresión

Modelo estadístico usado para predecir una variable numérica continua.

En este proyecto:

```text
Regresión Ames → predice SalePrice
```

Ejemplo:

```text
Predecir que una casa vale $201,144.09
```

---

## 2. Clasificación

Modelo estadístico usado para predecir una categoría o clase.

En este proyecto:

```text
Clasificación HMEQ → predice BAD = 0 o BAD = 1
```

Donde:

```text
BAD = 0 → cliente paga
BAD = 1 → cliente cae en default
```

---

## 3. SalePrice

Variable objetivo del dataset Ames.

Significa:

```text
Precio final de venta de la vivienda
```

Es la variable que el modelo de regresión intenta predecir.

---

## 4. BAD

Variable objetivo del dataset HMEQ.

Codificación:

```text
BAD = 0 → cliente pagó correctamente
BAD = 1 → cliente cayó en default o morosidad severa
```

Es la variable que el modelo de clasificación intenta predecir.

---

## 5. Default

Situación en la que un cliente no cumple con el pago de su deuda.

En el proyecto, default se representa con:

```text
BAD = 1
```

---

## 6. Probabilidad de default

Probabilidad estimada de que el cliente caiga en default.

En el modelo HMEQ:

```text
prob_default = P(BAD = 1 | datos del cliente)
```

Ejemplo:

```text
prob_default = 0.9364 = 93.64%
```

Significa que el modelo estima una probabilidad muy alta de default.

---

## 7. Threshold

Umbral usado para convertir una probabilidad en una decisión de clase.

Ejemplo:

```text
threshold = 0.43
```

Regla:

```text
Si prob_default >= 0.43 → clasificar como default
Si prob_default < 0.43 → clasificar como no default
```

---

## 8. Threshold ajustado por costos

Threshold elegido considerando que algunos errores son más graves que otros.

En este proyecto:

```text
Costo falso positivo = 1
Costo falso negativo = 5
```

Como el falso negativo es más costoso, se baja el threshold para detectar más defaults.

---

## 9. Falso positivo

Caso en el que el modelo predice default, pero el cliente realmente habría pagado.

```text
Predicción: default
Realidad: paga
```

Impacto financiero:

```text
El banco pierde un posible buen cliente.
```

---

## 10. Falso negativo

Caso en el que el modelo predice que el cliente pagará, pero realmente cae en default.

```text
Predicción: paga
Realidad: default
```

Impacto financiero:

```text
El banco aprueba un crédito riesgoso.
```

Es el error más peligroso del proyecto.

---

## 11. Verdadero positivo

Caso en el que el modelo predice default y el cliente realmente cae en default.

```text
Predicción: default
Realidad: default
```

Impacto:

```text
El banco detecta correctamente un riesgo.
```

---

## 12. Verdadero negativo

Caso en el que el modelo predice que el cliente pagará y realmente paga.

```text
Predicción: paga
Realidad: paga
```

Impacto:

```text
El banco aprueba correctamente a un buen cliente.
```

---

## 13. Matriz de confusión

Tabla que resume los aciertos y errores de un modelo de clasificación.

Forma típica:

```text
[[TN FP]
 [FN TP]]
```

En el proyecto:

```text
[[790 164]
 [ 41 197]]
```

Interpretación:

```text
TN = 790
FP = 164
FN = 41
TP = 197
```

---

## 14. Precision

Mide qué tan confiables son las predicciones positivas del modelo.

Fórmula:

```text
Precision = TP / (TP + FP)
```

Pregunta que responde:

```text
De todos los clientes que marqué como default, ¿cuántos realmente eran default?
```

---

## 15. Recall

Mide cuántos casos positivos reales detecta el modelo.

Fórmula:

```text
Recall = TP / (TP + FN)
```

Pregunta que responde:

```text
De todos los clientes que realmente cayeron en default, ¿cuántos detecté?
```

En este proyecto es una métrica muy importante porque se quiere reducir falsos negativos.

---

## 16. F1-score

Métrica que combina precision y recall.

Es útil cuando se busca un balance entre detectar defaults y no marcar demasiados buenos clientes como riesgosos.

---

## 17. ROC-AUC

Mide la capacidad general del modelo para separar las clases.

En este proyecto:

```text
ROC-AUC = 0.9006
```

Interpretación:

```text
El modelo tiene buena capacidad para distinguir clientes buenos de clientes riesgosos.
```

---

## 18. PR-AUC

Área bajo la curva Precision-Recall.

Es útil cuando hay desbalance de clases.

En problemas de default, suele ser importante porque los clientes que caen en default normalmente son minoría.

---

## 19. MAE

Mean Absolute Error.

Mide el error absoluto promedio de un modelo de regresión.

Fórmula conceptual:

```text
MAE = promedio(|valor real - valor predicho|)
```

En el proyecto Ames:

```text
MAE ≈ $17,452.33
```

---

## 20. RMSE

Root Mean Squared Error.

Mide el error típico del modelo, penalizando más los errores grandes.

En el proyecto Ames:

```text
RMSE ≈ $27,796.49
```

Se usa como margen de seguridad para calcular el valor conservador.

---

## 21. R²

Coeficiente de determinación.

Mide qué proporción de la variabilidad de la variable objetivo es explicada por el modelo.

En Ames:

```text
R² ≈ 0.8993
```

Interpretación:

```text
El modelo explica aproximadamente el 89.93% de la variabilidad de los precios.
```

---

## 22. Valor predicho

Valor estimado por el modelo.

En Ames:

```text
Valor predicho = precio estimado de la vivienda
```

Ejemplo:

```text
Valor predicho = $201,144.09
```

---

## 23. Valor conservador

Valor prudente usado para evitar sobreestimar la vivienda.

En el proyecto:

```text
valor_conservador = valor_predicho - RMSE
```

Ejemplo:

```text
valor_conservador = 201,144.09 - 27,796.49
valor_conservador = 173,347.60
```

Sirve para calcular un LTV más seguro.

---

## 24. LTV

Loan-to-Value.

Mide qué proporción del valor de la propiedad representa el préstamo solicitado.

Fórmula:

```text
LTV = LOAN / VALUE
```

En el motor se usa:

```text
LTV conservador = LOAN / valor_conservador
```

Ejemplo:

```text
LOAN = 140,000
valor_conservador = 173,347.60
LTV conservador = 140,000 / 173,347.60 = 80.76%
```

Interpretación:

```text
Mientras más alto el LTV, mayor riesgo para el banco.
```

---

## 25. CLTV

Combined Loan-to-Value.

Mide la deuda total respaldada por la propiedad.

Fórmula:

```text
CLTV = (LOAN + MORTDUE) / VALUE
```

En el motor se usa:

```text
CLTV conservador = (LOAN + MORTDUE) / valor_conservador
```

Ejemplo:

```text
LOAN = 140,000
MORTDUE = 50,000
valor_conservador = 173,347.60
CLTV conservador = (140,000 + 50,000) / 173,347.60 = 109.61%
```

Interpretación:

```text
CLTV mayor a 100% significa que la deuda total supera el valor conservador de la propiedad.
```

---

## 26. MORTDUE

Monto pendiente de hipoteca existente.

Se usa para calcular CLTV.

Ejemplo:

```text
MORTDUE = $50,000
```

Significa que el cliente ya tiene una deuda hipotecaria pendiente de 50 mil dólares.

---

## 27. LOAN

Monto del nuevo préstamo solicitado.

Ejemplo:

```text
LOAN = $140,000
```

---

## 28. VALUE

Valor de la propiedad dentro de HMEQ.

En el motor integrado, este valor se reemplaza por el valor estimado desde Ames:

```text
VALUE = valor_conservador Ames
```

---

## 29. Riesgo de garantía

Riesgo asociado a que la propiedad no cubra suficientemente el préstamo.

Se mide con:

```text
LTV
CLTV
```

Un cliente puede tener baja probabilidad de default, pero si su CLTV es mayor a 100%, la operación sigue siendo riesgosa.

---

## 30. Riesgo crediticio

Riesgo asociado a que el cliente no pague.

Se mide con:

```text
prob_default
```

Este riesgo viene del modelo HMEQ.

---

## 31. Revisión manual

Decisión intermedia.

Se usa cuando el caso no es claramente bueno ni claramente malo.

Ejemplo:

```text
prob_default baja, pero CLTV conservador mayor a 100%
```

Esto indica que el cliente parece bueno, pero la garantía no cubre cómodamente la deuda total.

---

## 32. Aprobar

Decisión positiva.

Se usa cuando:

```text
prob_default baja
LTV conservador bajo
CLTV conservador aceptable
```

---

## 33. Rechazar

Decisión negativa.

Se usa cuando:

```text
prob_default alta
LTV conservador muy alto
CLTV conservador muy alto
```

O cuando una combinación de estos factores hace que la operación sea demasiado riesgosa.

---

## 34. Integración modular

Forma correcta de combinar Ames y HMEQ sin unir registros artificialmente.

```text
Ames estima el valor de la propiedad.
HMEQ estima el riesgo del cliente.
El motor combina ambos resultados.
```

Esto evita crear relaciones falsas entre datasets distintos.

---

## 35. Fuga de datos

Error metodológico que ocurre cuando información del conjunto de prueba se usa durante el entrenamiento.

En el proyecto se evita usando:

```text
train/test split antes de entrenar
pipelines de preprocesamiento
threshold calculado sobre predicciones de test solo con fines académicos de demostración
```

En un sistema real, el threshold debería ajustarse con validación o cross-validation, no con el test final.
