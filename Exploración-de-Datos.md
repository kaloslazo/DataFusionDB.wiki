## 1. Motivación
Para desarrollar este proyecto se consideró dos diferentes tipos de base de datos, se procede a exponer brevemente cada una de ellas.
### 1.1 Most Streamed Spotify Songs 2024
Conseguida en el repositorio de datasets de [kaggle](https://www.kaggle.com/datasets/nelgiriyewithana/most-streamed-spotify-songs-2024?resource=download), trae consigo el listado de canciones más escuchadas en spotify durante el año 2024. En nuestro primer análisis exploratorio de datos, el cual se puede hallar en un archivo python dentro de la carpeta `/helpers/spotify_eda.py` obtuvimos los siguientees datos puntuales.

- Número de filas iniciales: $4600$
- Número de columnas iniciales: $29$

A partir de esto obtuvimos inicialmente las siguientes columnas con sus datos asociados

| #   | Column                      | Non-Null Count  | Dtype   |
| --- | --------------------------- | --------------- | ------- |
| 0   | Track                       | 4600 non-null   | object  |
| 1   | Album Name                  | 4600 non-null   | object  |
| 2   | Artist                      | 4595 non-null   | object  |
| 3   | Release Date                | 4600 non-null   | object  |
| 4   | ISRC                        | 4600 non-null   | object  |
| 5   | All Time Rank               | 4600 non-null   | object  |
| 6   | Track Score                 | 4600 non-null   | float64 |
| 7   | Spotify Streams             | 4487 non-null   | object  |
| 8   | Spotify Playlist Count      | 4530 non-null   | object  |
| 9   | Spotify Playlist Reach      | 4528 non-null   | object  |
| 10  | Spotify Popularity          | 3796 non-null   | float64 |
| 11  | YouTube Views               | 4292 non-null   | object  |
| 12  | YouTube Likes               | 4285 non-null   | object  |
| 13  | TikTok Posts                | 3427 non-null   | object  |
| 14  | TikTok Likes                | 3620 non-null   | object  |
| 15  | TikTok Views                | 3619 non-null   | object  |
| 16  | YouTube Playlist Reach      | 3591 non-null   | object  |
| 17  | Apple Music Playlist Count  | 4039 non-null   | float64 |
| 18  | AirPlay Spins               | 4102 non-null   | object  |
| 19  | SiriusXM Spins              | 2477 non-null   | object  |
| 20  | Deezer Playlist Count       | 3679 non-null   | float64 |
| 21  | Deezer Playlist Reach       | 3672 non-null   | object  |
| 22  | Amazon Playlist Count       | 3545 non-null   | float64 |
| 23  | Pandora Streams             | 3494 non-null   | object  |
| 24  | Pandora Track Stations      | 3332 non-null   | object  |
| 25  | Soundcloud Streams          | 1267 non-null   | object  |
| 26  | Shazam Counts               | 4023 non-null   | object  |
| 27  | TIDAL Popularity            | 0 non-null      | float64 |
| 28  | Explicit Track              | 4600 non-null   | int64   |


## 2. Análisis de datos

## 3. 