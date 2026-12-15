# Repositorios públicos para Netflix / OTT (opcional)

Esto **no reemplaza** las 4 listas privadas de `listas/`. Es para sumar un proveedor público que indexa Netflix, Disney+, Prime Video y Hotstar.

## 1. Agregar el repositorio en CloudStream

Opción rápida (TV/control remoto friendly), en **Ajustes → Extensiones → Repositorios → +**:

```
all4u
```

URL manual:

```
https://raw.githubusercontent.com/RVRBEAST76/allforu-repo/builds/repo.json
```

Después entrá a **Extensiones / Plugins**, esperá que cargue la lista e instalá:

- **AllOtt** — descripción: `Netflix, Hotstar, Disney+ & Prime Video in ONE install (multi-audio playback)`.

Allí dentro aparecen las secciones de Netflix, Disney+, etc. Saber que en la primera carga puede pedir abrir una verificación/anuncio del proveedor (el plugin muestra un aviso de "complete the ad, then wait. Returning automatically"). Después recargá el proveedor.

## 2. Calidad

- La calidad depende del servidor que use el proveedor (no es nuestro panel ni nuestras M3U). En la selección de stream aparecen opciones; elegí **720p o 1080p** si querés ahorrar ancho de banda.
- **No fuerces 4K**: con AllOtt algunos títulos traen hasta 4K, pero con internet normal/teléfono conviene usar 720p/1080p para que no se corte.
- No se puede Ofrecer "todas las películas/series de Netflix" desde una fuente 100% confiable y legal: el catálogo de Netflix cambia y mucho es DRM. Este repo público es una alternativa, no un catálogo fijo ni garantizado.

## 3. Otra opción de repo público con metadatos por servicio

- Cloudy-Latino (español latino): `https://github.com/Menorah/Cloudy-Latino/releases/download/cloudstream/repo.json`
  Tiene `CloudyHub`, que arma canales por servicio (Netflix, Disney+, Max, etc.), pero suele requerir una API key de TMDB y proveedores individuales. Es más complejo; **AllOtt ya trae OTT junto**.

## 4. Nota honesta

- Estos repos/plugins son **públicos de terceros**: no tienen tu token ni están en tu repo privado. Si se cortan, se cambian de versión o piden otra verificación, no depende de `cloudstream-latino`.
- Nuestras listas privadas siguen siendo las que tienen todo completo con portadas: `PELIS-LATINO.m3u`, `SERIES-LATINO.m3u`, `MP4-PUBLICOS-ZEDFLIX.m3u` y `MP4-PUBLICOS-HOGARTV.m3u`.
- Para la app del TV (CloudStream en televisor) se usa el mismo repo público `all4u` o la URL manual; para tus listas privadas, los mismos 4 enlaces con `|Authorization=Bearer <token>` de `ENLACES-PRIVADOS-CLOUDSTREAM.txt`.