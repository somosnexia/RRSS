# RRSS · Somos Nexia

Nuestro editor de reels con Claude, más piezas de contenido para redes.

## Qué hay aquí

| Ruta | Qué es |
|---|---|
| `subtitular.py` | Subtitulador de reels: une los brutos, los pasa a vertical 1080x1920, sincroniza el guion con la voz y quema subtítulos con palabras resaltadas |
| `guiones/` | Guiones de texto para el subtitulador y guiones de reels (`.md`) |
| `fonts/` | Tipografía de los subtítulos (Montserrat ExtraBold) |
| `.claude/skills/effects/` | Skill `/effects`: 45 efectos de vídeo que siguen la cara |
| `.claude/skills/yt-*/` | 11 skills de YouTube (`/yt-script`, `/yt-package`…) |
| `.claude/youtube/voice.md` | Perfil de voz de Somos Nexia que leen las skills `/yt-*` |
| `reels_worker.py` | Motor del editor de reels del panel Nexia (lo ejecuta GitHub Actions desde `nexia-dashboard`) |
| `landing-guia-seo/` | Landing de la guía SEO (versión HTML y bloque para WordPress con formulario de Brevo) |

Los vídeos (`*.mp4`, `*.mov`) y la carpeta `exports/` no se versionan. Los brutos viven en Drive: `VIDEOS BRUTOS / 🤖 Cosas de IA`.

## Subtitulador

```
python3 subtitular.py --guion guiones/mi-guion.txt --out salida/reel.mp4 brutos/1.mp4 brutos/2.mp4
```

- Sincroniza con Whisper (faster-whisper) si está instalado; si no, reparte el texto entre los tramos hablados.
- Las palabras marcadas con `*asteriscos*` en el guion salen en amarillo.
- Deja el `.ass` al lado del vídeo por si hay que retocar tiempos a mano.

## Efectos de vídeo (`/effects`)

La skill de 45 efectos viene de
[Vibha-Ramprakash/claude-video-effects](https://github.com/Vibha-Ramprakash/claude-video-effects)
(licencia MIT, commit `99c9a33`). Claude Code la carga automáticamente al abrir este repo.

Uso: sube un vídeo vertical y escribe, por ejemplo:

```
/effects orbit from 3 to 6 seconds
```

La primera vez Claude ejecuta `scripts/setup.sh`, que crea un entorno Python (`.venv`, ignorado por git). Necesita `ffmpeg` y Python 3.10+. En Linux (sesiones en la nube) también hace falta `libegl1` (`apt-get install -y libegl1`).

Para que un efecto entre en una palabra concreta: `scripts/words.py <vídeo>` saca el segundo exacto de cada palabra.

Los efectos solo añaden imagen. Los subtítulos se ponen con `subtitular.py`.

## Editor de reels del panel (motor de render)

`reels_worker.py` es el motor del editor de reels de app.somosnexia.com (Contenido → Editor de reels). No se ejecuta a mano: lo lanza el workflow `reels.yml` del repo `nexia-dashboard`.

1. **Nueva** → descarga los brutos de Drive, los transcribe con Whisper y manda la transcripción al dashboard, que pide a Claude la propuesta de montaje, efectos y subtítulos.
2. **En cola** → monta los tramos elegidos, añade los efectos de `/effects`, quema los subtítulos (Montserrat, palabras clave en magenta) y sube el reel a Drive, a «🎬 Reels editados».

Solo habla con la API del dashboard (`/api/reels/worker`), que le da un token temporal de Drive. No imprime transcripciones ni tokens, porque los logs de Actions se pueden leer.

## Skills de YouTube (`/yt-*`)

Las 11 skills de [Jakeschincariol/youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill)
(licencia MIT, commit `a2feb21`, licencia copiada en `.claude/skills/yt-script/LICENSE.youtube-agent`)
están en `.claude/skills/yt-*/`: `/yt-script`, `/yt-package`, `/yt-edit`, `/yt-comment`, `/yt-plan`,
`/yt-viral`, `/yt-retention`, `/yt-shorts`, `/yt-seo`, `/yt-chapters` y `/yt-audit`.

Sus herramientas en Python solo necesitan Python 3, sin dependencias. Ejemplo:

```bash
python3 .claude/skills/yt-script/hookscore.py --hook "tu gancho aquí"
```

El perfil de voz de Somos Nexia está en `.claude/youtube/voice.md` (versión v1, hecha
a partir de los documentos de marca de Notion; las decisiones están al final del archivo).
Las skills lo leen de `~/.claude/youtube/voice.md` y, si no existe, de esta ruta del repo. La
plantilla original está en `.claude/youtube/voice.template.md`.

Ojo: la puntuación de ganchos (`hookscore.py`) y las fórmulas están pensadas para inglés. En español
puntúa por debajo de lo real, sobre todo en ADDRESS (no reconoce "tú", "tu" ni "tus").
