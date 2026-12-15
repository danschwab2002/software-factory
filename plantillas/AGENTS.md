# AGENTS.md

<!--
Va en la raíz de tu repositorio, con este nombre.
Capy lo lee al arrancar cada thread y el revisor automático lo usa como regla:
lo que escribas acá lo hace cumplir como si fuera un defecto del cambio.
Reemplazá todo lo que está entre <ANGULOS MAYUSCULAS>. Si una línea no cambia lo que
hace el agente, borrala: este archivo se paga en cada turno.
-->

<PROYECTO> es <UNA FRASE: QUÉ HACE Y PARA QUIÉN>. El código vive en <CARPETA O PAQUETE>.

## Comandos

- Instalar dependencias: `<COMANDO_DE_INSTALACION>`
- Verificar antes de abrir un PR: `<COMANDO_DE_VERIFICACION>`
- Probar sólo lo que tocaste: `<COMANDO_DE_TESTS_DEL_AREA>`

## Verificación

`<COMANDO_DE_VERIFICACION>` tiene que correr, como mínimo: instalación desde cero,
chequeo de tipos, pruebas automáticas, migraciones sobre una base vacía y build de
producción. Devuelve **error** si cualquiera de esos pasos falla, y deja un reporte con el
commit verificado, el resultado y el tiempo de cada paso.

Un comando que termina bien con un paso roto es peor que no tener comando: da confianza
falsa. Si algún paso se puede saltear, el comando lo dice en su salida.

Si no existe todavía, se arma una vez con el pedido de
`plantillas/pedido-verificacion.md`, y no se toca en cada cambio.

## Reglas

- **Nunca se trabaja en la rama principal.** Cada trabajo va en su rama y entra por un PR.
- **Un thread, un trabajo, un PR.** Si el pedido tiene dos cosas independientes, son dos
  PRs o dos pedidos.
- **Nada se construye sin brief.** El brief dice qué significa «terminado», cómo se prueba
  y qué queda afuera.
- **Antes de abrir un PR**: commit, y la verificación con `success` sobre ese commit
  exacto. El PR cita el commit y la ruta del reporte.
- **Antes de verificar**: la evidencia del «antes», capturada antes de tocar el código.
  Después de verificar: la del «después», sobre el mismo commit.
- **Ningún agente mergea.** El merge lo hace la persona o el Captain con su aprobación.
- Las pruebas usan **bases de datos descartables** y nombres que terminen en `_test`. La
  base de producción no se toca nunca desde un test.
- Nada de secretos, credenciales ni datos reales en el repositorio, en los tests, en los
  issues ni en los PRs. Se piden por variables de entorno.
- Nunca `git add -A`. Antes de commitear, `git status --short` y se agrega archivo por
  archivo: así no se cuela un archivo de prueba o un log.
- Un archivo en conflicto se resuelve **editando sólo el bloque en conflicto**. Reescribir
  el archivo entero para resolverlo es cómo se pierden cientos de líneas.
- Si tomás una decisión que estas reglas no cubren, anotala en `DECISIONS.md` con el por qué.

## Reviews

- El revisor tiene que marcar como bloqueante cualquier cambio que no traiga la evidencia
  que corresponde a lo que toca (ver `reglas/evidencia.md` en el drive).
- No marcar como defecto lo que este archivo permite explícitamente. <BORRÁ ESTA LÍNEA O
  PONÉ ACÁ LOS PATRONES QUE NO QUERÉS QUE SE MARQUEN>.
- <AGREGÁ ACÁ LAS CONVENCIONES QUE QUERÉS QUE SE HAGAN CUMPLIR COMO HALLAZGO: manejo de
  errores, acceso a datos, nombres, límites de tamaño de función.>
