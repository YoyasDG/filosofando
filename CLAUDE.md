# Filosofando: instrucciones para Claude

Este repo es el cuaderno filosófico de Joia (YoyasDG). Se publica con GitHub Pages en https://yoyasdg.github.io/filosofando/ usando Jekyll con layouts propios, basados en su diseño "Pensamientos". No usa ningún tema.

## Estructura

- `index.html`: índice con tarjetas, filtros por estado y buscador. Se genera solo a partir de `_posts/`.
- `_layouts/pensamiento.html`: la página de cada pensamiento. Arriba "A lo que llegué" (`conclusion` y `puntos`), en medio el resumen filosófico (el cuerpo del .md) y abajo el historial de chat (`mensajes`).
- `plantilla.md`: el formato exacto de una entrada. Cópialo.
- `assets/css/estilo.css`: los estilos. No los cambies sin que Joia lo pida.

## Cómo guardar un pensamiento

- Guarda solo cuando Joia lo pida ("guárdalo", "anótalo", "súbelo") o cuando acepte tu ofrecimiento de guardarlo.
- Crea el archivo `_posts/AAAA-MM-DD-slug.md`. El slug va en minúsculas, con guiones y sin acentos ni ñ.
- `numero` es el número más alto que ya exista en `_posts/` más 1. La entrada de prueba es la 0.
- `estado`: `concluido` si se llegó a una conclusión, `curso` si sigue abierto, `pausa` si Joia lo dejó para después.
- `mensajes`: la conversación completa, en orden y sin resumir. Los mensajes de Joia van tal cual los escribió, incluidas sus muletillas. Los tuyos también van completos. Cada `texto` va en bloque `|` para que los dos puntos y las comillas no rompan el YAML. Usa `hora` solo cuando pase un buen rato entre mensajes.
- `conclusion`, `puntos` y el resumen van en primera persona, con la voz de Joia. Las conclusiones son suyas: no les metas las tuyas. Lo tuyo va en el bloque "Notas de Claude", y solo si aporta algo.
- El resumen filosófico debe ser una síntesis, no un acta: tesis, objeciones, distinciones, textos bíblicos citados y cómo se movió la idea.
- Si el tema continúa un pensamiento anterior, enlázalo y retoma su número en el título o en el resumen.
- Si es la misma conversación y ya existe la entrada, actualízala en lugar de crear otra.
- Cuando exista el primer pensamiento real, borra `_posts/2026-12-12-entrada-de-prueba.md`.
- Haz un commit con un mensaje descriptivo, súbelo a `main` y comparte el enlace a la página. Si la publicación tarda, avisa que GitHub Pages tarda uno o dos minutos.
