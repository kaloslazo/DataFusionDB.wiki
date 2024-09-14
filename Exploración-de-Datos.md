## Most Streamed Spotify Songs 2024

Conseguida en el repositorio de datasets de [kaggle](https://www.kaggle.com/datasets/nelgiriyewithana/most-streamed-spotify-songs-2024?resource=download), trae consigo el listado de canciones más escuchadas en spotify durante el año 2024. En nuestro primer análisis exploratorio de datos, el cual se puede hallar en un archivo python dentro de la carpeta `/helpers/spotify_eda.py` obtuvimos los siguientees datos puntuales.

- Número de filas iniciales: $4600$
- Número de columnas iniciales: $29$

A partir de las 29 categorias obtenidas inicialmente se realizó una limpieza, para deshacernos de aquellas columnas que no eran primordiales o que contenían valores nulos. Nuestro dataset final tomó las siguientes columnas: `Track`, `Album Name`, `Artist`, `Release Date`, `ISRC`, `All Time Rank`, `Track Score`, `Spotify Streams`, `Spotify Popularity`, `YouTube Views`, `TikTok Views`, `AirPlay Spins`, `SiriusXM Spins`, `Pandora Streams`, `Soundcloud Streams`, `Shazam Counts`, `Explicit Track'

En cuanto a llave primaria, inicialmente se pensó en utilizar el nombre de una canción, pero esto es una idea totalmente errónea, dado que pueden existir canciones con nombres iguales, pertenecientes a distintos artistas. Es así que aprovechamos en utilizar el `ISRC` como llave primaria, el cual significa [International Standard Recording Code](http://isrc.ifpi.org/), un código único asociado a canciones, concepto que se encaja a una llave primaria PK. Nuestro registro tendrá la siguiente forma:

Por último, se decidió eliminar todas las filas que tengan por lo menos algún valor nulo, esto hizo que pasemos de $4600$ filas iniciales con $29$ a $661$ filas con elementos no nulos y $17$ columnas. Si bien la cantidad de datos disminuyó, aún se cuenta con más de $500$ registros.

Para poder decidir qué tamaño darle a nuestros registros, en la exploración de datos buscamos para aquellos objetos del tipo `object` que serán trabajados como `char[N]` analizamos sus tamaños máximos y mínimos para nuestra muestra obtenida, donde notamos que las columnas objeto con más carácteres eran `track`, `album_name` y `artist`, se le asigno los siguientes tamaños:

```cpp
struct Record {
  char track[100];
  char album_name[100];
  char artist[50];
  char release_date[10];
  char isrc[12];
  int all_time_rank;
  int track_score;
  int spotify_streams;
  int spotify_popularity;
  int youtube_views;
  int tiktok_views;
  int airplay_spins;
  int siriusmxm_spins;
  int pandora_streams;
  int soundcloud_streams;
  int shazam_counts;
  int explicit_tracks;
};
```

Es así entonces que nuestro registro tiene la información necesaria e incluso aquella extra que permita ver cómo suena una canción en un ranking general y por diferentes alcances como por vistas en redes sociales: TikTok, YouTube ó por plataformas de streaming como: Spotify ó Soundcloud.

## Explicar segundo dataset