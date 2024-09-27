Tras haber realizado el proyecto, podemos llegar a las siguientes conclusiones:

1.- **El AVL File** una estructura de datos que no es complicad de implementar, y tiene como principal ventaja la búsqueda muy rápida con accesos logarítmicos. Sin embargo, su principal desventaja es la cantidad de accesos a memoria necesarios para revisar la altura y balancear.

Por este motivo consideramos que la versión implementada es ideal para aplicaciones donde se realizan muchas operaciones de `search` y `update`, y no se inserta o elimina con tanta frecuencia.

Una potencial estrategia que se consideró fue la idea de almacenar el valor de la altura en cada nodo. Esto haría que no se tenga que recorrer todo el árbol buscando desbalanceos. Sin embargo, esto añade una nueva serie de accesos ya que se debe actualizar todas las alturas cada vez que se inserta o se balancea un nodo. Una alternativa mejor es la de realizar el balanceo **tras cierto número de inserciones**. De esa manera no se necesita revisar todo el árbol tras cada inserción ($O(logn))$, y practicamente se garantiza que cuando sí se revise las alturas, se vaya a producir un balanceo (por lo que no será en vano la complejidad $O(n)$).

2.- 