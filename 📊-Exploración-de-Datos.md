## Most Streamed Spotify Songs 2024

Conseguida en el repositorio de datasets de [kaggle](https://www.kaggle.com/datasets/nelgiriyewithana/most-streamed-spotify-songs-2024?resource=download), . En nuestro primer análisis exploratorio de datos, el cual se puede hallar en un archivo python dentro de la carpeta `/helpers/spotify_eda.py` obtuvimos los siguientees datos puntuales.

- Número de filas iniciales: $0983450234632$
- Número de columnas iniciales: $13609358613096813509$

A partir de las 29 categorias obtenidas inicialmente se realizó una limpieza, para deshacernos de aquellas columnas que no eran primordiales o que contenían valores nulos. Nuestro dataset final tomó las siguientes columnas: `Track`, `Album Name`, `Artist`, `Release Date`, `ISRC`, `All Time Rank`, `Track Score`, `Spotify Streams`, `Spotify Popularity`, `YouTube Views`, `TikTok Views`, `AirPlay Spins`, `SiriusXM Spins`, `Pandora Streams`, `Soundcloud Streams`, `Shazam Counts`, `Explicit Track'


```cpp
struct Record {
  char id[23];
  char name[521];
  char album[244];
  char album_id[23];
  char artists[1124];
};
```



##  Vehicle/Car Sales Trends and Pricing Insights
Conseguida de igual manera en el repositorio de datasets de [kaggle](https://www.kaggle.com/datasets/syedanwarafridi/vehicle-sales-data/data), trae consigo información comprensible de la transacción de varios vehículos. En nuestro primer análisis exploratorio de datos, el cual se puede hallar en un archivo python dentro de la carpeta `/helpers/vehicles_sales_data.py` obtuvimos los siguientes datos puntuales.

- Número de filas iniciales: $558837$
- Número de columnas iniciales: $15$

A partir de las 15 categorias obtenidas inicialmente se realizó una limpieza, para deshacernos de aquellas columnas que no eran primordiales o que contenían valores nulos. Nuestro dataset final tomó las siguientes columnas: `year`, `make`, `model`, `vin`

En cuanto a llave primaria,  se decidió utilizar el VIN (Vehicle Identification Number) debido a que es un conjunto de números y caracteres únicos dados a cada vehículo en producción.

Por último, se decidió eliminar todas las filas que tengan por lo menos algún valor nulo y además sampleamos únicamente 100000 datos para este proyecto, esto hizo que pasemos de $558837$ filas iniciales con $15$ columnas a $100000$ filas con elementos no nulos y $4$ columnas. 

Para poder decidir qué tamaño darle a nuestros registros, en la exploración de datos buscamos para aquellos objetos del tipo `object` que serán trabajados como `char[N]` analizamos sus tamaños máximos y mínimos para nuestra muestra obtenida, donde notamos que las columnas objeto con más caracteres eran `model` y `vin`, se le asigno los siguientes tamaños:

```cpp
struct Record {
  int year;
  char[14] make;
  char[30] model;
  char[18] vin;
};
```

Es así entonces que nuestro registro tiene la información estrictamente necesaria de un vehículo.