## Detalles de la Experimentación

Se tomaron métricas de tiempo y número de accesos a memoria secundaria respecto a:
- Creación del índice (a partir de un archivo csv)
- Búsqueda
- Inserción
- Eliminación

Todos estos resultados fueron tomados con un Dataset de 100,000 registros.

## Resultados

|                    | Tiempo (ms) | N. Accesos |
|--------------------|-------------|------------|
| Sequential File    |             |            |
| AVL File           | 6,541       | 1,668,080  |
| Extendible Hashing |             |            |