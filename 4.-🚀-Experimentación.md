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
| Sequential File    | 973         | 100,000    |
| AVL File           | 6,128       | 1,668,080  |
| Extendible Hashing | 11,6744     | 1,613,563  |

=============================================

| Búsqueda           | Tiempo (ms) | N. Accesos |
|--------------------|-------------|------------|
| Sequential File    | 0.075       | 19         |
| AVL File           | 0.065       | 17         |
| Extendible Hashing | 0.043       | 2          |

=============================================

| Inserción          | Tiempo (ms) | N. Accesos |
|--------------------|-------------|------------|
| Sequential File    | 0.037       | 1          |
| AVL File           | 696         | 199,407    |
| Extendible Hashing | 0.091       | 3          |

=============================================

| Eliminación        | Tiempo (ms) | N. Accesos |
|--------------------|-------------|------------|
| Sequential File    | 0.071       | 1          |
| AVL File           | 704         | 199,422    |
| Extendible Hashing | 0.13        | 3          |

=============================================

## Gráficos

**![<graph>](https://i.imghippo.com/files/RBiRv1727420888.png)**