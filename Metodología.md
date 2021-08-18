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

En particular, esta segunda solución clasifica al cuadrado al lado derecho erroneamente, por lo que un algoritmo que encuentre este patrón no será considerado una solución, a pesar de que este comportamiento sea uno de esperar. 
Por esto, se proponen otras nociones de resolución alternativas no implementadas actualmente:

* Lograr un Out-of-bag score dado por un clasificador Bagging sobre algún umbral fijo. 
* Determinar que los 12 datos sean linealmente separables. 

# TODO: Diseño de atributos
Esta tarea consiste en transformar la imagen de un BP a una representacion tabulada, tal que cada fila es un vector que captura las propiedades de una celda. Tal como se pudo observar en la seccion de introduccion, la resolucion de cada problema se reduce en buscar la(s) propiedad(es) geometrica(s) de los segmentos de cada celda que hacen comunes a las de un lado, y distintos entre lados. En general, esta manera de encontrar la solucion no es sufiente, logrando resolver una clase bastante pequeña de problemas. Antes de detallar esto, sera util entender el vocabulario utilizado.
## Preliminar
<img src="https://github.com/furrutiav/bp-website/blob/master/bp_images/dibujo-pre.png" alt="TODO: Poner esquema acá" width="600"/>

Siguiendo la ilustracion de arriba, y como ya se explico antes, un BP se representa por 12 celdas. Cada una de estas celdas tendra un indice (p.ej. E_9 para la novena celda), donde las primera 6 seran del lado izquierdo y las 6 restantes del lado derecho. Cada celda se compone de un fondo (blanco) y un conjunto de segmentos o figuras (en negro), donde un segmento es una componente conexa de lo que no es fondo. Se le llamara elemento a un trozo (importante) del segmento.

## Clases de BP
Para enfrentar los desafíos mencionados, se separan los BP en dos clases, pues estos tendrán distintos diseño de atributos.

* BP clase 0: cada celda se compone de a lo mas un segmento.
* BP clase 1: no es clase 0.

Los BP clase 1, ademas de ver propiedades topologicas de cada segmento, su solucion utiliza relaciones entre figuras (como colinealidad, posicion relativa, contencion, numerosidad), es por ello que la codificacion entre clases de BP debe de ser distinta.

La clase 0 puede ser dividida en dos grupos, donde a uno de ellos llamaremos especiales (denotados con un asterisco, p.ej. BP069*). Se dira que un BP es clase 0 especial si la solucion requiere distinguir elementos sobre el unico segmento.

La clase 1 es una familia mas diversa de problemas, es por esto que se dedicara a resolver una subclase de esta relacionado con numerosidad, i.e. que se responde con preguntas de cantidad de segmentos de una determinada forma. 
### Ejemplos
Ejemplo de BP Clase 0:
>![BP063](http://www.foundalis.com/res/bps/bongard/p063.gif)
<details>
  <summary>Solución BP063</summary>
  
  >Figuras en la izquierda tienen sombreado hacia la derecha, a la derecha tienen sombreado hacia la izquierda.
  
</details>

Ejemplo de BP Clase 0 especial:
>![BP020](http://www.foundalis.com/res/bps/bongard/p020.gif)
<details>
  <summary>Solución BP020</summary>
  
  >Figuras en la izquierda tienen un punto a cada lado del cuello, a la derecha tienen ambos puntos a un lado del cuello.
  
</details>

Ejemplo de BP Clase 1 (numerosidad):
>![BP021](http://www.foundalis.com/res/bps/bongard/p021.gif)
<details>
  <summary>Solución BP021</summary>
  
  >Las celdas en la izquierda poseen figuras pequeñas, a la derecha no.
  
</details>

Ejemplo de BP Clase 1 (no numerosidad):
>![BP047](http://www.foundalis.com/res/bps/bongard/p047.gif)
<details>
  <summary>Solución BP047</summary>
  
  >Las celdas en la izquierda hay triangulos dentro de circulos, a la derecha hay circulos dentro de triangulos.
  
</details>

### Tabla de clases de BP
<img src="https://github.com/furrutiav/bp-website/blob/master/bp_images/tab0.png" width="600"/>

## BP Clase 0

La representacion de una celda debe de capturar propiedades topologicas tanto locales (p.ej. convexidad) como globales (p.ej. posicion relativa a la celda). Cada una de estas propiedades sera determinada por una funcion que recibe un segmento y reduce en un valor numerico la propiedad deseada del segmento. Tal funcion sera nombrada como atributo. En lo que sigue, se definira un conjunto A de atributos general (o funciones que capturan propiedades relevantes).

<img src="https://github.com/furrutiav/bp-website/blob/master/bp_images/dibujo-rep.png" alt="TODO: Poner esquema acá" width="500"/>

### Primitivas

Para generar el vector de atributos de una celda, se utiliza la libreria de procesamiento de imagenes [OpenCV](https://docs.opencv.org/2.4/modules/imgproc/doc/structural_analysis_and_shape_descriptors.html). Las primitivas para calcular los atribtuos son:

* `m`: Cantidad de puntos en la imagen (o pixeles activos).
* `A_Gamma`: Area dentro del contorno.
* `A_C`: Area dentro de la envolura convexa.
* `P_Gamma`: Perimetro del contorno.
* `P_C`: Perimetro de la envoltura convexa.
* `{M_ij}`: Momentos de la imagen.
* `{mu_ij}`: Momentos invariantes bajo traslacion.
* `{nu_ij}`: Momentos invariantes bajo ponderacion y traslacion.
* `{H_ij}`: Momentos de Hu, [(Hu, 1962)](https://ieeexplore.ieee.org/document/1057692). (Momentos invariantes bajo rotacion, ponderacion y traslacion).

### Atributos con formula

Aquellos atributos que requieren formula o son primitivas que se le aplican transformaciones, son especificados en lo que sigue:

#### Proporción entre areas
Se define `rho_A` como la razon entre el area dentro del contorno (`A_Gamma`) y el area de la envoltura convexa (`A_C`).

Este atributo permite cuantificar la convexidad de un segmento.

<img src="https://github.com/furrutiav/bp-website/blob/master/bp_images/ex-proporcion-areas.png" width="250" />

#### Proporción entre perimetros
Analogamente, se denota por `rho_P` a la razón entre el perimetro del contorno (`P_Gamma`) y el perimetro de la envoltura convexa (`P_C`).

Este atributo permite cuantificar la suavidad del contorno de un segmento.

<img src="https://github.com/furrutiav/bp-website/blob/master/bp_images/ex-proporcion-perimetros.png" width="250" />

#### Circularidad del contorno
Su formula se puede encontrar en [Circularity index](https://doi.org/10.1016/j.patcog.2006.10.020)

Tal como lo dice su nombre, permite cuantificar la circularidad del contorno. En particular, cuan circular es el segmento.

<img src="https://github.com/furrutiav/bp-website/blob/master/bp_images/ex-circularidad-contorno.png" width="250" />

#### Circularidad de la envoltura convexa
Esta vez, permite cuantificar la circularidad de la envoltura convexa. Se puede interpretar como la circularidad global del segmento.

<img src="https://github.com/furrutiav/bp-website/blob/master/bp_images/ex-circularidad-envoltura-convexa.png" width="250" />

#### Elipticidad
Su formula se puede encontrar en [Shape ellipticity from Hu moment invariants](https://doi.org/10.1016/j.amc.2013.10.062).

Este atributo evalua cuanto difiere un segmento de una elipse.

<img src="https://github.com/furrutiav/bp-website/blob/master/bp_images/ex-elipticidad.png" width="250" />

#### Excentricidad
Se determina por `sqrt(1-L2/L1)`, donde L1 y L2 son los valores propios de la matriz de convarianza (del segmento).

La excentricidad mide como es de alargado un segmento.

<img src="https://github.com/furrutiav/bp-website/blob/master/bp_images/ex-excentricidad.png" width="250" />

#### Orientación
Se define por `Theta = 1/2 arctan(2 mu_11 / (mu_20 - mu_02)`

<img src="https://github.com/furrutiav/bp-website/blob/master/bp_images/ex-orientacion.png" width="250" />

#### Inclinación
Se define `I` como la razón entre los momentos `nu_20` y `nu_02`

Con alguno experimentos encontramos que este atributo permite cuantificar la inclinación (del segmento).

<img src="https://github.com/furrutiav/bp-website/blob/master/bp_images/ex-inclinacion.png" width="250" />

#### Centroide
Se define `(x, y)` por el centro en cada eje, donde `x = M_10/M_00` e `y = M_01/M_00`.

Este se interpreta como el centro de masa de la imagen.

<img src="https://github.com/furrutiav/bp-website/blob/master/bp_images/ex-centroide.png" width="250" />

#### Centralidad
Se caracteriza por los momentos `(nu_12, nu_21)`, donde el par indica la centralidad del segmento en cada eje.

<img src="https://github.com/furrutiav/bp-website/blob/master/bp_images/ex-centralidad.png" width="250" />

#### Asimetría
Se caracteriza por los momentos `(nu_30, nu_03)`, donde el par indica la asimetría del segmento en cada eje.

<img src="https://github.com/furrutiav/bp-website/blob/master/bp_images/ex-asimetria.png" width="250" />

#### Cantidad de puntos en la envoltura convexa
Se determinar por el cardinal del conjunto de puntos que definen la envoltura convexa del segmento.

<img src="https://github.com/furrutiav/bp-website/blob/master/bp_images/ex-cardinal-envoltura-convexa.png" width="250" />

#### Normalización de una primitiva
Para una primitiva `p`, se determina normalizando a `p` por la masa (`m`) del segmento.

Por ejemplo, para el perimetro del contorno normalizado.

<img src="https://github.com/furrutiav/bp-website/blob/master/bp_images/ex-perimetro-normalizado.png" width="250" />

### Conjunto de atributos
Con esto, el conjunto de atributos _A_ utilizado se define como sigue:
* `m`: Cantidad de puntos en la imagen.
* `m_C`: Cantidad de puntos en la envoltura convexa.
* `A_Gamma`: Area dentro del contorno.
* `hat-A_Gamma`
* `hat-A_C`
* `hat-P_Gamma`
* `hat-P_C`
* `rho_A`
* `rho_P`
* `x`
* `y`
* `\C_Gamma`
* `\C_C`
* `E`
* `I`
* `Theta`
* `e`
* `nu_12`
* `nu_21`
* `nu_30`
* `nu_03`
* `H_1`
* `H_2`
* `H_3`
* `H_4`

## BP Clase 1

Los problemas clase 1 traen una mayor dificultad, pues ya no se puede calcular las características como antes, dado que estas pueden no tener sentido. 

Sí es posible calcular un vector de características para cada segmento, pero no es directo como volver estas características de la celda. 

Más aún, no es claro que se puedan encontrar relaciones entre distintos segmentos. 

Dada estas dificultades, y como ya fue mencionado en la subseccion de tipos de BP, se definira una representacion que capture solo propidades relacionadas a la numerosidad.

En general, un problema basado en numerosidad cuenta la cantidad de figuras de un tipo versus las de otro que tiene una celda o que solo esta presente en un lado del BP. En otros casos, basta solo contar la cantidad de figuras que existen entre celdas de cada lado del BP.

Esto motiva resolver el problema de conteo de tipos de segmentos con la tecnica de clustering. En particular, como se trata de distinguir entre tipos (p.ej. cuadrados de circulos, y los ultimos de aquellos rellenos o no), se utiliza un clustering jerarquico aglomerativo (HC).

Para esto, cada segmento es aislado de su celda y se calcula su representación a través de atributos (como con los BP de clase 0), luego se generan `F` iteraciones de un clustering HC (ward) con todos los segmentos.

El vector de características de una celda estará dado por la cantidad de segmentos que la celda tenga en uno de los clusters (para cada uno de los `F` clusterings). Esto es, para una celda `E_k`:

`ell_nj(E_k) = |{s en E_k: s es del cluster j en la iteración n}|`

donde `s en E_k` denota que `s` es un segmento en la celda `E_k`. En particular, se define `ell_0(E_k) = |E_k|`.

Estas características deben ser escaladas para el clasificador, para lo cual se dividen en la cantidad de segmentos de la celda, es decir, de la forma

`hat-ell_nj = ell_nj / ell_0`

donde `hat-ell_nj(E_k)` se interpreta como la proporción de figuras de tipo `j` que tiene la celda `E_k` para una iteración `n` fija.

En nuestros experimentos verificamos la importancia de que `F` sea pequeño a modo de evitar overfit por tener demasiados atributos. Se usan `F=3` iteraciones, donde en cada una se agregan `2` clusters mas, i.e. en la iteración `n` hay `2n` clusters.

Por ultimo, para cada iteración, se define la siguiente característica

`max_n = max{hat-ell_nj : j en [2n]}`

donde `max_n(E_k)` se interpreta como la proporción mas grande de figuras que posee la celda `E_k` en la iteración `n`.

### Conjunto de caracteristicas

Con esto, el conjunto de características _L_ utilizado se define como sigue:
* `ell_0`: Cantidad de segmentos de la celda.
* `{hat-ell_nj}`: Proporción de figuras de tipo `j` que tiene la celda para una iteración `n`.
* `{max_n}`: Proporción mas grande de figuras que posee la celda en la iteración `n`

<img src="https://github.com/furrutiav/bp-website/blob/master/bp_images/dibujo-rep-1.png" alt="TODO: Poner esquema acá" width="500"/>

# Seleccion de atributos

La mayoría de los BP solamente se decidirán en base a un par de sus atributos, pero la representacion forma un vector de atributos grande para ser general, por lo cual cada BP tendrá una gran cantidad de atributos redundantes. Para evitar entrenar con estos, se debe aplicar un algoritmo de selección para cada problema individual.

Con esto, cada BP pasa por un algoritmo de selección de atributos, entre los que se prueba K-best (ANOVA F-value) y Lasso. Estos algoritmos buscan un subconjunto de atributos `A_0 subset A` (o `L_0 subset L`) relevantes para la clasificación.

Se observa que ambos métodos son sensibles a la magnitud de cada atributo, por lo que se realiza un escalamiento (robusto) de los datos.

# Esquema final
<img src="https://github.com/furrutiav/bp-website/blob/master/bp_images/dibujo-esquema.png" width="800" />