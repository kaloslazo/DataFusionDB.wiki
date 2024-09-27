Para este proyecto se han utilizado 3 Estructuras de Datos en memoria secundaria diferentes:
- Sequential File
- AVL File
- Extendible Hashing

Esto se ha realizado para poder comparar la eficiencia de cada una de estas estructuras al indexar una base de datos.

## Sequential File

El **Sequential File** es una estructura de datos que organiza los registros en un archivo de manera secuencial. Los registros están almacenados en orden ascendente según una clave (key) determinada. Este archivo principal se complementa con un archivo auxiliar que se utiliza para insertar nuevos registros sin necesidad de reorganizar inmediatamente el archivo principal.

### Características:

- Los registros en el archivo principal están ordenados, lo que permite realizar búsquedas más eficientes, normalmente utilizando búsqueda binaria.
- Para evitar reescrituras costosas cada vez que se inserta un nuevo registro, se utiliza un archivo auxiliar no ordenado. Los nuevos registros se añaden a este archivo hasta que alcanza un límite definido, momento en el que se lleva a cabo una operación de **merge** para combinar los registros de ambos archivos, ordenarlos y actualizar el archivo principal.
- Esta estructura es eficiente para búsquedas y permite realizar inserciones de manera rápida en el archivo auxiliar, pero la operación de **merge** puede ser costosa si el archivo auxiliar se llena con frecuencia.

### Operaciones en Sequential File:

#### **Inserción:**

1. El registro se inserta en el archivo auxiliar si este no ha alcanzado su tamaño máximo.
2. Si el archivo auxiliar está lleno, se procede a la operación de **merge**, donde los registros del archivo principal y auxiliar se combinan y ordenan para crear un nuevo archivo principal.
   
   Complejidad: $O(1)$

#### **Búsqueda:**

1. La búsqueda en el archivo principal se realiza mediante búsqueda binaria, dado que los registros están ordenados. 
2. Si no se encuentra el registro en el archivo principal, se realiza una búsqueda lineal en el archivo auxiliar, ya que este no está ordenado.

   Complejidad: $O(log n)$ en el archivo principal y $O(m)$ en el archivo auxiliar, donde $n$ es el número de registros en el archivo principal y $m$ es el número de registros en el archivo auxiliar.

#### **Eliminación:**

1. Se busca el registro a eliminar tanto en el archivo principal como en el auxiliar.
2. Si se encuentra en el archivo auxiliar, se elimina directamente. Si está en el archivo principal, el archivo debe reescribirse sin el registro eliminado.
3. El archivo auxiliar se reconstruye después de una eliminación para mantener la consistencia.

   Complejidad: $O(n)$.

#### **Merge:**

El proceso de **merge** combina los registros del archivo principal y auxiliar, los ordena y luego los escribe nuevamente en el archivo principal. Es una operación costosa y su complejidad es $O(n \log n)$, debido a la necesidad de ordenar los registros.


## AVL File

El AVL File es la versión de memoria secundaria del AVL Tree.
Consiste en un árbol autobalanceado que se asegura de que la búsqueda siempre tenga complejidad logarítmica.
Sin embargo, se produce un costo adicional respecto a los inserts y deletes puesto que las rotaciones requieren más accesos a memoria secundaria.

Es una estructura ideal cuando se realizar múchas búsquedas y updates, pero es una mala elección si se realizan muchos inserts y deletes.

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

Esta estrategia nos permite armar el índice AVL rápidamente, ya que insertar manualmente cada nodo y balancear cada vez es demasiado lento en memoria secundaria.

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


**Inserción:** $O(n)$

1. Para la inserción se realiza la misma técnica de descenso recursivo que en la búsqueda.
2. Detenemos una vez que llegamos a un nodo vacío $(-1)$. Utilizamos un free list para reusar posiciones.
3. Después de haber realizado la inserción, llamamos a `balance()` en cada nodo al retornar en la recursión.

La complejidad de accesos a memoria secundaria es $O(n)$, debido a que `balance()` debe obtener la altura recursivamente, se termina llamando a la función `height()` en cada nodo cuando se balancea el nodo root.

**Eliminación:** $O(n)$

1. Para la eliminación se realiza primero una búsqueda del nodo.
2. Una vez que se encuentra, se evalúa si tiene 0 o 1 hijo, o, 2 hijos.
- Si tiene 0 o 1 hijo, agregamos el nodo al freelist y enlazamos su padre con el posible hijo.
- Si tiene 2 hijos, tomamos el sucesor (mínimo del subarbol derecho), copiamos su valor en el nodo que queríamos borrar originalmente, y llamamos `remove()` sobre el sucesor (no puede tener 2 hijos).
3. Llamamos a `balance()` en cada nodo al retornar en la recursión.

Al igual que en la inserción, la complejidad de accesos a memoria secundaria es $O(n)$, debido a que `balance()` debe obtener la altura recursivamente. Se termina llamando a la función `height()` en cada nodo cuando se balancea el nodo root.



## Extendible Hashing

Extendible Hashing es una estructura de datos dinámica que se utiliza para manejar las inserciones y búsquedas eficientes en una base de datos, especialmente cuando el tamaño del conjunto de datos puede cambiar con el tiempo. Esta técnica emplea un directorio de punteros a 'buckets' donde los datos están almacenados, la clave de su adaptabilidad es la capacidad de dividir los 'buckets' que se llenan, aumentando selectivamente la profundidad local de los 'buckets' afectados sin rehashing todos los datos.

**Inserción:** $$O(kv)$$

`k = bucket size`  
`v = number of overflow buckets`

- Obtener el hash de la clave para identificar el bucket adecuado.
- Si el bucket tiene espacio, insertar el dato.
- Si el bucket está lleno, realizar una división del bucket.
- Aumentar la profundidad local del bucket dividido.
- Reorganizar los datos de acuerdo con el nuevo valor hash.
- Si es necesario, ampliar el tamaño del directorio.

**Eliminación:** $$O(kv)$$

- Generar el hash de la clave para localizar el bucket.
- Eliminar el dato dentro del bucket.
- Si el bucket queda vacío, evaluar si puede fusionarse con un bucket vecino y reducir el tamaño del directorio si corresponde.

**Búsqueda:** $$O(kv)$$

- Calcular el hash de la clave.
- Usar el puntero del directorio para acceder al bucket correspondiente.
- Examinar el bucket para encontrar el dato buscado.