# TV ARGENTINA + DEPORTES EN CLOUDSTREAM

## Archivo

`listas/TV-ARGENTINA-LPFPLAY.m3u` — **248 canales** en total:

| Grupo | Canales | Origen |
|---|---:|---|
| DEPORTES | 38 | 14 estables (DarkCristian) + 24 con token tvf90 (~4 h) |
| TV ARGENTINA ABIERTA | 64 | enlaces estables (DarkCristian) |
| CANALES INFANTILES/ENTRETENIMIENTO | 47 | enlaces estables (DarkCristian) |
| OTROS CANALES (LOCALES, REGIONALES E INTERNACIONALES) | 99 | enlaces estables (DarkCristian) |

Incluye TyC Sports, TNT Sports, ESPN 1-7 + Premium, Fox Sports, DSports, Telefe,
El Trece, América TV, TV Pública, Canal 26, A24, C5N, TN, canales infantiles,
señales locales/regionales y canales internacionales en español.

**No incluye LPF Play**: su señal usa DRM FairPlay y no es reproducible en CloudStream.
Los partidos de Primera se ven por TyC Sports y TNT Sports Premium, que sí están en la lista.

## Cómo usarla

1. Tener instalado el plugin `M3UPlaylistPlayerProvider`.
2. En sus ajustes, pegar el enlace privado de `TV-ARGENTINA-LPFPLAY.m3u`
   (con `|Authorization=Bearer <token>`, ver `ENLACES-PRIVADOS-CLOUDSTREAM.txt` en tu PC).
3. Playlist Name: `TV Argentina` → **Add Playlist** → **Save & Restart App**.

## Importante sobre los tokens tvf90

Los 24 canales del grupo "Deportes TVF90" usan enlaces `*.ftlly.com` con token que dura
aproximadamente 4 horas. Cuando caduquen, esos 24 canales pueden dejar de cargar;
los otros 224 canales estables siguen funcionando igual. Al 15-dic-2026 se generó y
verificó la lista completa.

## Otras listas públicas (opcionales)

- `https://raw.githubusercontent.com/DarkCristian/IPTV-Argentina-MPV/main/argentina.m3u` (270 entradas)
- `https://iptv-org.github.io/iptv/countries/ar.m3u` (Argentina, iptv-org)
- `https://iptv-org.github.io/iptv/index.m3u` (mundial, iptv-org)
