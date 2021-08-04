Para "resolver" un BP, lo reformulamos como un problema de Machine Learning. Cada celda se considerará como un dato, etiquetados con el lado al cual corresponden. Con ello, se modela un BP como un problema de clasificación. Así, la regla de clasificación será precisamente la respuesta del BP. 

Existen dos problemas fundamentales que tuvimos que resolver:

* Tenemos solamente 12 datos en total. Esto es problemático para cualquier clasificador, pues cualquiera salvo los más simples tenderán a sobreajustar. Esto hace que un método de validación como hold-out sea desconfiable, por lo que hay que considerar otra forma.
* Hay que diseñar los atributos de una imagen de una forma utilizable para el clasificador, que permita una regla de decisión lo suficientemente simple. 

