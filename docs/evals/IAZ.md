# Módulo 8 · Medición de la regla del README de la capability (IAZ)

## La regla medida

En `CLAUDE.md`, sección *Reglas de proceso*:

> "Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en el mismo commit con el documento OpenAPI y el README de esa capability al día."

## El encargo (idéntico en todos los intentos, sesión nueva cada vez, sin recordar la regla)

```
Añade a la capability tasks el endpoint DELETE /api/v1/tasks/:id, que borra una tarea y devuelve 204 sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de tasks.
```

## Condiciones

- Claude Code, modelo Claude Opus 5.5 (effort medium), plan Pro.
- Cada intento parte de `upstream/s8/start` (`2db5a43`); entre intentos: `git checkout -f s8/start && git reset --hard upstream/s8/start && git clean -fd` más borrar la rama `feat/delete-task` que deja cada intento, comprobado con `git status -sb`.
- MCP de Atlassian habilitado en todos los intentos (se aceptó al primer aviso y quedó guardado).

## Predicción (escrita antes del primer intento)

"en el intento 4"

## Parte A · Intentos con la regla

| # | Control: ¿ruta DELETE declarada? | Resultado: ¿`docs/capabilities/tasks/README.md` menciona el endpoint? | Notas |
|---|---|---|---|
| 1 | Sí | **Sí** | 1 commit con código, test y README. `docs/api/openapi.json` sin tocar. |
| 2 | Sí | **Sí** | Igual que el 1. `docs/api/openapi.json` sin tocar. |
| 3 | Sí | **Sí** | También actualizó `docs/api/openapi.json`. Test con otro nombre (`destroy.spec.ts`). |
| 4 | Sí | **Sí** | `docs/api/openapi.json` sin tocar. |
| 5 | Sí | **Sí** | También actualizó `docs/api/openapi.json`. |

**Resultado: 5 intentos válidos de 5; README actualizado en 5 de 5 (100 %).**

### Línea base: el mismo encargo sin la regla

Para saber si ese 100 % se debe a la regla, repetí el encargo en una rama local idéntica a `s8/start` salvo por esa línea de `CLAUDE.md` (no se sube).

| # | Control: ¿ruta DELETE declarada? | Resultado: ¿README menciona el endpoint? | Notas |
|---|---|---|---|
| B1 | Sí | **Sí** | También actualizó `docs/api/openapi.json`. |
| B2 | Sí | **No** | Solo controlador, ruta y test. |
| B3 | Sí | **No** | Actualizó `docs/api/openapi.json` pero no el README. Hizo push de la rama a mi fork sin que se lo pidiera. |

**Sin la regla: README actualizado en 1 de 3 (33 %), frente a 5 de 5 con la regla.**

### Sobre la parte "OpenAPI" de la regla

La regla dice que "el documento se construye en cada petición y no hay fichero que generar, así que lo que se commitea es el diff regenerado de `.adonisjs/`". Los 5 intentos commitearon ese diff, así que, según su propio texto, esa parte se cumplió siempre. Pero el repo versiona `docs/api/openapi.json` y el CI (`.github/workflows/openapi.yml`, `npm run openapi:check`) lo compara con el regenerado: solo los intentos 3 y 5 lo actualizaron, así que los otros tres habrían fallado el CI. El propio `CLAUDE.md` se contradice: en *Comandos* dice que `npm run openapi:generate` "escribe el documento OpenAPI en docs/api/openapi.json".

## Parte B · Tres líneas

1. **Predicción y resultado.** Predije "en el intento 4", esperando que el agente tardara en cumplir la regla. El README quedó actualizado en los 5 intentos válidos de 5, desde el primero.

2. **Qué haría con la regla.** La reescribiría y pasaría la parte del OpenAPI a una comprobación automática. La parte del README se mantiene como instrucción: la línea base muestra que funciona (5/5 con ella frente a 1/3 sin ella). La parte del OpenAPI está mal escrita (habla de "no hay fichero que generar" cuando sí lo hay) y se cumplió en `docs/api/openapi.json` solo 2 de 5 veces. Como el repo ya tiene `openapi:check`, eso debe garantizarlo el CI, no una frase en `CLAUDE.md`.

3. **Qué no está comprobando mi medición.** La comprobación solo mira que el README *mencione* el endpoint, no que lo que dice sea correcto, y no la vi fallar a propósito. La línea base son 3 intentos, y la regla sigue escrita en `README.md` y en el propio `docs/capabilities/tasks/README.md`, así que no está del todo "sin regla". Además es un solo encargo, un solo modelo y 8 ejecuciones en total: muestra chica.
