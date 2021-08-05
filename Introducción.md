# Problemas de Bongard

Un problema de Bongard (BP) es uno de reconocimiento visual de patrones. Consiste en una imagen, que contiene dos conjuntos de 6 celdas, que llamaremos E_LEFT y E_RIGHT. 

La idea es encontrar en las celdas de E_LEFT un patrón común que no cumpla ninguna de las celdas de E_RIGHT (o viceversa). Esto es más fácil de entender con un par de ejemplos: (Crédito imágenes: [Índice de BP de Harry Foundalis](http://www.foundalis.com/res/bps/bpidx.htm))

>![BP002](http://www.foundalis.com/res/bps/bongard/p002.gif)
<details>
  <summary>Solución BP002</summary>
  
  >Figuras en la izquierda son grandes, a la derecha son pequeñas
  
</details>

>![BP003](http://www.foundalis.com/res/bps/bongard/p003.gif)

<details>
  <summary>Solución BP003</summary>
  
  >Figuras en la izquierda no están coloreadas, a la derecha sí
  
</details>


>![BP004](http://www.foundalis.com/res/bps/bongard/p004.gif)
<details>
  <summary>Solución BP003</summary>
  
  >Figuras en la izquierda son convexas, a la derecha son no
  
</details>

Más detalles sobre las reglas para que un problema califique como BP están disponibles 

## Validez de un BP

No toda imagen de 12 celdas califica como un BP, existen ciertas reglas al respecto, las cuales resumo de las [sugerencias de Foundalis](http://www.foundalis.com/res/invalBP.html): 

* La regla que describe las 6 celdas de un lado no puede utilizar la posición de las celdas, solamente en su contenido. En particular, cualquier reordenamiento de las celdas de un lado preserva la solución del BP. 
* Un BP se trata de propiedades geométricas y topológicas de los pixeles. En particular, una inteligencia que resuelva estos problemas no debe requerir conocimientos específicos de humanos, tales como culturales.
* La regla no puede depender de una [Introducción de la disyunción](https://es.wikipedia.org/wiki/Verdad_vacua) o de [Verdad vacua](https://es.wikipedia.org/wiki/Introducci%C3%B3n_de_la_disyunci%C3%B3n)

En el índice de Foundalis hay más de 394 problemas de dificultad creciente, con patrones difíciles de encontrar. En este repositorio se implementa nuestro modelo para la resolución automática de varios de estos problemas a través de técnicas de Machine Learning. 