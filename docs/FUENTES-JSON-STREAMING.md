# 📦 FUENTES JSON DE APPS DE STREAMING (para CloudStream)

Todas verificadas y descargadas el 14-dic-2026. Son los mismos datos que usan las apps
tipo "AngulismoTV" (canales + URLs de stream), listos para convertir en playlist.

## 1. Apps con JSON de canales/eventos

| App / Web | JSON | Canales | Guardado en Descargas |
|---|---|---|---|
| **AngulismoTV** (web Astro) | `raw.githubusercontent.com/tadeoallende/repos-web/…/datos.json` | 42 + agenda | `angulismotv-datos.json` |
| **AngulismoTV** (web Astro) | `…/repos-web/…/canales.json` | 121 | `angulismotv-canales.json` |
| **AngulismoTV** (app Android v2) | `…/repos-app/…/canales.json` | 166 | `angulismotv-canales-app.json` |
| **AngulismoTV** (app Android vieja) | `…/canales-app/…/canales.json` | 121 | `angulismotv-canales-app-v2.json` |
| **StreamXHD** ("Embed Live Sports") | `streamxhd.com/eventos.json` | agenda deportiva (fútbol/NBA/NFL) | `streamxhd-eventos.json` |
| **Elitegol TV** (familia WordPress) | `elitegol.quest/wp-content/uploads/futbol-agenda/agenda.json` | 25 eventos | `elitegol-agenda.json` |

## 2. Listas M3U públicas (compatibles con el plugin de listas)

| Lista | URL | Qué tiene |
|---|---|---|
| **Argentina (270 canales, hoy)** | `raw.githubusercontent.com/DarkCristian/IPTV-Argentina-MPV/main/argentina.m3u` | TyC Sports, TNT Sports Premium, ESPN 1-7 + Premium, Fox Sports, todos los abiertos |
| **Argentina (118 canales)** | `raw.githubusercontent.com/camammoli/iptv/master/canales.m3u` | TN en 4K, Crónica, TyC, DeporTV, Fox |
| **Mundial (iptv-org)** | `iptv-org.github.io/iptv/index.m3u` | 11.452 canales |
| **Solo Argentina (iptv-org)** | `iptv-org.github.io/iptv/countries/ar.m3u` | 224 canales |

## 3. Ya armado para usar

- **`TV-ARGENTINA-LPFPLAY.m3u`** — playlist final con 233 enlaces estables + 18 con token fresco
  (TyC Sports 1080p, TNT Sports Premium HD, ESPN 1-7 + Premium, Fox Sports 1/2/3/Premium,
  DSports, DSports 2, DSports Plus, Telefe, El Trece, América TV, TV Pública, Canal 26, A24, C5N…).
  Se carga con el plugin `M3UPlaylistPlayerProvider` de CloudStream.
- `REGENERAR-ENLACES-DEPORTES.py` — regenera los enlaces con token cuando caducan (~4 h).
- `LPF-PLAY-Y-TV-ARGENTINA.md` — el informe completo de LPF Play y TV argentina.

## 4. Notas honestas

1. De los JSON de las apps, **los que tienen URLs directas `.m3u8` son pocos**; la mayoría usa
   `live1.php?stream=canal` (hay que resolverlos en 2 pasos y el token dura ~4 h).
2. Los Xtream/IPs del JSON de AngulismoTV (`/play/a0xx/index.m3u8`) responden **403 o reset**
   desde IP no argentina — desde Argentina deberían andar, probalos.
3. No inventé datos: lo que está marcado como "verificado" se probó uno por uno hoy.