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
  <summary>Solución BP004</summary>
  
  >Figuras en la izquierda son convexas, a la derecha son no
  
</details>

En el índice de Foundalis hay más de 394 problemas de dificultad creciente, con patrones difíciles de encontrar. Para este trabajo, se pondra atencion en los primeros 100 de estos problemas; originalmente propuestos como test para algoritmos de reconocimiento de patrones complejos en imagenes (ver apendice 3, del libro "Reconocimiento de Patrones" de M. Bongard).

## Validez de un BP

No toda imagen de 12 celdas califica como un BP, existen ciertas reglas al respecto, las cuales resumo de las [sugerencias de Foundalis](http://www.foundalis.com/res/invalBP.html): 

* La regla no puede depender de una [Verdad vacua](https://es.wikipedia.org/wiki/Verdad_vacua) o de [Introducción de la disyunción](https://es.wikipedia.org/wiki/Introducci%C3%B3n_de_la_disyunci%C3%B3n). Esto es para evitar soluciones que puedan ser triviales
* La regla que describe las 6 celdas de un lado no puede utilizar la posición de las celdas, solamente en su contenido. En particular, cualquier reordenamiento de las celdas de un lado preserva la solución del BP. 
* Un BP se trata de propiedades geométricas y topológicas de los pixeles. En particular, una inteligencia que resuelva estos problemas no debe requerir conocimientos específicos de humanos, tales como culturales.

Más ejemplos de para esto están en la [Enciclopedia de BP](https://www.oebp.org/invalid.php)

Estas últimas dos consideraciones ayudan a plantear esto como un problema de Machine Learning, como se realizará en la sección de metodología, y cuyos algoritmos se implementan en este repositorio.