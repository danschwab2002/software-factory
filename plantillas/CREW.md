# CREW.md

<!--
Va en el drive del Captain, con este nombre. Lo leen todos los threads del crew en cada
turno. Tiene que entrar en una pantalla: es lo que se cumple sin preguntar.
-->

## Base

- Leé el `AGENTS.md` del repositorio antes de tocar código. Si el tema ya está resuelto
  ahí o en `DECISIONS.md`, no lo reinventes.
- **Un thread, un trabajo, un PR.** Nunca en la rama principal.
- **Ningún agente mergea.** Deja el PR listo y reporta; el merge lo decide la persona.

## Evidencia y verificación

- **Evidencia del «antes» antes de tocar el código.** Después ya no se puede: el estado
  original desapareció.
- **Commit primero, verificación después**, y la verificación corre sobre ese commit
  exacto, en una copia limpia del repositorio, con bases descartables.
- La evidencia del «después» va sobre el mismo commit que se verifica.
- Un push nuevo invalida todo: verificación, evidencia y review se hacen de nuevo.
- Si no pudiste correr algo, decilo. Nunca des por buena una prueba que no corriste.

## Tope de rondas

- **Dos rondas de arreglos** (por verificaciones o por review). Si a la tercera no
  converge, frenás y traés a la persona con lo que probaste.
- Si un mismo error sobrevive a dos intentos de arreglo, no es un bug de sintaxis: es un
  malentendido. Volvé al brief.

## Código

- Nunca `git add -A`: `git status --short` y archivo por archivo.
- Un conflicto se resuelve editando el bloque en conflicto y conservando todo lo demás.
- Antes de pushear, revisá `git diff --numstat` y explicá cada borrado.
- Los comentarios que citan una decisión son contrato: no los deshagas sin entender qué
  protegían.
- Nada de datos reales ni secretos en el código, los tests, los issues ni los PRs.

## Entrega

- El reporte va en el drive, en `reports/<CODIGO DEL THREAD>.md`, con: resultado, PR,
  qué falta, costo y lección.
- Cada entrega dice tokens y costo del thread. Se leen, no se estiman.
- Las lecciones se escriben y **no** se convierten en regla: eso lo elige la persona.
