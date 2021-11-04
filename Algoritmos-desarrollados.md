# Algoritmo Genético
## Población inicial
La población inicial se creaba a partir de 100 individuos con genoma aleatorios, y se accedían por medio del vector search space. 
![searchsppace](https://github.com/cuadriante/datosII_proyectoII_image_recovery/blob/master/Wiki/searchSpace.png)

**Figura 1.** Creación de la población inicial por medio del vector searchSpace. 

## Individuo 
Los individuos pueden crear un genoma aleatorio o vacío (el cual se crea y asigna al realizar crossover, mutación o inversión). Cuando se crea o realizan cambios en el genoma, se actualiza su fitness. 
![genome](https://github.com/cuadriante/datosII_proyectoII_image_recovery/blob/master/Wiki/genome.png)

**Figura 2.** Genoma inicial creado al inicializar un nuevo individuo. 
## Selección
El algoritmo de selección ordena los elementos a partir de su fitness, y elegía a los dos elementos con menor fitness para ser "padres" y producir "hijos". Los individuos no seleccionados son eliminados del searchSpace. 
![selection](https://github.com/cuadriante/datosII_proyectoII_image_recovery/blob/master/Wiki/selection.png) 

**Figura 3.** Proceso de selección ordena individuos según su fitness y elíge a los dos con el menor fitness, elimina a los demás. 
## Fitness
La función fitness funciona a partir de la comparación del genoma del individuo actual con un genoma "ideal". Cada divergencia del genoma del individuo actual con el ideal aumenta su fitness.
![fitness](https://github.com/cuadriante/datosII_proyectoII_image_recovery/blob/master/Wiki/fitness.png)

**Figura 4.** Obtención del fitness de cada individuo por medio de la comparación de su genoma con uno ideal. 
## Crossover
El algoritmo de crossover toma los dos individuos previamente seleccionados, y crea dos nuevos individuos a partir de ellos. Se inserta una fila de cada genoma padre a cada hijo, alternando los padres. 
![crossover](https://github.com/cuadriante/datosII_proyectoII_image_recovery/blob/master/Wiki/crossover.png)

**Figura 5.** Crossover realizado entre dos individuos padres, para la obtención de dos hijos, los cuales serán agregados al searshSpace. 
## Mutación
La mutación tiene una probabilidad de darse en los individuos del searchSpace. Esta, si está activa, busca cambiar pocos pixeles del genoma del individuo por pixeles de un color distinto, según los colores que se encuentren en la lista de colores de la imagen. 
![mutation](https://github.com/cuadriante/datosII_proyectoII_image_recovery/blob/master/Wiki/mutation.png)

**Figura 6.** Proceso de mutación, el cual altera algunos "genes" y los cambia por otros, si está activo. 
## Inversión
La inversión tiene una baja probabilidad de darse en los individuos del searchSpace. Esta, si está activa, cambia toda una fila de pixeles por unos de otro color, según los que se encuentren en la lista de colores de la imagen.
![inversion](https://github.com/cuadriante/datosII_proyectoII_image_recovery/blob/master/Wiki/inversion.png)

**Figura 7.** Proceso de inversión, el cual altera una fila del genoma de un individuo, si está activo. 
## Solución
La solución toma al individuo con mejor fitness después de que se han aplicado los demás procesos, y lo despliega en una nueva imagen. Además, aumenta las generaciones y crea el archivo XML del searchSpace final de cada generación. 
![solution](https://github.com/cuadriante/datosII_proyectoII_image_recovery/blob/master/Wiki/solution.png)

**Figura 8.** Proceso para el despliegue de la solución final de una generación en la imagen. 