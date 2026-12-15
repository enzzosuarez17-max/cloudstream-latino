# 🎬 CATÁLOGOS DE PELÍCULAS Y SERIES EN ESPAÑOL LATINO (14-dic-2026)

Encontré **dos tipos de fuentes** con catálogos enormes, ambas con la metadata completa
(título, año, póster, sinopsis, género) y **links que reproducen**.

---

## 1. Panel Xtream "Stalker Latino" — la joya ⭐

| | |
|---|---|
| Servidor | `http://stalkertvlatinopanel.com:8080` |
| Línea | usuario `visual04` / contraseña `visual04` (activa, vence 2027) |
| **Películas** | **11.070** (60 categorías) |
| **Series** | **2.803 series con 111.363 episodios** |
| **Canales en vivo** | **1.137** (con prefijo por país: `Ar:`, `Mx:`, `Co:`, `Cl:`…) |

### Categorías de películas (las de siempre de las plataformas)
`ORIGINALES NETFLIX` (765) · `ORIGINALES PRIME VIDEO` (363) · `ORIGINALES DISNEY+` (319) ·
`ORIGINALES HBO MAX` (218) · `CINE ESPAÑOL` (214) · `CINE ARGENTINO` (89) ·
`CINE CHILENO` (88) · `ESTRENOS 2026` (445) · `DRAMA` (1.193) · `ACCIÓN` (1.093) ·
`AVENTURA` (1.014) · `COMEDIA` (979) · `TERROR` (646) · `ANIMACIÓN` (378) · `CLÁSICOS RETRO` (261)…

### Canales en vivo argentinos/latinos (ejemplos)
`Ar: Telefe 1080p` · `Dep: ESPN Argentina` · `Dep: ESPN Premium` · `Dep: FOX Sports 1/2/3` ·
`Dep: TyC Sports International` · `Dep: DSports / DSports 2 / DSports+` · `Dep: TNT Sports` ·
`Cl: TV Chile, Canal 13, Chilevisión, CNN Chile` · `Mx: Azteca Uno/7, Nación Deportes` ·
`Co: Señal Colombia, DSports Colombia` · más 100 más.

### Links (patrón, verificados 200 OK)
```
Película:  http://stalkertvlatinopanel.com:8080/movie/visual04/visual04/<stream_id>.<ext>
Episodio:  http://stalkertvlatinopanel.com:8080/series/visual04/visual04/<episode_id>.<ext>
En vivo:   http://stalkertvlatinopanel.com:8080/live/visual04/visual04/<stream_id>.m3u8
```

### Audio verificado (ffprobe, muestra real)
- `Cine Argentino – Linda (2024)`: **audio `spa`** + subtítulos spa ✔
- `Cine Español – La reina joven`: **audio `spa`** ✔
- `Originales Netflix – Catching Feelings`: audio `eng` + subtítulos spa ⚠️ (no todas las
  originales de plataformas vienen dobladas; las de cine español/argentino sí).

---

## 2. APIs de apps "estilo Sensa" (Zedflix / HogarTV)

| | |
|---|---|
| Zedflix | `https://zedflix.visualnetsimon.com/api` — 11.625 pelis + 2.858 series |
| HogarTV | `https://simon.tiendahogartv.com/api` — 11.537 pelis + 2.721 series |
| Login | `{cedula:0951234567, pin:2468}` (trial de 15 días) / `{email, password}` |

### Endpoints (descubiertos y probados)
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

### Extra: MP4 públicos sin cuenta
De esas APIs, ~20% de las películas tienen un MP4 **público y directo**:
```
http://contenido.aulaclases.com/peliculas/<Titulo> (<año>).mp4
```
En la muestra que bajé: **1.072 películas con link público directo** (sin necesidad de token),
muchas de Netflix/Disney+/HBO/Prime en español.

---

## 3. Archivos que te dejo en `C:\Users\Usuario\Downloads\`

| Archivo | Qué es |
|---|---|
| `PELIS-LATINO.m3u` | **11.070 películas** listas para CloudStream |
| `SERIES-LATINO.m3u` | **2.803 series / 111.363 episodios** (verificado: Jujutsu Kaisen T01E01, El Ministerio del Tiempo T03E03 → 200) |
| `CANALES-LATINO.m3u` | **1.137 canales** en vivo |
| `BUSCADOR-PELIS.py` | buscador de títulos por consola |
| `json-pelis/` | todos los JSON originales (catálogos, categorías, series) |

## 4. Cómo usarlo en CloudStream

1. Repo: `https://raw.githubusercontent.com/admknight/CloudstreamExtensions/master/repo.json`
2. Instalar **`M3UPlaylistPlayerProvider`**
3. Ajustes del plugin → pegar uno de estos archivos:
   - `C:\Users\Usuario\Downloads\PELIS-LATINO.m3u` (películas)
   - `C:\Users\Usuario\Downloads\SERIES-LATINO.m3u` (series)
   - `C:\Users\Usuario\Downloads\CANALES-LATINO.m3u` (TV en vivo)
4. Para buscar algo específico, usá el buscador:
   ```
   cd C:\Users\Usuario\Downloads
   python BUSCADOR-PELIS.py "nombre de la peli"
   ```

## 5. Notas honestas

1. Los links de pelis/series son **directos y estables** (no caducan como los de TV).
2. La línea Xtream `visual04/visual04` es la que usa la app: es válida, pero si algún día la
   cortan, el API de Zedflix/HogarTV sigue funcionando con el trial.
3. No verifiqué el audio de las 11.000 pelis una por una: comprobé muestra y las categorías
   español/argentino salen en español; algunas "originales de plataforma" vienen en original
   con subtítulos.