# Software Factory

Reglas y plantillas en Markdown para trabajar con Capy como una fábrica de software:
vos pedís algo, un agente lo planifica, otro lo construye aislado, una máquina lo
verifica, un revisor lo lee y vos decidís si sale.

No es una aplicación y no trae código de ningún proyecto: son archivos de texto que
copiás a tu proyecto y que los agentes leen. Sí necesita dos cosas que no se instalan
con estas reglas: **un repositorio en GitHub** con tu proyecto y **un proyecto en Capy**
que apunte a ese repositorio. Están en el paso 0.

## Para quién es

Para alguien que usa Capy o quiere probarlo, sepa programar o no. La regla de fondo es
**el agente escribe, vos decidís**.

Lo que se te pide no es técnica: escribir qué querés en tus palabras, mirar dos capturas
y decir si sale. Los comandos de terminal que aparecen en estas reglas los corre el
Captain o un thread; cuando algo necesita tu mano, el archivo lo dice con
«**lo hacés vos**».

## La idea en cinco líneas

1. Un pedido se convierte en un plan escrito.
2. El plan lo ejecuta un agente solo, en su propia copia del proyecto.
3. Antes de mostrarte nada, la máquina corre las pruebas sobre el commit exacto.
4. Un revisor que no escribió el cambio lo lee y marca lo que está mal.
5. Vos mirás el antes y el después, y decidís.

## El proceso en ocho pasos

```mermaid
flowchart TD
    A["1. Intención: pedís un cambio en tus palabras"] --> B["2. Plan: issue y brief"]
    B --> C["3. Construcción aislada: un thread, su máquina, su rama"]
    C --> D{"4a. Ejecutar: las pruebas corren sobre el commit"}
    D -- falla --> C
    D -- pasa --> E{"4b. Leer: un revisor lee el cambio"}
    E -- bloqueante --> C
    E -- sin bloqueantes --> F["4c. Mostrar: evidencia del antes y el después"]
    F --> G{"5. Decisión: mirás el antes y el después"}
    G -- no --> C
    G -- sí --> H["6. Entrega controlada: merge del commit verificado"]
    H --> I{"7. Observación: se comprueba que funcione"}
    I -- falla --> J["Volver a la versión anterior"]
    I -- ok --> K["8. Aprendizaje: la lección queda en el reporte"]
    J --> K
```

| # | Paso | Quién | Qué te toca a vos |
|---|---|---|---|
| 1 | Intención | Vos | Contar qué querés, en tus palabras. |
| 2 | Plan | El Captain | Nada. Leé el brief si querés saber qué significa «terminado». |
| 3 | Construcción aislada | Un thread del crew | Nada. El trabajo no toca la versión principal. |
| 4 | Verificación | La máquina, un revisor y el thread | Nada. Si algo falla, vuelve al paso 3. |
| 5 | Decisión | Vos | Mirar el antes y el después y decir que sí o que no. |
| 6 | Entrega | El Captain | Confirmar que se publica. |
| 7 | Observación | El Captain y vos | Probar que funciona en el uso real. |
| 8 | Aprendizaje | El thread y el Captain | Elegir qué lecciones se vuelven regla. |

Los términos técnicos que aparecen en esta página —commit, rama, merge, verificación y
los demás— están en el [glosario](#glosario), al final.

## Qué te toca hacer a vos

Son tres cosas, y las tres son de criterio, no de técnica:

1. **Escribir el pedido en tus palabras.** «Cuando toco dos veces el botón, el ítem
   aparece duplicado.» No hace falta nombre de archivo ni solución.
2. **Decidir mirando el antes y el después.** La evidencia es lo más importante del
   proceso. El antes se captura antes de tocar el código, porque después ya no existe.
3. **Elegir qué lecciones se vuelven regla.** Cada trabajo deja lecciones escritas en un
   reporte. Ninguna pasa a las reglas si vos no la elegís.

Todo lo demás —abrir el issue, escribir el brief, correr la verificación, mergear cuando
decís que sí— lo hacen el Captain y sus threads.

## Antes de empezar (paso 0)

Hacen falta dos cosas antes de copiar un solo archivo:

1. **Un repositorio en GitHub** con tu proyecto. Si todavía no lo tenés, crealo vacío y
   subí lo que tengas.
2. **Un proyecto en Capy** que apunte a ese repositorio. Ahí vive la configuración del
   entorno, y sus threads trabajan sobre una copia del repositorio
   ([Projects](https://docs.capy.ai/projects)).

Si algo de esto no sabés cómo hacerlo, pedíselo a un thread de Capy en palabras: «creá un
proyecto para este repositorio».

## Cómo empezar

El orden importa: el `AGENTS.md` del repositorio cita reglas que primero tienen que estar
en el drive del Captain.

1. **Creá el Captain** del proyecto: es el agente que planifica y reparte, y tiene su
   propio drive, una carpeta de archivos fuera de git. Pedíselo a Capy en una frase:
   «creá un Captain para este proyecto» ([Captains](https://docs.capy.ai/captains)).
2. **Copiá al drive del Captain**: [plantillas/CREW.md](plantillas/CREW.md) como
   `CREW.md`, [plantillas/NOTES.md](plantillas/NOTES.md) como `NOTES.md`, las tres
   [plantillas](plantillas/) del brief, el PR y el reporte en una carpeta `plantillas/`, y
   las tres reglas de [reglas/](reglas/) en una carpeta `reglas/`. Se suben desde la
   página Drive de Capy, o le pedís al Captain que los guarde; las carpetas se crean solas
   con la ruta.
3. **Copiá [plantillas/AGENTS.md](plantillas/AGENTS.md) a la raíz de tu repositorio** con
   el nombre `AGENTS.md` y reemplazá todo lo que está entre `<...>`.
4. **Pedile al Captain el comando de verificación**, en el chat, con el texto de
   [plantillas/pedido-verificacion.md](plantillas/pedido-verificacion.md). El Captain abre
   un thread que lo arma y te deja un PR. Sin ese comando no hay paso 4 del proceso: los
   PRs esperan a que exista, o se dicen como no verificados.
5. **Elegí el revisor**: usá la review de Capy si tu plan la tiene, o la automatización con
   [reglas/reviewer.md](reglas/reviewer.md) si no. Uno, no los dos
   ([Reviews](https://docs.capy.ai/review)).
6. **Hacé el primer pedido** en el chat: «arreglá esto que me pasa». El Captain abre el
   issue, escribe el brief y arranca el thread. El recorrido completo, con un ejemplo
   inventado, está en [docs/ejemplo.md](docs/ejemplo.md).

## Dónde va cada archivo en Capy

Son dos lugares distintos y conviene entender por qué. El **repositorio** es tu código y
su historia. El **drive del Captain** son los archivos del agente, fuera de git, que sus
threads leen.

| Archivo | Dónde vive | Quién lo lee |
|---|---|---|
| `AGENTS.md` | Raíz de tu repositorio, en git | Todos los threads, al arrancar. También el revisor. |
| `CREW.md` | Drive del Captain | Todos los threads del crew, en cada turno. |
| `NOTES.md` | Drive del Captain | El Captain; vos lo podés leer. |
| `plantillas/brief.md`, `plantillas/pull-request.md`, `plantillas/reporte.md` | Drive del Captain | El Captain y los threads. |
| `reglas/*.md` | Drive del Captain | El Captain y los threads del crew. La review de Capy **no** lee el drive: lee el `AGENTS.md` del repo. |
| Este README y `docs/` | Tu repositorio o donde descargues esto | Vos. |

Por qué así:

- Capy lee el `AGENTS.md` de la raíz del repositorio **al arrancar cada thread**, y las
  reglas que escribas ahí las hace cumplir el revisor como si fueran defectos. Por eso en
  el repo va sólo lo que todo trabajo necesita saber del proyecto
  ([Instructions](https://docs.capy.ai/instructions)).
- El drive del Captain guarda lo que no es código y tiene que sobrevivir a los threads:
  reglas del crew, plantillas, reportes. Su propio `AGENTS.md` no lo leen los threads del
  crew; el que sí leen todos es `CREW.md`
  ([Captains](https://docs.capy.ai/captains#captain-drive)).
- El drive no se carga entero en cada turno: un skill muestra su nombre y una línea de
  para qué sirve hasta que alguien lo abre. Las instrucciones del repositorio, en cambio,
  se cargan en todos los turnos, y por eso el `AGENTS.md` del repo tiene que ser corto
  ([Skills](https://docs.capy.ai/skills)).
- **El revisor no lee el drive.** La review de Capy lee los `AGENTS.md` del repositorio y
  aplica lo que dice ahí como hallazgo ([Reviews](https://docs.capy.ai/review)); el drive
  del Captain es de los threads del crew. Por eso la regla de evidencia está dos veces: la
  versión completa en `reglas/evidencia.md` y la mínima, escrita como bloqueante, en la
  plantilla de `AGENTS.md`.

Los códigos: el Captain abre un issue con tu pedido y tiene un código (por ejemplo
`PROY-12`); cada thread tiene el suyo (por ejemplo `PROY-14`). El brief se nombra con el
del issue y el reporte con el del thread.

## Qué hace Capy y qué ponés vos

Capy ya resuelve la parte mecánica:

- **Aislamiento**: cada thread trabaja en su propia máquina y su propia copia del
  proyecto, y sigue corriendo cuando cerrás la laptop
  ([Threads](https://docs.capy.ai/threads)).
- **Reparto**: un thread por trabajo, agrupados en un crew que el Captain dirige, con cada
  trabajo registrado como issue ([Captains](https://docs.capy.ai/captains)).
- **Revisión**: un agente revisor lee el cambio en una copia del repositorio en el commit
  exacto y deja cada hallazgo como un comentario en el PR, con severidad
  ([Reviews](https://docs.capy.ai/review)).
- **Automatizaciones**: prompts guardados que corren solos cuando se abre o se actualiza un
  PR ([Automations](https://docs.capy.ai/automations)).

Vos ponés lo que ninguna herramienta adivina:

- **El comando de verificación**: qué tiene que pasar para que un cambio esté bien.
- **El criterio de terminado**: qué significa que el pedido quedó hecho.
- **La evidencia**: el antes y el después que se puede mirar.
- **La decisión**: qué se publica.

## Qué es obligatorio y qué depende de que se cumpla

Esta sección es la más importante del repo, porque separa lo que falla solo de lo que
falla cuando alguien se olvida. En mi proyecto —el que uso a diario— son pocas las reglas
que algo impide, y el resto es disciplina.

**Obligatorio porque lo impide algo técnico:**

- La verificación da **falso** si falla un solo paso. No es un resumen de lo que pasó: es
  un resultado. Si tu comando de verificación termina bien con un paso roto, no sirve.
- El merge está **atado al commit verificado**: si alguien empujó algo después, GitHub
  rechaza el merge. Eso es `--match-head-commit` en `gh pr merge`: protege **sólo si el
  Captain usa ese comando**, porque GitHub no lo exige por sí solo. Lo corre el Captain.
- La **protección de rama**, si la activás, impide el push directo a la rama principal.
  Recomiendo activarla. En repositorios privados GitHub la cobra; en públicos es gratis.
  Mientras no esté activa, nada impide técnicamente un push directo a `main`.

**Depende de que se cumpla (disciplina del agente):**

- Que el Captain pida tu sí antes de mergear. En Capy no hay un interruptor que le quite
  al agente el permiso de mergear: lo que hay es esta regla, y del lado de GitHub la
  protección de rama con revisión obligatoria.
- Un thread por trabajo, una rama por trabajo, nunca trabajar en la rama principal.
- Que el autor de un PR no lo mergee con hallazgos abiertos. La review deja hallazgos;
  si no hay protección de rama, nadie impide mergear igual.
- Evidencia antes y después. El revisor la exige como bloqueante **si está escrita en el
  `AGENTS.md` del repositorio** (por eso la plantilla trae esa regla); sigue dependiendo de
  que el revisor corra.
- Un cambio por publicación, con un chequeo de salud después.
- Máximo dos rondas de arreglos antes de frenar y avisar. Una ronda es un push con su
  verificación y su review; la tercera vez que no converge, se frena.
- Que una lección se vuelva regla sólo si vos la elegís.

**Propuesta: todavía no funciona en mi proyecto.** Lo que sigue es lo que quiero que
pase, no lo que pasa hoy.

- Volver a verificar la rama principal después de una tanda de merges. Hoy cada PR se
  verifica contra la principal del momento, y nadie verifica la suma.
- Una prueba de humo después de publicar, además del chequeo de salud.
- Que el Captain abra él mismo el resultado de la verificación en vez de confiar en el
  resumen que le pasa el thread.
- La vuelta atrás escrita antes de publicar: es lo más nuevo de estas reglas y todavía no
tiene uso real. Está en [reglas/publicar.md](reglas/publicar.md) como checklist, y no tengo
un caso que la haya probado.

Nada de esto viene con números. No pongo porcentajes ni tiempos porque no tengo una
medición que los respalde.

## Cómo dejar tu opinión

Abrí un [issue](https://github.com/danschwab2002/software-factory/issues/new?template=opinion.md)
con la plantilla de opinión: qué probaste, qué funcionó y qué no. Me sirve sobre todo lo
que tuviste que adivinar, porque eso es exactamente lo que hay que corregir en estas
reglas.

## Si no usás Capy

Todo el aislamiento y el reparto que acá damos por hechos hay que declararlo en otras
herramientas. Las reglas listas para copiar están en
[docs/otras-herramientas.md](docs/otras-herramientas.md).

## Índice

| Archivo | Qué tiene |
|---|---|
| [plantillas/AGENTS.md](plantillas/AGENTS.md) | Reglas del proyecto. Va en la raíz de tu repositorio. |
| [plantillas/CREW.md](plantillas/CREW.md) | Reglas cortas que leen todos los threads. Va en el drive del Captain. |
| [plantillas/NOTES.md](plantillas/NOTES.md) | Dónde el Captain anota el plan y los aprendizajes, casi vacío. |
| [plantillas/brief.md](plantillas/brief.md) | Pedido, qué es «terminado», cómo se prueba, qué queda afuera. |
| [plantillas/pull-request.md](plantillas/pull-request.md) | Qué cambió, resultado de la verificación, evidencia, vuelta atrás. |
| [plantillas/reporte.md](plantillas/reporte.md) | Lo que entrega un thread al terminar, con lecciones. |
| [plantillas/pedido-verificacion.md](plantillas/pedido-verificacion.md) | El pedido listo para que el Captain arme el comando de verificación. |
| [reglas/evidencia.md](reglas/evidencia.md) | Qué evidencia corresponde a cada tipo de cambio. |
| [reglas/reviewer.md](reglas/reviewer.md) | El texto del revisor automático, listo para una automatización. |
| [reglas/publicar.md](reglas/publicar.md) | Lista para mergear, publicar, comprobar y volver atrás. |
| [docs/ejemplo.md](docs/ejemplo.md) | Un cambio chico e inventado, de punta a punta. |
| [docs/otras-herramientas.md](docs/otras-herramientas.md) | Qué declarar si no usás Capy. |

## Glosario

Cada término, en una línea.

- **Repositorio (repo)**: la carpeta del proyecto con todo su historial de cambios.
- **Rama (branch)**: una línea de trabajo paralela. La principal se llama `main` (en
  repos viejos, `master`); si tu rama principal es `master`, cambiá `main` en los
  comandos.
- **Commit**: una foto del código en un momento.
- **SHA**: la huella única de un commit. Si cambia una letra del código, cambia el SHA.
- **Push**: subir commits a GitHub.
- **Diff**: la lista de líneas que un cambio agrega, saca o modifica.
- **PR (pull request)**: el pedido de sumar una rama a la principal, con el cambio a la
  vista.
- **Merge**: aceptar ese pedido.
- **Fork**: una copia de un repositorio ajeno en tu cuenta.
- **Thread**: una conversación con un agente de Capy sobre un trabajo, con su máquina y su
  copia del proyecto.
- **Issue**: el registro de un trabajo pendiente, con un código.
- **Verificación**: el comando que corre las pruebas sobre un commit y dice si está bien.
- **Build de producción**: convertir el código en la versión que se publica. Si no compila,
  no hay publicación.
- **Lockfile**: el archivo que fija las versiones exactas de las dependencias.
- **Migraciones**: los cambios de forma de una base de datos, escritos como pasos
  repetibles.
- **Base descartable**: una base de datos vacía que se crea para correr las pruebas y se
  borra al terminar.
- **Variable de entorno**: un dato de configuración que vive fuera del código (una clave,
  una dirección), para no guardarla en el repositorio.
- **Chequeo de salud**: una dirección de la aplicación que responde «estoy vivo». Si no
  responde, se vuelve a la versión anterior.
- **Protección de rama**: una regla de GitHub que impide escribir en la principal sin pasar
  por un PR. En repos privados la cobra; en públicos es gratis.
- **Automatización con disparador**: un prompt guardado que se ejecuta solo cuando pasa
  algo (por ejemplo, se abre un PR).
- **Worktree**: una segunda carpeta del mismo repositorio, con su propia rama, para
  trabajar en dos cosas a la vez sin pisarse.
- **`git revert`**: el comando que deshace un commit con otro commit.
- **Tokens y costo**: cuánto consumió un trabajo. Se leen del uso del thread en la API de
  Capy (campo `usage`), no se estiman.

## Licencia

MIT. Ver [LICENSE](LICENSE).
