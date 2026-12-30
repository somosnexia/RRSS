# Reel: efectos con Claude en una frase

- **Fecha:** 2026-12-30
- **Formato:** reel vertical, ~66 s (164 palabras a 150 por minuto)
- **A cámara:** Laura y Pilar
- **Voz:** `.claude/youtube/voice.md` v1
- **Hecho con:** `/yt-script`
- **Estado:** borrador, sin grabar

## Ganchos

Puntuados con `hookscore.py` sobre su traducción al inglés, porque la herramienta solo entiende
inglés. Escala: por debajo de 55 débil, de 55 a 71 aceptable, desde 72 fuerte.

**A — 73, fuerte** (fórmula "The Warning")

> No tienes un problema de edición. Tienes un problema de sistema. Mira lo que pasa en el segundo 3
> antes de perder otra tarde.

| Aspecto | Puntos |
|---|---|
| Habla directamente al espectador | 100 |
| Lo que se juega el espectador | 88 |
| Concreción | 68 |
| Curiosidad | 58 ← lo más flojo |
| Brevedad | 100 |

**B — 70, aceptable**

> No necesitas aprender a editar. Necesitas una frase. Mira lo que hace en el segundo 3 antes de
> perder otra tarde con un reel.

**Por qué gana A:** nombra lo que le cuesta al espectador seguir igual (sus tardes), usa el patrón
"No es X. Es Y." de la marca y lleva un tema de edición al territorio de siempre: el sistema.

## Guion (gancho A)

```
[0:00] GANCHO · LAURA
"No tienes un problema de edición. Tienes un problema de sistema.
Mira lo que pasa en el segundo 3 antes de perder otra tarde."
[EN PANTALLA: Laura a cámara; en el segundo 3 empiezan a girar las tarjetas de orbit detrás de ella]

[0:07] EL GIRO · PILAR
"Este efecto no lo ha montado nadie. Lo he escrito yo, en una frase.
Te enseño cuál y dónde va."
[EN PANTALLA: Pilar entra en plano; rótulo "1 frase = 1 efecto"]

[0:13] 1 · PILAR
"Abro Claude Code y arrastro el vídeo al chat."
[EN PANTALLA: grabación de pantalla arrastrando el .mp4 a la conversación]

[0:17] 2 · PILAR
"Escribo: barra effects, orbit, del segundo tres al seis. Ya está."
[EN PANTALLA: se teclea "/effects orbit from 3 to 6 seconds", zoom al texto]

[0:22] 3 · LAURA
"Antes de renderizar, Claude saca un fotograma de prueba y comprueba
que ningún efecto nos tape la cara."
[EN PANTALLA: el fotograma de prueba, con un círculo en la cara despejada]

[0:29] 4 · LAURA
"El vídeo nuevo sale al lado del original, con el audio tal cual."
[EN PANTALLA: la carpeta con el original y el _effects.mp4 uno al lado del otro]

[0:34] 5 · PILAR
"Y hay cuarenta y cinco así. Un foco que apaga la sala. Una palabra
gigante detrás de ti. Una lista que se va tachando mientras hablas."
[EN PANTALLA: tres cortes rápidos: spotlight, backdrop-word y todo]

[0:45] 6 · LAURA
"Esto no va de saber editar. Va de que tu contenido no dependa de tus tardes."
[EN PANTALLA: las dos a cámara; rótulo "Tu contenido no debería depender de tus tardes"]

[0:51] RECOMPENSA · PILAR
"Esa es la frase: barra effects, el efecto y los segundos.
La tienes en el texto del reel."
[EN PANTALLA: la frase en grande, centrada]

[0:57] CIERRE · LAURA
"Comenta EFECTOS y te mandamos los cuarenta y cinco."
[EN PANTALLA: "Comenta EFECTOS" + firma "Marketing sin humo, ejecución sin rodeos."]
```

## Antes de grabar

- [ ] Poner la frase `/effects orbit from 3 to 6 seconds` en el texto del reel.
- [ ] Citar a @vibha.in.progress como autora de los efectos.
- [ ] Renderizar con `/effects` los cortes del paso 5: spotlight, backdrop-word y todo.
- [ ] Decidir el cierre: "Comenta EFECTOS" obliga a mandar la lista de los 45 por mensaje a quien
      comente. Alternativa: "Guarda este reel".
