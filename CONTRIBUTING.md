# Cómo contribuir

Este archivo es el default de instrucciones de contribución para todos los repos de Disonancia. Se edita en https://github.com/theauraio/.github/

https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file

Esta guía describe cómo trabajamos: primero se lee y, si hace falta, se actualiza la documentación de producto; después se implementa código. Cada repo puede tener `AGENTS.md` o convenciones locales. Esas reglas complementan esta guía.

## Fuentes de verdad

- **Comportamiento del producto:** `product-docs/`. Ahí viven reglas, actores, flujos, estados, errores y alcance. Un módulo suele ser un archivo en `product-docs/modules/`. Algunos repos también usan una especificación funcional, flujos o tareas dentro de `product-docs/`. El índice, cuando existe, está en `product-docs/README.md`.
- **UI:** el prototipo aprobado del repo, más el design system local si existe (`DESIGN.md`, `DESIGN_SYSTEM.md` u otro archivo que el repo declare). El prototipo puede estar en la raíz o dentro de la app, y puede ser HTML estático o una app navegable. Nombres habituales: `design/prototype-v4/`, `prototype/`, `design-prototype/`, o una carpeta dentro de `project/`. Usá la que el repo indique.
- **Implementación local:** `AGENTS.md` del repo o de la carpeta que vas a tocar.

`product-docs` describe comportamiento. El prototipo describe cómo se ve y se recorre la pantalla. El prototipo no define reglas de negocio.

Si el código y `product-docs` se contradicen, manda `product-docs`. Se corrige el código. Si el comportamiento acordado cambió, primero se actualiza el módulo y después el código.

Cada regla de producto vive en un solo lugar. El resto de los documentos y el código enlazan el módulo.

## Leer product-docs antes de implementar

Este paso es obligatorio para cualquier cambio de comportamiento, datos, permisos, estados o UI de producto.

1. Abrí el índice de `product-docs/` (`README.md` o el equivalente del repo). Si no hay índice, empezá por `AGENTS.md` o por los documentos de `product-docs/` que describan el alcance del cambio.
2. Leé el módulo o los módulos que vas a tocar. Si el trabajo está partido en tareas dentro de `product-docs/`, leé también la tarea activa y la especificación que esa tarea cite.
3. Leé los documentos transversales que apliquen: visión general, modelo de datos, preguntas abiertas, orden de construcción, plan, tareas, integraciones u otros que el índice liste.
4. Si hay UI, abrí la pantalla correspondiente del prototipo aprobado y el design system local.
5. Si el repo tiene `AGENTS.md`, leelo antes de editar esa carpeta.

Si el repo marca decisiones abiertas como `PENDIENTE`, o guarda propuestas todavía no confirmadas, no las implementes. Esos puntos se resuelven en la documentación, con quien decide, y recién entonces pasan al módulo.

## Actualizar product-docs antes del código

Si el cambio altera reglas, alcance, estados, actores, errores o criterios de aceptación, actualizá la documentación **antes** de escribir código.

1. Actualizá el módulo afectado. Si el repo tiene plantilla (`product-docs/_templates/module.md` u otra que declare), usala.
2. Actualizá también el índice, `preguntas-abiertas.md`, `propuestas-sin-confirmar.md` u otro transversal si el cambio cierra una decisión, mueve alcance o agrega un módulo.
3. Enlazá el módulo. No copies la regla a otro archivo.
4. Recién entonces implementá, para que el código coincida con el documento actualizado.
5. El pull request incluye documentación y código juntos.

Un cambio de producto sin `product-docs` actualizados no está listo para review.

Lo hablado y no confirmado queda fuera del módulo, en el archivo de propuestas del repo si existe. Cuando se confirma, se mueve al módulo y se saca de ese archivo.

## Cuándo no hace falta tocar product-docs

No hace falta actualizar `product-docs` en refactors internos, typos de código, tooling, o bugs donde el código no cumple un comportamiento ya documentado.

Si el bug revela que el documento estaba mal o incompleto, se corrige el módulo.

Seguí leyendo el módulo relevante aunque el cambio no altere el documento: el código tiene que seguir coincidiendo con lo ya acordado.

## Prototipo

Los cambios de UI de producto se implementan contra el prototipo aprobado. Reutilizá layout, copy y flujo de esa referencia, y los componentes y tokens del design system local.

Si hace falta cambiar layout, copy o flujo, actualizá primero el prototipo o dejá constancia en el pull request de por qué el producto se aparta de esa referencia.

`product-docs` sigue sin describir UI.

## Flujo de Git

Los cambios entran por pull request. No se pushea directo a `main`.

1. Creá un issue cuando el problema, el alcance o el comportamiento esperado todavía no están claros. Usá las plantillas del repo. Un arreglo obvio, como un typo, puede ir directo a pull request si la descripción alcanza para entender el problema.
2. Creá una rama de trabajo a partir de la rama default.
3. Leé `product-docs` y el prototipo, actualizá la documentación si el producto cambia, e implementá en esa rama.
4. Abrí un pull request contra la rama default.
5. El pull request se mergea después de la aprobación de @lucaford o @gonizquierdo. Alcanza una aprobación de cualquiera de los dos. Si uno de ellos abre el pull request, aprueba el otro.

Las ramas de trabajo son de vida corta y se borran después del merge. El nombre puede seguir `usuario-tema`, `usuario/tema` o `usuario_tema`, en minúsculas.

Esta guía documenta la política. El bloqueo real del push a `main` depende de la protección de rama o del ruleset de la organización.

## Commits y pull requests

Los commits son concisos y describen el alcance del cambio. El mensaje completa la frase "Al aplicarse, este commit va a...".

Ejemplos:

- `Corregir la validación del login cuando el email está vacío`
- `Agregar reintentos en el cliente de la API`
- `Actualizar el módulo de socios con el alta por DNI`

El detalle de implementación y los issues cerrados van en el pull request. Si el commit es en coautoría, incluilo en el cuerpo del commit con el formato de GitHub y mencionalo también en el pull request.

El título del pull request resume lo implementado. La descripción dice:

- qué problema resuelve
- qué módulos de `product-docs` se leyeron o actualizaron
- qué prototipo se usó, si hay UI
- cómo se validó el cambio
- cualquier desvío de esta guía, si lo hubo

Si hay un issue, referencialo con la notación de GitHub, por ejemplo `fixes #XX`.

## Review

Quien revisa aprueba el pull request cuando el cambio es correcto y está listo para merge. En particular verifica que:

- el código coincida con `product-docs`
- si hay UI, coincida con el prototipo aprobado y el design system local
- si el repo marca `PENDIENTE` o propuestas sin confirmar, esos puntos no se hayan resuelto en código
- cuando cambió el producto, la documentación y el código viajen en el mismo pull request
- el cambio sea el mínimo que resuelve el problema
- las pruebas y la validación del repo se hayan corrido
- no quede código de depuración

El feedback que no bloquea el merge se puede dejar igual, separado de lo que sí hay que corregir.
