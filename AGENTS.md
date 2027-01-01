# Instrucciones para agentes

Este repositorio (`theauraio/.github`) guarda la guía de contribución y las plantillas default de Disonancia. La guía completa está en `CONTRIBUTING.md`. Leela antes de cambiar proceso, plantillas o este archivo.

Cursor, Claude, Codex y OpenCode cargan el `AGENTS.md` del clone. GitHub no copia este archivo a los demás repos de `theauraio`. Cada repo de producto necesita su propio `AGENTS.md`: este texto, más las convenciones locales de ese repo.

Si este archivo y `CONTRIBUTING.md` se contradicen, manda `CONTRIBUTING.md`. Las reglas locales de un repo complementan esta guía. Si el código y `product-docs` se contradicen, manda `product-docs`.

## Proceso de producto

Antes de implementar un cambio de comportamiento, datos, permisos, estados o UI:

1. Leé `product-docs/` del repo: el índice (`README.md` o el equivalente), los módulos tocados y los documentos transversales que apliquen. Si no hay índice, empezá por `AGENTS.md` o por los documentos de `product-docs/` que describan el alcance.
2. Si hay UI, leé la pantalla correspondiente del prototipo aprobado y el design system local (`DESIGN.md`, `DESIGN_SYSTEM.md` u otro que el repo declare).
3. Si la carpeta que vas a tocar tiene `AGENTS.md`, leelo antes de editarla.
4. Si el cambio altera reglas, alcance, estados, actores, errores o criterios de aceptación, actualizá `product-docs` **antes** de escribir código. El pull request incluye documentación y código juntos.
5. No implementes decisiones marcadas `PENDIENTE` ni propuestas todavía no confirmadas.
6. Aunque el cambio no altere el documento, el código tiene que seguir coincidiendo con lo ya acordado.

`product-docs` describe comportamiento. El prototipo describe cómo se ve y se recorre la pantalla. El prototipo no define reglas de negocio.

No hace falta actualizar `product-docs` en refactors internos, typos de código, tooling, o bugs donde el código no cumple un comportamiento ya documentado. Si el bug revela que el documento estaba mal o incompleto, se corrige el módulo.

## Git y pull requests

- Los cambios entran por pull request. No se pushea directo a `main`.
- Creá un issue cuando el problema, el alcance o el comportamiento esperado todavía no están claros. Usá las plantillas del repo. Un arreglo obvio puede ir directo a pull request si la descripción alcanza.
- Creá una rama de trabajo a partir de la rama default. El nombre puede seguir `usuario-tema`, `usuario/tema` o `usuario_tema`, en minúsculas.
- El título del pull request resume lo implementado. La descripción dice qué problema resuelve, qué módulos de `product-docs` se leyeron o actualizaron, qué prototipo se usó si hay UI, cómo se validó el cambio, y cualquier desvío de la guía.
- Si hay un issue, referencialo con la notación de GitHub, por ejemplo `fixes #XX`.
- El merge espera la aprobación de @lucaford o @gonizquierdo. Alcanza una aprobación de cualquiera de los dos. Si uno de ellos abre el pull request, aprueba el otro.

Los commits son concisos y describen el alcance del cambio. El mensaje completa la frase "Al aplicarse, este commit va a...".

## Este repositorio

- No hay `product-docs/` ni prototipo: este repo documenta el proceso de la organización.
- Cualquier cambio a `CONTRIBUTING.md`, `AGENTS.md`, plantillas o workflows se hace en una rama y entra por pull request.
- Si actualizás el proceso, mantené alineados `CONTRIBUTING.md` y este `AGENTS.md`.
- Guía canónica: https://github.com/theauraio/.github/blob/main/CONTRIBUTING.md
