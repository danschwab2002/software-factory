# Si no usás Capy

Capy ya resuelve tres cosas que en otras herramientas hay que declarar: **el aislamiento**
(cada trabajo en su propia copia del proyecto), **el reparto** (un thread por trabajo) y **la
revisión** (un agente que lee el cambio). Si trabajás en otra herramienta, esas tres pasan a
ser reglas escritas, y las reglas escritas se cumplen hasta donde el agente se acuerde.

Hay una diferencia concreta que conviene saber de entrada: en Capy, un trabajo en curso vive
en su propia máquina y en su propia rama, y la revisión llega sola en cada push. En las
herramientas de abajo, trabajar en dos cosas a la vez sobre la misma carpeta es exactamente
cómo se pisan los cambios: por eso la primera regla es siempre «una carpeta por trabajo».

## Lo que hay que declarar en todas

1. **Una carpeta por trabajo.** Nada de dos tareas en la misma carpeta, ni siquiera un
   arreglo de dos líneas.
2. **Una rama por trabajo, y nunca en `main`.** Si el agente no tiene la instrucción
   explícita, va a trabajar en la rama principal.
3. **Commit antes de verificar, y el SHA en el PR.** Sin eso, la verificación no está atada
   a nada.
4. **Evidencia antes y después**, con el formato de [reglas/evidencia.md](../reglas/evidencia.md).
5. **Ningún agente mergea.** El merge lo hace la persona.

## Claude Code

No trae aislamiento ni reparto: trabaja en la carpeta donde lo abrís. Usá `git worktree`
para que cada trabajo tenga su carpeta y su rama:

```bash
git worktree add ../mi-proyecto-cambio main
cd ../mi-proyecto-cambio
git switch -c fix/listas-doble-carga
```

Si la rama principal de tu proyecto se llama `master`, cambiá `main` por `master` en el
comando: `git worktree add` falla si la rama que nombrás no existe.

Y pegá esto en el `CLAUDE.md` del repositorio (o en `AGENTS.md`, que Claude Code también
lee si lo enlazás: `ln -s AGENTS.md CLAUDE.md`):

```markdown
# Cómo se trabaja acá

- Una carpeta por trabajo, creada con `git worktree add ../<proyecto>-<tema> main`.
- Una rama por trabajo. Nunca commits en `main`.
- Antes de abrir un PR: `npm run verify` y el commit verificado citado en la descripción.
- El PR incluye la evidencia del antes y del después. El antes se captura antes de tocar
  el código.
- No mergees. Dejá el PR listo y esperá la aprobación.
- Nunca `git add -A`: agregá archivo por archivo después de `git status --short`.
- Un conflicto se resuelve editando sólo el bloque en conflicto.
```

Lo que no tenés y conviene pedir explícitamente: una revisión por un agente distinto del
que escribió, que lea el diff completo y no un resumen.

## Codex

Codex lee `AGENTS.md` del repositorio, así que las reglas de
[plantillas/AGENTS.md](../plantillas/AGENTS.md) sirven tal cual: no hace falta un archivo
nuevo. Lo que hay que agregar es el aislamiento, porque si no trabaja sobre la carpeta
actual:

```markdown
## Aislamiento

- Antes de empezar: `git worktree add ../<proyecto>-<tema> main` y `git switch -c <tipo>/<tema>`.
- Si ya hay una carpeta de trabajo para este tema, usala. No abras una segunda.
- Al terminar, hacé commit y abrí un PR. No mergees.
```

## VS Code con Copilot

No tiene agentes en paralelo ni revisión propia. Las reglas van en
`.github/copilot-instructions.md`, que Copilot lee en todo el repositorio:

```markdown
- Un trabajo por rama y por ventana de trabajo. Nunca edites `main`.
- Antes de proponer un PR: correr `npm run verify` y pegar el resultado en la descripción.
- Toda propuesta de cambio incluye evidencia del antes y del después.
- No hagas merge ni push a `main`. Dejá el cambio listo para revisión.
```

## Cursor

Cursor lee `.cursor/rules/`. Un archivo con esta cabecera se aplica siempre:

```markdown
---
description: Cómo se trabaja en este repositorio
alwaysApply: true
---

- Una rama por trabajo, nunca `main`.
- Antes de terminar: `npm run verify`, y el resultado del commit va en el PR.
- Cada cambio trae evidencia del antes y del después.
- No mergees ni publiques: la persona decide.
```

## Lo que ninguna herramienta te da gratis

- **El reparto**: quién hace qué. Sin un Captain que reparta, el reparto es tu cabeza.
- **El tope de rondas**: sin una regla escrita, un agente puede dar vueltas veinte veces
  sobre el mismo error.
- **La evidencia del antes**: si nadie la pide antes de tocar el código, no se captura.
- **La decisión de publicar**: si el agente tiene permiso de mergear, el paso que te
  corresponde desaparece. Quitale el permiso o activá la protección de rama.
