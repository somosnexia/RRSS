# RRSS
Nuestro editor de reels con claude

## Efectos de vídeo (`/effects`)

El repo incluye la skill de 45 efectos de vídeo de
[Vibha-Ramprakash/claude-video-effects](https://github.com/Vibha-Ramprakash/claude-video-effects)
(licencia MIT, commit `99c9a33`) en `.claude/skills/effects/`. Claude Code la carga
automáticamente al abrir este repo.

Uso: sube un vídeo vertical a la conversación y escribe, por ejemplo:

```
/effects orbit from 3 to 6 seconds
```

La primera vez Claude ejecuta `scripts/setup.sh`, que crea un entorno Python (`.venv`,
ignorado por git). Necesita `ffmpeg` y Python 3.10+. En Linux (sesiones en la nube)
también hace falta `libegl1` (`apt-get install -y libegl1`).

Para actualizar la skill, vuelve a copiar el repo original sobre `.claude/skills/effects/`.

## Skills de YouTube (`/yt-*`)

Las 11 skills de [Jakeschincariol/youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill)
(licencia MIT, commit `a2feb21`, licencia copiada en `.claude/skills/yt-script/LICENSE.youtube-agent`)
están en `.claude/skills/yt-*/`: `/yt-script`, `/yt-package`, `/yt-edit`, `/yt-comment`, `/yt-plan`,
`/yt-viral`, `/yt-retention`, `/yt-shorts`, `/yt-seo`, `/yt-chapters` y `/yt-audit`.

Sus herramientas en Python solo necesitan Python 3, sin dependencias. Ejemplo:

```bash
python3 .claude/skills/yt-script/hookscore.py --hook "tu gancho aquí"
```

El perfil de voz de Somos Nexia está en `.claude/youtube/voice.md` (versión provisional v0, hecha
a partir de los documentos de marca de Notion; las preguntas abiertas están al final del archivo).
Las skills lo leen de `~/.claude/youtube/voice.md` y, si no existe, de esta ruta del repo. La
plantilla original está en `.claude/youtube/voice.template.md`.

Ojo: la puntuación de ganchos (`hookscore.py`) y las fórmulas están pensadas para inglés. En español
puntúa por debajo de lo real, sobre todo en ADDRESS (no reconoce "tú", "tu" ni "tus").
