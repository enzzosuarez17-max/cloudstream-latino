# cloudstream-latino (privado)

Listas **M3U** y catálogos **JSON** en español latino para CloudStream (películas, series, canales en vivo y TV argentina).

## Contenido del repo

| Carpeta | Archivo | Contenido |
|---|---|---|
| `listas/` | `PELIS-LATINO.m3u` | 11.070 películas (59 categorías) del panel Stalker Latino |
| `listas/` | `SERIES-LATINO.m3u` | 111.363 episodios de 2.803 series |
| `listas/` | `CANALES-LATINO.m3u` | 1.137 canales en vivo |
| `listas/` | `MP4-PUBLICOS-ZEDFLIX.m3u` | 1.224 películas en MP4 directo (sin cuenta) |
| `listas/` | `MP4-PUBLICOS-HOGARTV.m3u` | 160 películas en MP4 directo (sin cuenta) |
| `listas/` | `TV-ARGENTINA-LPFPLAY.m3u` | TV argentina + deportes (enlaces tvf90 con token temporal) |
| `catalogos/` | `stalker-latino.json` | 11.070 pelis + 2.803 series + 1.137 canales, cada uno con su link |
| `catalogos/` | `zedflix.json` | 6.032 pelis + 3.055 series (catálogo API Zedflix) |
| `catalogos/` | `hogartv.json` | 580 pelis + 2.721 series (catálogo API HogarTV) |
| `catalogos/` | `fuentes.json` | Índice de las 7 fuentes |
| `docs/` | `INSTALACION-CLOUDSTREAM.txt` | Guía de instalación paso a paso |
| `docs/` | `CATALOGOS-PELIS-SERIES-LATINO.md` | Detalle de fuentes y endpoints |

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
4. Escribir el **Playlist Name** y pegar en **M3U8 URL** el enlace con tu token (ver `ENLACES-PRIVADOS-CLOUDSTREAM.txt`, que está en tu PC, no en este repo).
5. Tocar **Add Playlist** y al final **Save & Restart App**.

Para películas/series por API (sin M3U) se puede usar `BUSCADOR-PELIS.py` en tu PC.

## Seguridad

- **No compartas** las URLs con `|Authorization=Bearer ...` ni capturas del campo M3U8 URL: incluyen tu token de GitHub.
- El token queda guardado en los ajustes de CloudStream (solo en tu dispositivo).
- Si cambias o revocás el token, los enlaces viejos dejan de funcionar; hay que regenerarlos.

## Nota

Los catálogos JSON son la data completa de cada fuente (con links directos o IDs de API).
CloudStream no lee JSON de catálogos directamente: usa las listas M3U de `listas/` con el plugin M3U.
