# Predicción de producción apícola

[Ver ficha en el portfolio](https://francescoliver.github.io/colmenas.html)

Estimación de kilos de miel por colmena y comparación de una red neuronal con una regresión lineal.

## Pregunta de negocio

¿Mejora una red neuronal la estimación de producción frente a un modelo lineal?

Caso con 5.000 registros de colmenas. El objetivo fue estimar kilos de miel por temporada a partir de variables climáticas y de las colmenas.

## Método

1. Revisar valores nulos, duplicados y categorías.
2. Reservar 1.000 colmenas para prueba y ajustar el escalado en entrenamiento.
3. Comparar el MLP con una regresión lineal sobre exactamente las mismas colmenas.

## Visualización

![Produccion real frente a la predicha](archivos/real-vs-predicho.png)

## Resultados

El MAE pasó de 4,45 kg con la regresión lineal a 3,61 kg con el MLP, una reducción del 18,9 % en esta partición.

## Aplicación y alcance

El gráfico de valores reales y estimados permite localizar errores por tramo de producción antes de usar las predicciones para planificar.

## Archivos

- [Resultados comparados](archivos/evaluacion-colmenas.csv)
