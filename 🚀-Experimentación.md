## Detalles de la Experimentación

Se tomaron métricas de tiempo y número de accesos a memoria secundaria respecto a:
- Creación del índice (a partir de un archivo csv)
- Búsqueda
- Inserción
- Eliminación

Todos estos resultados fueron tomados con un Dataset de 100,000 registros.
Se realizaron múltiples ejecuciones para cada test y se tomaron los valores promedios.

## Resultados

| Creación           | Tiempo (ms) | N. Accesos |
|--------------------|-------------|------------|
| Sequential File    |             |            |
| AVL File           | 6,128       | 1,668,080  |
| Extendible Hashing |             |            |

=============================================

| Búsqueda           | Tiempo (ms) | N. Accesos |
|--------------------|-------------|------------|
| Sequential File    |             |            |
| AVL File           | 0.065       | 17         |
| Extendible Hashing |             |            |

=============================================

| Inserción          | Tiempo (ms) | N. Accesos |
|--------------------|-------------|------------|
| Sequential File    |             |            |
| AVL File           | 696         | 199,407    |
| Extendible Hashing |             |            |

=============================================

| Eliminación        | Tiempo (ms) | N. Accesos |
|--------------------|-------------|------------|
| Sequential File    |             |            |
| AVL File           | 704         | 199,422    |
| Extendible Hashing |             |            |

=============================================

## Gráficos

