# AGENTS.md

<!--
Va en la raíz de tu repositorio, con este nombre.
Capy lo lee al arrancar cada thread y el revisor automático lo usa como regla:
lo que escribas acá lo hace cumplir como si fuera un defecto del cambio.
Reemplazá todo lo que está entre <ANGULOS MAYUSCULAS>. Si una línea no cambia lo que
hace el agente, borrala: este archivo se paga en cada turno.
Los comandos de este archivo los corre un thread del proyecto; ninguno es para la persona.
-->

<PROYECTO> es <UNA FRASE: QUÉ HACE Y PARA QUIÉN>. El código vive en <CARPETA O PAQUETE>.

## Comandos

- Instalar dependencias: `<COMANDO_DE_INSTALACION>`
- Verificar antes de abrir un PR: `<COMANDO_DE_VERIFICACION>`
- Probar sólo lo que tocaste: `<COMANDO_DE_TESTS_DEL_AREA>`

Si `<COMANDO_DE_VERIFICACION>` todavía no existe, dejá el lugar marcado así: se arma una
vez con `plantillas/pedido-verificacion.md` del drive. Mientras no exista, ningún PR se
puede verificar y el PR lo dice con esas palabras: no se inventa un resultado.

## Verificación

`<COMANDO_DE_VERIFICACION>` tiene que correr, como mínimo: instalación desde cero,
chequeo de tipos, pruebas automáticas, migraciones sobre una base vacía y build de
producción. Devuelve **error** si cualquiera de esos pasos falla, y deja un reporte con el
commit verificado, el resultado y el tiempo de cada paso.

Un comando que termina bien con un paso roto es peor que no tener comando: da confianza
falsa. Si un paso no aplica al proyecto (no hay tipos, no hay base), el comando lo saltea
y lo dice en su salida; el PR repite qué se salteó y por qué.

Si no existe todavía, se arma una vez y no se toca en cada cambio.

**Excepción, el único PR que puede no tener resultado**: el que crea el comando de
verificación. Ese PR se verifica corriendo el comando nuevo sobre su propio commit y pega
el resultado. Si el comando todavía no puede correr completo, el PR lo dice y la persona
decide si entra así.

## Reglas

- **Nunca se trabaja en la rama principal** (`main`, o `master` si el proyecto la llama
  así). Cada trabajo va en su rama y entra por un PR.
- **Un thread, un trabajo, un PR.** Si el pedido tiene dos cosas independientes, son dos
  PRs o dos pedidos.
- **Nada se construye sin brief.** El brief dice qué significa «terminado», cómo se prueba
  y qué queda afuera.
- **Antes de abrir un PR**: commit, y la verificación con `success: true` sobre ese commit
  exacto. El PR pega el resumen: commit, resultado, pasos y pasos salteados.
- **Antes de verificar**: la evidencia del «antes», capturada antes de tocar el código.
  Después de verificar: la del «después», sobre el mismo commit.
- **Ningún agente mergea.** El merge lo hace el Captain cuando la persona dice que sí.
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

Quien revisa lee este archivo: la review de Capy lee los `AGENTS.md` del repositorio y no el
drive del Captain. Por eso lo que tiene que hacer cumplir está acá, y además completo en
`reglas/evidencia.md` del drive.

- **Evidencia, bloqueante.** Si el cambio se ve en una pantalla, o produce un texto, un
audio, un número o un dato, el PR trae el **antes y el después** del mismo escenario, sobre
el commit verificado. Falta uno de los dos: bloqueante. El antes se captura antes de tocar
el código. Si el cambio no admite evidencia, el PR lo dice en una frase y por qué.
- **Commit, bloqueante.** El PR pega el resumen de la verificación de ese commit: commit,
resultado, pasos y pasos salteados.
- **Vuelta atrás, bloqueante.** El PR dice cómo se deshace, con el comando y sus argumentos.
- <PARA HACER CUMPLIR UNA CONVENCIÓN TUYA, ESCRIBILA ACÁ COMO HALLAZGO: manejo de errores,
acceso a datos, nombres, tamaño de función. Para permitir algo, escribí que no se marque.
Si no querés agregar nada, borrá este bullet entero.>
- <AGREGÁ UNA LÍNEA POR CONVENCIÓN Y NADA MÁS: cada renglón de acá es un hallazgo más que
alguien tiene que contestar.>
