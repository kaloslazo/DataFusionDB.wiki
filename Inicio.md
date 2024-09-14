## Objetivo del proyecto
Nuestro principal objetivo es diseñar e implementar un sistema de gestión de bases de datos que tenga la capacidad de almacenar y recuperar datos de manera **eficiente** utilizando técnicas avanzadas de organización de archivos como árboles AVL, Extensible Hashing, y una tercera técnica (cambiar cuando se defina). 

El sistema debe soportar la gestión de datos provenientes de al menos dos conjuntos de datos reales, comenzando con información sobre las canciones más escuchadas en Spotify durante el año 2024 y (cambiar cuando dataset se defina). Así mismo este sistrema debe de contar con una Graphical User Interface (GUI) amigable e intuitiva para el usuario, que reciba instrucciones de consulta SQL y transmita la acción a la estructura correspondiente, mínimamente necesitamos la inserción, eliminación y búsqueda de registros tanto por llave primaria como por rango.

## Resultado esperados
Nuestro equipo piensa que para considerar que nuestro sistema funciona correctamente, este debe de tener el siguiente comportamiento:

- **Gestión de datos optimizada:** gestión eficiente de datos, tiempos de acceso rápidos mediante la implementación de técnicas de organización como AVL, Extensible Hashing, y (cambiar cuando se defina).

- **Sistema con soporte de operaciones básicas:** El sistema debe ser capaz de manejar las operaciones de inserción, eliminación y búsqueda de registros tanto por llave primaria como por rango.

- **Estructura coherente de registros:** Se espera que los registros de datos sigan un formato optimizado, donde se eviten redundancias y se garantice la que cada registro pueda ser identificado sin repetidos por medio de una clave primaria adecuada, por ejemplo en el caso del dataset de spotify se debe utilizar el codigo ISRC.

- **Desempeño medible:** El proyecto incluirá un análisis del desempeño de las técnicas de organización de archivos implementadas, comparando su eficiencia en términos de tiempos de acceso y consumo de espacio. Para lograr esto se utilizarán distintos gráficos y métricas generadas por cada estructura.

- **Adaptación a dominios de datos:** El sistema debe ser flexible y aplicable a distintos datasets: música, finanzas, juegos, etc. Para esto sólo debe bastar cambiar el archivo a cargar y la estructura de registro, adaptándose a nuevos campos, modificando el tipo de datos a recibir.