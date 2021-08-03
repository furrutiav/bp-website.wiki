Un problema de Bongard (BP) es uno de reconocimiento visual de patrones. Consiste en una imagen, que contiene dos conjuntos de 6 celdas, que llamaremos E_LEFT y E_RIGHT. 

La idea es encontrar en las celdas de E_LEFT el patrón que no se encuentra presente en las celdas de E_RIGHT. Estos patrones usualmente son propiedades geométricas de la figura en cada celda. A continuación algunos ejemplos (Crédito imágenes: [Índice de BP de Harry Foundalis](http://www.foundalis.com/res/bps/bpidx.htm))

>![BP002](http://www.foundalis.com/res/bps/bongard/p002.gif)
<details>
  <summary>Solución BP002</summary>
  
  >Figuras en la izquierda son grandes, a la derecha son pequeñas
  
</details>

>![BP003](http://www.foundalis.com/res/bps/bongard/p003.gif)

<details>
  <summary>Solución BP003</summary>
  
  >Solución: Figuras en la izquierda no están coloreadas, a la derecha sí
  
</details>


>![BP004](http://www.foundalis.com/res/bps/bongard/p004.gif)
<details>
  <summary>Solución BP003</summary>
  
  >Solución: Figuras en la izquierda son convexas, a la derecha son no
  
</details>

Más detalles sobre las reglas para que un problema califique como BP están disponibles [aquí.](http://www.foundalis.com/res/invalBP.html).

En el índice de Foundalis hay más de 394 problemas de dificultad creciente, con patrones difíciles de encontrar. En este repositorio se implementa nuestro modelo para la resolución automática de varios de estos problemas a través de técnicas de Machine Learning. 