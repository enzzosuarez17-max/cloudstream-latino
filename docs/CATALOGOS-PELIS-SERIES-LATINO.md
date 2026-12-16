# CATÁLOGOS DE PELÍCULAS Y SERIES EN ESPAÑOL LATINO (actualizado 16-dic-2026)

El repo privado `enzzosuarez17-max/cloudstream-latino` tiene las listas M3U y los catálogos JSON de películas y series (la TV quedó aparte en `extras-tv/`).

## 1. Panel Xtream "Stalker Latino"

| | |
|---|---|
| Servidor | `http://stalkertvlatinopanel.com:8080` |
| Línea | usuario `visual04` / contraseña `visual04` |
| **Películas** | **11.148** (11.070 del panel + 78 extra verificado) |
| **Series** | **2.840 series con 112.247 episodios** |
| **Canales en vivo** (aparte) | **1.137** |

Patrón de links verificados:
```
Película:  http://stalkertvlatinopanel.com:8080/movie/visual04/visual04/<stream_id>.<ext>
Episodio:  http://stalkertvlatinopanel.com:8080/series/visual04/visual04/<episode_id>.<ext>
En vivo:   http://stalkertvlatinopanel.com:8080/live/visual04/visual04/<stream_id>.m3u8
```

Archivos en el repo:
- `listas/PELIS-LATINO.m3u`: 11.148 películas con `tvg-logo` (portada): 11.070 del panel Stalker + 78 películas verificadas de PS3FLIX/archive.org (ver `catalogos/pelis-extra.json`).
- `listas/SERIES-LATINO.m3u`: 112.247 episodios de 2.840 series, con nombres completos y `tvg-logo` de la serie. Incluye **Casados con hijos (2005) (Argentina)** completa (212 episodios de Telefe, enlaces a archive.org 480p), agregada el 15-dic-2026 además de las versiones (1987) (EE.UU.) y (2004) (Colombia). Los Simpson quedaron con 502 episodios en 24 temporadas (T1–T7 y T22–T38): se quitaron las temporadas 8 a 21 por estar en 240–384p o ~300 kbps. Además incluye **Peaky Blinders (2013)** completa en español latino (36 episodios, 6 temporadas; enlaces MP4 a Dropbox, h264 verificado con ffprobe: T1 1280x692, T2 1280x692, T3 1280x692, T4 1280x688, T5 1280x720, T6 1920x960, con pista de audio en español). El 15-dic-2026 se sumaron 24 series verificadas del índice Matnos no duplicadas (566 episodios: Daria, El camino de la noche, Estación 11, Haunted, Landscapers, Lugares muertos, Narcos: Colombia, No grites, Tales of the Empire, Trailer Park Boys, Ciencia Traviesa, Cumbia Ninja, Dinosaurios, Física o Química, Jiban, La Casa de las Flores, El Rey de la colina, Robocop: Prime Directives, Rubí, Wayward Pines, Mujeres Asesinas, Black Sails, El Narrador de Cuentos y Okupas), con link vivo y audio en español verificado por muestra (ffprobe) o por ser producción/doblaje en español.
- `catalogos/stalker-latino.json`: películas, series con episodios y canales; cada película/serie incluye `poster` y `fondo` (backdrop de TMDB; si la fuente no tenía backdrop se usa el póster).

Audio verificado en muestra (ffprobe):
- `Cine Argentino – Linda (2024)`: audio `spa` + subtítulos spa.
- `Cine Español – La reina joven`: audio `spa`.
- Algunas "originales de plataforma" vienen en audio original con subtítulos en español; no todas están dobladas.

Calidad de video (muestra con ffprobe): los archivos son H.264 de 1280x720 o 1920x800~1080, con bitrates aproximados de 1 a 11 Mbps. El panel entrega un solo archivo por título (no hay variantes 480p/720p/1080p/4K por separado) y no se encontraron archivos 4K. La lista M3U no recodifica el video.

## 2. APIs de apps "estilo Sensa" (Zedflix / HogarTV)

| | |
|---|---|
| Zedflix | `https://zedflix.visualnetsimon.com/api` |
| HogarTV | `https://simon.tiendahogartv.com/api` |
| Login | Zedflix `{cedula:0951234567, pin:2468}` / HogarTV `{email, password}` |

Endpoints conocidos:
```
POST /api/auth/login                       -> token
GET  /api/movies?page=N                    -> catálogo (20 por página)
GET  /api/series?page=N                    -> catálogo de series
GET  /api/search?q=<texto>                 -> busca en pelis y series
GET  /api/movies/<id>/stream               -> link real (MP4 directo o HLS)
GET  /api/series/<id>/seasons              -> [1,2,3...]
GET  /api/series/<id>/seasons/<n>          -> episodios de esa temporada
GET  /api/series/<id>/seasons/<n>/episodes/<e>/stream -> link del episodio
```

Catálogos guardados:
- `catalogos/zedflix.json`: **9.884 películas (100% del catálogo, antes 6.032 de 13.714) + 2.745 series (completas)**, con `poster`, `fondo`, sinopsis, género, año y rating.
- `catalogos/hogartv.json`: 580 películas (de 11.537 en la API) + 2.721 series (completas), con `poster` y `fondo`. La cuenta de prueba caducó el 15-dic-2026, por eso quedó parcial; el catálogo completo está en Zedflix.
- Las películas de estos catálogos son parciales porque las APIs limitaron las descargas; el catálogo completo de películas está en `stalker-latino.json` y `PELIS-LATINO.m3u`.

### MP4 públicos sin cuenta
De esas APIs, una parte de las películas tiene un MP4 público y directo en `http://contenido.aulaclases.com/peliculas/...`. Están armadas como listas M3U con portada:
- `listas/MP4-PUBLICOS-ZEDFLIX.m3u`: 1.224 películas.
- `listas/MP4-PUBLICOS-HOGARTV.m3u`: 160 películas.

## 3. Cómo usarlo en CloudStream

1. Repositorio de plugins: `https://raw.githubusercontent.com/admknight/CloudstreamExtensions/master/repo.json`
2. Instalar **`[Tools] M3UPlaylistPlayerProvider`**.
3. En sus ajustes pegar los 4 enlaces privados con token de `C:\Users\Usuario\Downloads\ENLACES-PRIVADOS-CLOUDSTREAM.txt` (Pelis Latino, Series Latino, MP4 Zedflix y MP4 HogarTV).
4. **Add Playlist** en cada uno y al final **Save & Restart App**.
5. Si ya estaban cargadas, tocar **recargar proveedor** (flecha circular) o **Save & Restart App** para ver las portadas nuevas.

CloudStream no carga estos JSON como catálogo ni como repositorio: usa las listas M3U. Los JSON quedan como respaldo/consulta.

### Plugin propio `LatinoCatalog`
- `catalogos/plugin/LatinoCatalog.cs3`: plugin para CloudStream que muestra Series → Temporadas → Episodios con nombre, sinopsis, imagen y puntaje, y Películas con póster/fondo/sinopsis.
- `catalogos/plugin/series.json`, `peliculas.json` y `e/00.json`…`e/63.json`: catálogo compacto (50,9 MB) con 2.840 series / 112.247 episodios y 11.148 películas (110.246 episodios con sinopsis, 110.892 con imagen, 64.780 con puntaje).
- Instalación: copiar el `.cs3` a `/sdcard/Cloudstream3/plugins/` y reiniciar CloudStream; luego en los ajustes del plugin pegar el token de GitHub (se guarda solo en el dispositivo, SharedPreferences `LatinoCatalogPrefs`).

### Flujo TV (BlueStacks)
La app `com.android.mgandroid` de BlueStacks (Flujo TV) quedó **sin servidor**: su único backend (`adfereredadasww.ai`) no resuelve en DNS, así que no se puede sacar contenido de ahí. Lo mismo pasa con el dominio alternativo del APK. Se deja constancia para no reintentar sin motivo.

## 4. Notas honestas

1. Los links de pelis/series del panel son directos y estables (no caducan como los de TV).
2. La línea Xtream `visual04/visual04` es la que usa la app; si algún día se corta, Zedflix/HogarTV siguen disponibles con su login.
3. No se verificó el audio de las 11.070 películas una por una; se comprobó una muestra y las categorías de cine argentino/español.
4. `M3UPlaylistPlayerProvider` solo lee `tvg-logo`; no muestra un fondo separado. Los backdrops están en el campo `fondo` de los JSON.
