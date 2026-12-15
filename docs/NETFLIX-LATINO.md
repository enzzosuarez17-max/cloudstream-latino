# NETFLIX LATINO en CloudStream (15-dic-2026)

Lista privada: `listas/NETFLIX-LATINO.m3u`. Se carga igual que las otras con `M3UPlaylistPlayerProvider` pegando el enlace de `ENLACES-PRIVADOS-CLOUDSTREAM.txt` en el campo **M3U8 URL** (Playlist Name: `Netflix Latino`).

**Variante solo series:** `listas/NETFLIX-SERIES-LATINO.m3u` (Playlist Name: `Netflix Series`) trae lo mismo **sin las películas**: 614 series / 12.043 episodios, 1.112 grupos por temporada, 100% con portada. Si solo querés series, cargá esa.

##Qué incluye

| Bloque | Cantidad | Fuente |
|---|---:|---|
| Películas | **882** títulos únicos | Películas con categoría `ORIGINALES NETFLIX` del panel Stalker (762), más MP4 públicos de Zedflix/HogarTV (120) |
| Series | **614 series / 12.043 episodios** | Nombres `ORIGINALES NETFLIX` de Zedflix/HogarTV cruzados con los episodios del panel Stalker |
| Grupos por temporada | **1.112** | Un grupo `NETFLIX SERIES | <serie> | Txx` por temporada |

> Las películas y las series también están por separado: `NETFLIX-SERIES-LATINO.m3u` (solo series, 614 / 12.043 episodios).

Todas las entradas tienen `tvg-logo` (portada del título o de la serie). Los episodios se llaman `<Serie> - TxxExx` y están agrupados por temporada para que se vean ordenados en el proveedor.

## Cómo se arma

1. Se juntan las películas `ORIGINALES NETFLIX` de `PELIS-LATINO.m3u`, `MP4-PUBLICOS-ZEDFLIX.m3u` y `MP4-PUBLICOS-HOGARTV.m3u`, sin repetir títulos.
2. Se toman las series con categoría `ORIGINALES NETFLIX` de `zedflix.json` y `hogartv.json` (650 nombres únicos).
3. Se busca cada nombre entre las series del panel Stalker (2.829; agregados Casados con hijos (2005) (Argentina), Peaky Blinders (2013) y 24 series verificadas de Matnos). **618 tienen episodios con link directo**; 32 nombres quedaron afuera porque nuestras fuentes no tienen un episodio reproducible (no se inventaron links).
4. Se genera el M3U con `tvg-logo` y `group-title` por temporada.

Generador: `C:\Users\Usuario\AppData\Local\Temp\opencode\lpf\build_netflix_m3u.py`. El detalle de los 32 títulos sin link está en `C:\Users\Usuario\Downloads\netflix_series_match.json`.

## Honestidad sobre "TODO Netflix"

- Esto es **todo el contenido Netflix disponible en nuestras fuentes**, no el 100% del catálogo mundial de Netflix. Netflix no ofrece un listado abierto de sus títulos y gran parte del catálogo está protegido por DRM, así que no existe una M3U pública y estable con "todas" las películas y series de Netflix.
- Si querés ampliarlo, agregá el repo público de **AllForU → AllOtt** (ver `docs/REPOSITORIOS-PUBLICOS-NETFLIX.md`); ese plugin indexa Netflix/Disney+/Prime/Hotstar desde fuentes de terceros, pero tampoco garantiza el 100%.
- La calidad depende del archivo de cada fuente (principalmente 720p y 1080p). Esta M3U no transcodifica; no fuerces 4K si tu internet no da.
- `fondo`/backdrop no se puede mostrar con `M3UPlaylistPlayerProvider` v22 (solo lee `tvg-logo`); los fondos están en los JSON de `catalogos/`.