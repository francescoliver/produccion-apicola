# Predicción de producción apícola

**Estimación de kilos de miel por colmena y temporada**  
Caso académico · 5.000 colmenas · Python, scikit-learn y Matplotlib

¿Mejora una red neuronal la previsión de cosecha frente a una regresión lineal? El ejercicio estima la producción a partir del clima, la flora, el estado de la colmena y las prácticas de manejo.

[Ver la ficha en el portfolio](https://francescoliver.github.io/colmenas.html)

## Resultados en 1.000 colmenas de prueba

| Modelo | MAE (kg) | RMSE (kg) | R² | MAPE |
| :--- | ---: | ---: | ---: | ---: |
| Regresión lineal | 4,45 | 5,58 | 0,677 | 11,35 % |
| **Red neuronal (MLP)** | **3,61** | **4,60** | **0,781** | **9,11 %** |

La red redujo el error absoluto medio un **18,9 %** respecto a la regresión lineal en la misma partición. En promedio, su estimación se desvió **3,61 kg por colmena** en el conjunto de prueba.

## Producción real frente a estimada

[![Producción de miel observada frente a la estimada por el MLP en el conjunto de prueba](archivos/real-vs-predicho.png)](archivos/real-vs-predicho.png)

Cada punto representa una colmena. Los puntos por encima de la diagonal indican sobreestimaciones y los que quedan por debajo indican subestimaciones.

## Qué variables aportaron más al modelo

Medí cuánto aumentaba el MAE al barajar por separado cada variable en el conjunto de prueba, con diez repeticiones por variable.

| Variable | Aumento medio del MAE |
| :--- | ---: |
| Temperatura media de primavera | +3,08 kg |
| Región climática | +2,46 kg |
| Superficie de flora melífera | +2,32 kg |
| Porcentaje de varroa | +1,29 kg |
| Tipo de colmena | +0,53 kg |

La región climática aportó más información predictiva que el tipo de colmena en esta evaluación. La importancia por permutación mide cuánto depende el modelo de cada variable. Una comparación causal de las regiones o los tipos de colmena requeriría controlar otras diferencias entre grupos.

## Cómo se construyó

1. **Exploración.** Revisé nulos, duplicados e identificadores repetidos. Definí los kilos de miel por temporada como objetivo y retiré el identificador de colmena de las entradas.
2. **Preparación.** Separé 4.000 colmenas de entrenamiento y 1.000 de prueba con `random_state=42`. Codifiqué la región y el tipo de colmena, alineé las columnas y apliqué un `StandardScaler` ajustado con entrenamiento.
3. **Modelado.** Entrené un `MLPRegressor` con dos capas de 100 y 50 neuronas, ReLU, Adam y parada temprana. Evalué ambos modelos en las mismas 1.000 colmenas.
4. **Interpretación.** Comparé los errores en kilos, revisé el gráfico de valores reales y estimados e hice una predicción de ejemplo para una colmena nueva.

Para aplicar el modelo a la planificación de cosecha, probaría su error en otras temporadas y zonas, especialmente en las colmenas de producción alta y baja.

## Archivo del proyecto

[Descargar la comparación de modelos (CSV)](archivos/evaluacion-colmenas.csv)
