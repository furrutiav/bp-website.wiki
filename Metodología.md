# Problema de Bongard como clasificación

Para "resolver" un BP, lo reformulamos como un problema de Machine Learning. Cada celda se considerará como un dato, etiquetados con el lado al cual corresponden. Con ello, se modela un BP como un problema de clasificación, donde la respuesta del BP estará dada por la regla de decisión del clasificador. 

Existen dos problemas fundamentales que tuvimos que resolver:

* Tenemos solamente 12 datos en total. Esto es problemático para cualquier clasificador por varias razones. Por un lado, cualquier modelo (salvo uno extremadamente simple) tenderá a sobreajustar. Por otro lado, validaciones como hold-out es desconfiable, por lo que hay que considerar otra forma.
* Hay que diseñar los atributos de una imagen de una forma utilizable para el clasificador, que permita una regla de decisión lo suficientemente simple. 

En adelante se detallará las maneras en que lidiamos con estos problemas. 

# Esquema de validación

Para lograr una validación aceptable, se decide como estrategia de cross-validation leave 2-out estratificado, es decir, se elige un elemento de cada clase para crear el conjunto de test, y se evalúa si el clasificador predice ambos correctamente, retornando un score binario.

<img src="https://github.com/furrutiav/bp-website/blob/master/bp_images/dibujo-l2o.png" alt="TODO: Poner esquema acá" width="500"/>

El score final del modelo es el promedio de los scores para los 36 clasificadores generados. En particular, un BP se considera resuelto solamente si cada una de estas combinaciones logró predicciones perfectas. Este criterio estricto minimiza el riesgo que las predicciones correctas sean azarosas.

Sin embargo, uno puede notar que este criterio puede ser innecesariamente estricto, ya que al considerar un BP con 10 de sus celdas (como el train set lo hace), puede que otra solución aparezca además de la original, tal como se vé en el siguiente ejemplo:

<img src="https://github.com/furrutiav/bp-website/blob/master/bp_images/dibujo_debilidad_l2o.jpg" alt="Contraejemplo" width="500"/>

Una solución del problema completa es que las figuras de la izquierda son polígonos, y en la derecha no. Sin embargo, si eliminamos el rectángulo (como lo hace nuestro clasificador en la validación), entonces se genera otra solución: Las figuras de la izquierda son triángulos, y en la derecha no. 

En particular, esta segunda solución clasifica al cuadrado al lado derecho erroneamente, por lo que un algoritmo que encuentre este patrón no será considerado una solución, a pesar de que este sea comportamiento sea uno de esperar. 
Por esto, se proponen otras nociones de resolución alternativas no implementadas actualmente:

* Lograr un Out-of-bag score dado por un clasificador Bagging sobre algún umbral fijo. 
* Determinar que los 12 datos sean linealmente separables. 

# TODO: Diseño de atributos
...

Se construye manualmente un conjunto de atributos _A_ donde cada atributo es una función que recibe un segmento y entrega un valor numérico.

<img src="https://github.com/furrutiav/bp-website/blob/master/bp_images/dibujo-rep.png" alt="TODO: Poner esquema acá" width="500"/>

## Primitivas
## Atributos con formula
### Proporción entre areas
Se define `rho_A` como la razon entre el area dentro del contorno `A_Gamma` y el area de la envoltura convexa `A_C`.

Este atributo permite medir la convexidad de un segmento.