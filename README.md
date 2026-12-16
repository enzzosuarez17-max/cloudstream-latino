# cloudstream-latino (privado)

Listas **M3U** de **películas y series** en español latino para CloudStream, con portada en cada entrada, más catálogos JSON de respaldo con portada y fondo.

## Contenido principal (películas y series)

| Carpeta | Archivo | Contenido |
|---|---|---|
| `listas/` | `PELIS-LATINO.m3u` | 11.148 películas (11.070 en 59 categorías del panel Stalker Latino + 78 extra verificado de PS3FLIX/archive.org), todas con `tvg-logo` (portada) |
| `listas/` | `SERIES-LATINO.m3u` | 112.377 episodios de 2.840 series. nombres completos y **organizados por serie y temporada** (9.364 grupos). todos con `tvg-logo`. Incluye **Casados con hijos (2005) (Argentina)** completa (212 episodios: T1 137 + T2 75), las versiones **(1987) (EE.UU.)** y **(2004) (Colombia)** desambiguadas, y **Peaky Blinders (2013)** completa en español latino (36 episodios, 6 temporadas; h264 1280x692/720 a 1920x960, audio en español verificado). Además incluye 24 series verificadas del índice Matnos no duplicadas (566 episodios en español latino; p. ej. Daria, Narcos: Colombia, Física o Química, Ciencia Traviesa, Okupas y Mujeres Asesinas) y 11 series completas verificadas de PS3FLIX (381 episodios: How I Met Your Mother, El buen doctor, Andi Mack, Santa Clarita Diet, Oscuro deseo, Nicky Jam: El ganador, iCarly (2021), Locke & Key, Guau que amigo, What If...? y Hawkeye: Ojo de Halcón). Los Simpson quedaron solo con episodios de 480p o más (632 episodios en 30 temporadas; se quitaron las temporadas 8, 10, 15–19 y 21 por estar en 352–384p, y 2 capítulos de la T9) |
| `listas/` | `NETFLIX-LATINO.m3u` | **Netflix**: 882 películas + 618 series / 12.043 episodios, organizado por temporada, con portada |
| `listas/` | `NETFLIX-SERIES-LATINO.m3u` | **Netflix solo series**: 614 series / 12.043 episodios (sin películas), por temporada, con portada |
| `listas/` | `MP4-PUBLICOS-ZEDFLIX.m3u` | 1.224 películas MP4 directas (sin cuenta), todas con `tvg-logo` |
| `listas/` | `MP4-PUBLICOS-HOGARTV.m3u` | 160 películas MP4 directas (sin cuenta), todas con `tvg-logo` |
| `catalogos/` | `stalker-latino.json` | 11.148 pelis + 2.840 series + 1.137 canales, con `link`, `poster` y `fondo` |
| `catalogos/` | `zedflix.json` | 6.032 pelis + 3.055 series (catálogo API Zedflix) con `poster` y `fondo` |
| `catalogos/` | `hogartv.json` | 580 pelis + 2.721 series (catálogo API HogarTV) con `poster` y `fondo` |
| `catalogos/` | `fuentes.json` | Índice de las 7 fuentes |
| `docs/` | `INSTALACION-CLOUDSTREAM.txt` | Guía de instalación paso a paso (solo pelis y series) |
| `docs/` | `NETFLIX-LATINO.md` | Detalle de la lista de Netflix y su organización por temporada |
| `docs/` | `CATALOGOS-PELIS-SERIES-LATINO.md` | Detalle de fuentes y endpoints |
| `docs/` | `FUENTES-JSON-STREAMING.md` | Fuentes JSON y listas públicas |
| `docs/` | `REPOSITORIOS-PUBLICOS-NETFLIX.md` | Repos públicos opcionales para Netflix/OTT (AllForU, Cloudy-Latino) |
| `extras-tv/` | — | **TV aparte (opcional, no forma parte de las listas de pelis/series)**: `CANALES-LATINO.m3u`, `TV-ARGENTINA-LPFPLAY.m3u` y su doc |

## Cómo cargar las listas en CloudStream

Este repositorio es **privado**: GitHub devuelve 404 al pedir el archivo crudo sin autenticación.
El plugin `M3UPlaylistPlayerProvider` permite mandar headers personalizados con el formato:

```
URL|Header=Valor&Header2=Valor2
```

Entonces, en el campo **M3U8 URL** hay que pegar la URL del archivo seguida de
`|Authorization=Bearer <TU_TOKEN_DE_GITHUB>` (tu token fine-grained, guardado en tu PC).

1. Ajustes → Extensiones → Repositorios → agregar:
   `https://raw.githubusercontent.com/admknight/CloudstreamExtensions/master/repo.json`
2. Instalar el plugin **M3UPlaylistPlayerProvider**.
3. Abrir los ajustes del plugin.
4. Escribir el **Playlist Name** y pegar en **M3U8 URL** el enlace con tu token (ver `ENLACES-PRIVADOS-CLOUDSTREAM.txt`, que está en tu PC, no en este repo). Son 5 listas: Pelis Latino, Series Latino, Netflix Latino, MP4 Zedflix y MP4 HogarTV. Los enlaces de las 4 viejas no cambiaron.
5. Tocar **Add Playlist** y al final **Save & Restart App**.

Para ver las portadas nuevas con los mismos enlaces: en el inicio del proveedor tocá el botón de **recargar proveedor** (flecha circular) o hacé **Save & Restart App**. La lista de series actualizada pesa ~31 MB (antes ~21 MB) por las portadas; puede tardar unos segundos más la primera carga.

El plugin tarda unos segundos en cargar las listas grandes (series son ~111 mil episodios).

**Casados con hijos**: hay tres versiones y ahora están rotuladas. Buscá "**Casados con hijos (2005) (Argentina)**" para ver la de Telefe (Guillermo Francella, Florencia Peña; 212 episodios, enlaces a archive.org). Las otras son **(1987) (EE.UU.)** (Al Bundy) y **(2004) (Colombia)** (Caracol).

**Peaky Blinders (2013)**: completa en español latino (36 episodios, 6 temporadas, enlaces MP4 a Dropbox). Buscala adentro del proveedor Series Latino con la lupa; las temporadas 4 a 6 llevan el título del capítulo (ej.: "La horca", "Día negro").
Para buscar algo puntual usá la lupa dentro del proveedor (ej.: "Dahmer", "Persiguiendo a Michael").

No cargues las de `extras-tv/` si solo querés películas y series.

Para películas/series por API (sin M3U) se puede usar `BUSCADOR-PELIS.py` en tu PC.

## Portadas y fondos

- **Portadas (`tvg-logo`)**: las 5 listas M3U tienen portada en el 100% de sus entradas. En CloudStream se ven en las tarjetas y en la imagen destacada del inicio.
- **Fondos (`fondo`)**: todos los JSON de `catalogos/` traen `poster` y `fondo` (backdrop) para cada película y serie. Si la fuente no tenía backdrop, `fondo` usa el póster como respaldo para que ningún título quede sin imagen.
- **Límite del plugin**: `M3UPlaylistPlayerProvider` (v22) solo lee `tvg-logo` de un M3U; no lee un atributo de fondo aparte. Por eso en CloudStream se muestra la portada como imagen de la tarjeta y del inicio, pero no un fanart horizontal separado por título. Los fondos quedan guardados en los JSON para consulta o para un plugin propio que los use.

## Seguridad

- **No compartas** las URLs con `|Authorization=Bearer ...` ni capturas del campo M3U8 URL: incluyen tu token de GitHub.
- El token queda guardado en los ajustes de CloudStream (solo en tu dispositivo).
- Si cambias o revocás el token, los enlaces viejos dejan de funcionar; hay que regenerarlos.

## Notas honestas

- Las 5 listas M3U principales están completas dentro de lo que entregan las fuentes (no se cortaron títulos ni entradas).
- `NETFLIX-LATINO.m3u` junta **todo el contenido Netflix que existe en nuestras fuentes** (882 películas y 618 series con 12.043 episodios). **No es el 100% del catálogo mundial de Netflix**: Netflix no publica una lista abierta y mucho contenido está protegido por DRM; si hay un título que no aparece, no tenía link reproducible en nuestras fuentes.
- **Calidad de video**: cada película/episodio apunta al único archivo que entrega su fuente; el panel no ofrece variantes 480p/720p/1080p/4K por título ni una forma de pedir otra calidad. En una muestra con ffprobe los archivos vienen en 1280x720 o 1920x800~1080 (H.264, ~1 a 11 Mbps) y **no encontré archivos 4K** (salvo un título llamado "4K"). Una lista M3U no recodifica el video: CloudStream reproduce el archivo original en la calidad que tiene la fuente. No agregué entradas duplicadas falsas etiquetadas como 4K/720p/480p porque apuntarían al mismo archivo de siempre.
- Los catálogos JSON de Zedflix y HogarTV son **parciales** en películas (6.032 de 13.714 y 580 de 11.537) porque sus APIs limitaron las descargas; las series sí están completas. El catálogo completo de películas/series está en `stalker-latino.json` y en las listas M3U.
- En `stalker-latino.json`, 720 películas y 6 series no tenían `backdrop_path` en la fuente y usan su póster como `fondo`; en `zedflix.json`/`hogartv.json` pasa lo mismo con algunos pocos títulos sin `backdrop_url`.
- `extras-tv/` queda aparte como archivo opcional; no se usa para las listas de películas y series.
- CloudStream no lee JSON de catálogos directamente: usa las listas M3U de `listas/` con el plugin M3U.
