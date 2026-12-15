# FUENTES JSON Y LISTAS PÚBLICAS

## 1. Apps con JSON de canales/eventos (revisado 14-dic-2026)

| App / Web | JSON | Canales | Guardado en Descargas |
|---|---|---|---|
| AngulismoTV (web Astro) | `raw.githubusercontent.com/tadeoallende/repos-web/.../datos.json` | 42 + agenda | `angulismotv-datos.json` |
| AngulismoTV (web Astro) | `.../repos-web/.../canales.json` | 121 | `angulismotv-canales.json` |
| AngulismoTV (app Android v2) | `.../repos-app/.../canales.json` | 166 | `angulismotv-canales-app.json` |
| AngulismoTV (app Android vieja) | `.../canales-app/.../canales.json` | 121 | `angulismotv-canales-app-v2.json` |
| StreamXHD ("Embed Live Sports") | `streamxhd.com/eventos.json` | agenda deportiva | `streamxhd-eventos.json` |
| Elitegol TV | `elitegol.quest/wp-content/uploads/futbol-agenda/agenda.json` | 25 eventos | `elitegol-agenda.json` |

## 2. Listas M3U públicas

| Lista | URL | Qué tiene |
|---|---|---|
| Argentina (DarkCristian) | `https://raw.githubusercontent.com/DarkCristian/IPTV-Argentina-MPV/main/argentina.m3u` | 270 entradas; 224 enlaces estables verificados |
| Argentina (camammoli) | `https://raw.githubusercontent.com/camammoli/iptv/master/canales.m3u` | 118 canales |
| Mundial (iptv-org) | `https://iptv-org.github.io/iptv/index.m3u` | ~11.452 canales |
| Solo Argentina (iptv-org) | `https://iptv-org.github.io/iptv/countries/ar.m3u` | 224 canales |

## 3. Lista ya armada para CloudStream

- `extras-tv/TV-ARGENTINA-LPFPLAY.m3u` (aparte, opcional) — **248 canales**: 224 enlaces estables
  (deportes, TV abierta, infantiles/entretenimiento, locales/regionales/internacionales)
  + 24 enlaces tvf90 con token de ~4 h. Sin LPF Play (FairPlay DRM, no reproducible).
  Se carga con el plugin `M3UPlaylistPlayerProvider` usando el enlace privado con token.

## 4. Notas honestas

1. De los JSON de las apps, pocos tienen URLs directas `.m3u8`; la mayoría usa
   `live1.php?stream=canal`, que se resuelve en 2 pasos y el token dura ~4 h.
2. Algunos Xtream/IPs de AngulismoTV pueden dar 403 o reset fuera de Argentina.
3. Los 24 enlaces tvf90 de la lista de TV caducan aproximadamente a las 4 horas;
   los 224 restantes son estables.
