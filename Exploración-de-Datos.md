## 1. Motivación
Para desarrollar este proyecto se consideró dos diferentes tipos de base de datos, se procede a exponer brevemente cada una de ellas.
### 1.1 Most Streamed Spotify Songs 2024
Conseguida en el repositorio de datasets de [kaggle](https://www.kaggle.com/datasets/nelgiriyewithana/most-streamed-spotify-songs-2024?resource=download), trae consigo el listado de canciones más escuchadas en spotify durante el año 2024. En nuestro primer análisis exploratorio de datos, el cual se puede hallar en un archivo python dentro de la carpeta `/helpers/spotify_eda.py` obtuvimos los siguientees datos puntuales.

- Número de filas iniciales: $4600$
- Número de columnas iniciales: $29$

A partir de las 29 categorias obtenidas inicialmente se realizó una limpieza, para deshacernos de aquellas columnas que no eran primordiales o que contenían valores nulos. Nuestro dataset final tomó las siguientes columnas: `Track`, `Album Name`, `Artist`, `Release Date`, `ISRC`, `All Time Rank`, `Track Score`, `Spotify Streams`, `Spotify Popularity`, `YouTube Views`, `TikTok Views`, `AirPlay Spins`, `SiriusXM Spins`, `Pandora Streams`, `Soundcloud Streams`, `Shazam Counts`, `Explicit Track'

En cuanto a llave primaria, inicialmente se pensó en utilizar el nombre de una canción, pero esto es una idea totalmente errónea, dado que pueden existir canciones con nombres iguales, pertenecientes a distintos artistas. Es así que aprovechamos en utilizar el `ISRC` como llave primaria, el cual significa [International Standard Recording Code](http://isrc.ifpi.org/), un código único asociado a canciones, concepto que se encaja a una llave primaria PK. 

Por último, se decidió eliminar todas las filas que tengan por lo menos algún valor nulo, esto hizo que pasemos de $4600$ filas iniciales con $29$ a $661$ filas con elementos no nulos y $17$ columnas. Si bien la cantidad de datos perdidas es mucha igual contamos con más de $500$ registros para probar nuestras estructuras de datos. 

## 2. Análisis de datos

## 3. 