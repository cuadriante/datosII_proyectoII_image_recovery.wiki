# Vectores
Para el algoritmo genético y el análisis de datos, la mayoría de datos se manejaron por medio de vectores o matrices.  
## Search Space
Corresponde al conjunto de individuos de población de cada generación. Tiene el tamaño fijo de 100 individuos. Se crea de manera aleatoria para la generación inicial, y después de eso se utilizan padres e hijos de generaciones pasadas para mantener el tamaño de la población constante. 
![searshspace](https://github.com/cuadriante/datosII_proyectoII_image_recovery/blob/master/Wiki/searchSpace.png)

**Figura 1.** Método para la creación del search space inicial, el cual es un vector de individuos.
## Genoma
Corresponde al "material genético" de cada individuo, es decir, el índice de cada pixel que se está analizando en el rectangulo. Los índices se toman a partir de una lista de colores.
![genome2](https://github.com/cuadriante/datosII_proyectoII_image_recovery/blob/master/Wiki/genome2.png)

**Figura 2.** Método para la actualización del genoma de un individuo, al ser cambiado después de un crossover. 
## ColorList
Corresponde a un conjunto de ColorInfo, los cuales corresponden a objetos que representan un color, su normalización y otros valores necesarios. Se obtiene de los colores presentes en la imagen original. 