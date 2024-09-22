Para este proyecto se han utilizado 3 Estructuras de Datos en memoria secundaria diferentes:
- Sequential File
- AVL File
- Extendible Hashing

Esto se ha realizado para poder comparar la eficiencia de cada una de estas estructuras al indexar una base de datos.

## Sequential File

El Sequential File es...

## AVL File

El AVL File es la versión de memoria secundaria del AVL Tree.
Consiste en un árbol autobalanceado que se asegura de que la búsqueda siempre tenga complejidad logarítmica.
Sin embargo, se produce un costo adicional respecto a los inserts y deletes puesto que las rotaciones requieren más accesos a memoria secundaria.

*El AVL File requiere:*
- Un Header para almacenar el puntero al root y el front del Free List.
- Un puntero al hijo izquierdo y derecho en cada nodo.
- Un puntero usado para el Free List en cada nodo.

### Operaciones en AVL File

**Creación del Índice:** $O(nlogn)$

Para levantar el índice rápidamente, podemos aplicar la siguiente estrategia:

1. Leemos el csv y lo ordenamos en la memoria RAM.
2. Insertamos el registro que está en la mitad (que sería el candidato a root)
3. Partimos el array recursivamente en dos mitades y continuamos insertando **sin hacer balanceo**. De esta manera cada nodo estará cerca a su posición ideal.
4. Finalmente, iteramos postorder todo el árbol y llamamos `balance()` en cada nodo para asegurar la complejidad $O(logn)$ para la búsqueda.

**Búsqueda:** $O(logn)$

Para la búsqueda, simplemente descendemos recursivamente desde el root hasta llegar al elemento con la key deseada.
```c++
Record find(TK key, int node_pos) {
    if (node_pos == -1) return Record(); // retornar null
    Record node = readRecord(node_pos);

    if (key == node.key())
        return node;
    else if (key < node.key())
        return find(key, node.left);
    else
        return find(key, node.right);
}
```

La complejidad siempre será $O(logn)$ ya que está balanceado.


**Inserción:** $O(logn)$

1. Para la inserción se realiza la misma técnica de descenso recursivo que en la búsqueda.
2. Detenemos una vez que llegamos a un nodo vacío $(-1)$. Utilizamos un free list para reusar posiciones.
3. Después de haber realizado la inserción, llamamos a `balance()` en cada nodo al retornar en la recursión.

Si bien la complejidad para la inserción es $O(logn)$, debido a que `balance()` debe obtener la altura recursivamente, y posiblemente realizar múltiples rotaciones, la cantidad de accesos a memoria secundaria es bastante alto para la inserción.

**Eliminación:** $O(logn)$

1. Para la eliminación se realiza primero una búsqueda del nodo.
2. Una vez que se encuentra, se evalúa si tiene 0 o 1 hijo, o, 2 hijos.
- Si tiene 0 o 1 hijo, agregamos el nodo al freelist y enlazamos su padre con el posible hijo.
- Si tiene 2 hijos, tomamos el sucesor (mínimo del subarbol derecho), copiamos su valor en el nodo que queríamos borrar originalmente, y llamamos `remove()` sobre el sucesor (no puede tener 2 hijos).
3. Llamamos a `balance()` en cada nodo al retornar en la recursión.

Al igual que en la inserción, si bien la complejidad de la eliminación es $O(logn)$, debido a que `balance()` debe obtener la altura recursivamente, y posiblemente realizar múltiples rotaciones, la cantidad de accesos a memoria secundaria es bastante alto para la inserción.

## Extendible Hashing

El Extendible Hashing es...