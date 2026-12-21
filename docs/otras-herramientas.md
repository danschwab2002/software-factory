# Si no usás Capy

Capy ya resuelve tres cosas que en otras herramientas hay que pedir o declarar: **el
aislamiento** (cada trabajo en su propia copia del proyecto), **el reparto** (un thread por
trabajo) y **la revisión** (un agente que lee el cambio). Las herramientas de abajo tienen,
cada una a su manera y cada vez más, pedazos de todo eso. Lo que ninguna te da armado es
**el flujo**: trabajo aislado, verificación atada al commit, revisión por otro, decisión de
la persona y vuelta atrás escrita.

Los links son los oficiales al 21/12/2026. Si alguno cambia, buscá el título en la doc de
cada herramienta.

## Lo que hay que declarar en todas

1. **Una carpeta por trabajo.** Nada de dos tareas en la misma carpeta, ni siquiera un
   arreglo de dos líneas.
2. **Una rama por trabajo, y nunca en `main`** (o `master`). Si el agente no tiene la
   instrucción explícita, va a trabajar en la rama principal.
3. **Commit antes de verificar, y el SHA en el PR.** Sin eso, la verificación no está atada
   a nada.
4. **Evidencia antes y después**, con el formato de [reglas/evidencia.md](../reglas/evidencia.md).
5. **Ningún agente mergea.** El merge lo hace la persona.

**El comando de la carpeta por trabajo**, igual en las cuatro:

```bash
git worktree add -b fix/listas-doble-carga ../mi-proyecto-cambio main
```

Va con `-b` a propósito: el worktree nace en una rama nueva y no toca la que está abierta
en la carpeta original. Sin `-b`, el mismo comando falla con «already checked out» cuando
`main` está abierta en tu carpeta de siempre, que es lo normal. Si tu rama principal se
llama `master`, cambiá el nombre al final: `git worktree add` falla si la rama que nombrás
no existe.

## Claude Code

**Qué trae hoy.** Aislamiento por worktree, con `claude --worktree <nombre>` (o `-w`): crea
el worktree bajo `.claude/worktrees/` en una rama `worktree-<nombre>` y arranca la sesión
ahí. También aísla subagentes en worktrees y documenta cómo pasar hallazgos entre sesiones
en paralelo. Fuente: [Run parallel sessions with
worktrees](https://code.claude.com/docs/en/worktrees).

**Qué no trae por defecto.** Que cada trabajo use un worktree: eso hay que pedirlo con el
flag o declararlo. La revisión existe, con el comando `/code-review`
([Commands](https://code.claude.com/docs/en/commands)), pero hay que pedirla: no corre sola
al terminar un trabajo. Tampoco trae la verificación atada al commit verificado.

**Qué declarar.** En el `CLAUDE.md` del repositorio (o en `AGENTS.md`, enlazado con
`ln -s AGENTS.md CLAUDE.md`):

```markdown
# Cómo se trabaja acá

- Una carpeta por trabajo: `claude --worktree <tema>`, o `git worktree add -b <tipo>/<tema> ../<proyecto>-<tema> main`.
- Una rama por trabajo. Nunca commits en la rama principal.
- Antes de abrir un PR: `npm run verify` y el resultado del commit pegado en la descripción.
- El PR incluye la evidencia del antes y del después. El antes se captura antes de tocar el código.
- No mergees. Dejá el PR listo y esperá la aprobación.
- Nunca `git add -A`: agregá archivo por archivo después de `git status --short`.
- Un conflicto se resuelve editando sólo el bloque en conflicto.
```

## Codex

**Qué trae hoy.** Lee `AGENTS.md` antes de trabajar, con una cadena de instrucciones: un
`AGENTS.md` global en tu carpeta de Codex y, desde la raíz del proyecto hacia abajo, un
archivo por carpeta, donde el más cercano gana. Fuente: [Custom instructions with
AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md).

También tiene worktrees propios en la app
([Worktrees](https://learn.chatgpt.com/docs/environments/git-worktrees)) y revisión de
cambios con `/review` ([Code review](https://learn.chatgpt.com/docs/code-review)).

**Qué no trae por defecto.** Que cada trabajo vaya en su worktree y que cada cambio pase
por la revisión: las dos cosas se eligen o se piden. Si trabajás en la terminal, el comando
de arriba separa dos trabajos en la misma máquina.

**Qué declarar.** Las reglas de [plantillas/AGENTS.md](../plantillas/AGENTS.md) sirven tal
cual, porque es el mismo archivo que ya lee. Lo que hay que agregar es el aislamiento:

```markdown
## Aislamiento

- Antes de empezar: `git worktree add -b <tipo>/<tema> ../<proyecto>-<tema> main`.
- Si ya hay una carpeta de trabajo para este tema, usala. No abras una segunda.
- Al terminar, hacé commit y abrí un PR. No mergees.
```

## VS Code con Copilot

**Qué trae hoy.** Sesiones de agente con worktree por tarea, para elegir si los cambios van
en la carpeta actual o en una copia aparte con su rama
([Work with agents in worktrees](https://code.visualstudio.com/docs/agents/run/worktrees));
revisión de los cambios del agente en diffs y en el «working set», con Keep o Undo
([Review and revert agent changes](https://code.visualstudio.com/docs/agents/run/review-code-edits));
y revisión de código con Copilot
([Using GitHub Copilot code review](https://code.visualstudio.com/docs/agents/guides/code-review-with-copilot)).

**Qué no trae por defecto.** Que el trabajo vaya en un worktree: es una opción por sesión,
no una regla. La revisión de Copilot sí lee las reglas del proyecto, incluido
`.github/copilot-instructions.md`
([About Copilot code review](https://docs.github.com/en/copilot/concepts/agents/code-review)),
pero sólo puede aplicar lo que dejaste escrito ahí.

**Qué declarar.** En `.github/copilot-instructions.md`, que Copilot lee en todo el
repositorio:

```markdown
- Un trabajo por rama y por worktree, no en la rama principal.
- Antes de proponer un PR: correr `npm run verify` y pegar el resultado en la descripción.
- Toda propuesta de cambio incluye evidencia del antes y del después.
- No hagas merge ni push a la principal. Dejá el cambio listo para revisión.
```

## Cursor

**Qué trae hoy.** Reglas de proyecto en `.cursor/rules/*.mdc`, con frontmatter para
aplicarlas siempre o por tipo de archivo ([Rules](https://cursor.com/docs/rules)), y
agentes en la nube que corren en entornos aislados, con el repositorio clonado e instalado
([Cloud Agents](https://cursor.com/docs/background-agent)).

**Qué no trae por defecto.** La verificación atada al commit y la decisión de la persona:
un agente en la nube puede trabajar en paralelo, no decidir qué se publica.

**Qué declarar.** Un archivo en `.cursor/rules/` con esta cabecera, que se aplica siempre:

```markdown
---
description: Cómo se trabaja en este repositorio
alwaysApply: true
---

- Una rama por trabajo, nunca la principal.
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
