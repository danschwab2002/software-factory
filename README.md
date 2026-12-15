# Software Factory

Reglas y plantillas en Markdown para trabajar con Capy como una fábrica de software:
vos pedís algo, un agente lo planifica, otro lo construye aislado, una máquina lo
verifica, un revisor lo lee y vos decidís si sale.

No es una aplicación, no se instala y no tiene código. Son archivos de texto que copiás
a tu proyecto y que los agentes leen.

## Para quién es

Para alguien que usa Capy o quiere probarlo, sepa programar o no. Si nunca abriste un
repositorio, alcanza con entender la regla de fondo: **el agente escribe, vos decidís**.
No hace falta leer código; hace falta poder escribir en palabras qué querés y mirar dos
capturas de pantalla.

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

Dos palabras que vas a ver todo el tiempo:

- **Thread**: una conversación con un agente sobre un trabajo, con su propia máquina y su
  propia copia del proyecto.
- **PR (pull request)**: el pedido formal de sumar un cambio a la versión principal, con
  el cambio a la vista, la discusión y la revisión.

El resto de las palabras técnicas (commit, rama, merge, verificación) están explicadas en
[docs/ejemplo.md](docs/ejemplo.md), cada una la primera vez que aparece.

## Qué te toca hacer a vos

Son tres cosas, y las tres son de criterio, no de técnica:

1. **Escribir el pedido en tus palabras.** «Cuando toco dos veces el botón, el ítem
   aparece duplicado.» No hace falta nombre de archivo ni solución.
2. **Decidir mirando el antes y el después.** La evidencia es lo más importante del
   proceso. El antes se captura antes de tocar el código, porque después ya no existe.
3. **Elegir qué lecciones se vuelven regla.** Cada trabajo deja lecciones escritas en un
   reporte. Ninguna pasa a las reglas si vos no la elegís.

## Cómo empezar en media hora

1. Creá un Captain en Capy si no tenés uno: es el agente que planifica y reparte. Va en
   un proyecto tuyo y tiene su propio drive (una carpeta de archivos fuera de git).
2. Copiá [plantillas/AGENTS.md](plantillas/AGENTS.md) a la raíz de tu repositorio con el
   nombre `AGENTS.md` y reemplazá todo lo que está entre `<...>`.
3. Pedile a tu agente el comando de verificación, con el texto listo de
   [plantillas/pedido-verificacion.md](plantillas/pedido-verificacion.md). Sin ese comando
   no hay paso 4.
4. Copiá al drive del Captain: [plantillas/CREW.md](plantillas/CREW.md) como `CREW.md`,
   [plantillas/NOTES.md](plantillas/NOTES.md) como `NOTES.md`, y las tres reglas de
   [reglas/](reglas/) en una carpeta `reglas/`.
5. Activá el revisor: creá una automatización en Capy con el texto de
   [reglas/reviewer.md](reglas/reviewer.md), disparada por cada PR abierto o actualizado.
6. Hacé un pedido chico y seguí el recorrido de [docs/ejemplo.md](docs/ejemplo.md) al lado.

Si algo de esto no lo podés hacer solo, pegale a tu agente el paso entero: los agentes
leen estas plantillas.

## Dónde va cada archivo en Capy

Son dos lugares distintos y conviene entender por qué. El **repositorio** es tu código y
su historia. El **drive del Captain** son los archivos del agente, fuera de git, que sus
threads leen.

| Archivo | Dónde vive | Quién lo lee |
|---|---|---|
| `AGENTS.md` | Raíz de tu repositorio, en git | Todos los threads, al arrancar. También el revisor automático. |
| `CREW.md` | Drive del Captain | Todos los threads del crew, en cada turno. |
| `NOTES.md` | Drive del Captain | El Captain; vos lo podés leer. |
| `plantillas/brief.md`, `plantillas/pull-request.md`, `plantillas/reporte.md` | Drive del Captain | El Captain y los threads. |
| `reglas/*.md` | Drive del Captain | El Captain, los threads y el revisor. |
| Este README y `docs/` | Tu repositorio o donde descargues esto | Vos. |

Por qué así:

- Capy lee el `AGENTS.md` de la raíz del repositorio **al arrancar cada thread**, y las
  reglas que escribas ahí las hace cumplir el revisor como si fueran defectos. Por eso en
  el repo va sólo lo que todo trabajo necesita saber del proyecto
  ([Instructions](https://docs.capy.ai/instructions)).
- El drive del Captain guarda lo que no es código y tiene que sobrevivir a los threads:
  reglas del crew, plantillas, reportes. Su `AGENTS.md` no lo leen los threads del crew;
  el que sí leen todos es `CREW.md` ([Captains](https://docs.capy.ai/captains#captain-drive)).
- El drive no se carga entero en cada turno: un skill muestra su nombre y una línea de
  para qué sirve hasta que alguien lo abre, y del drive se leen las pocas líneas que cada
  thread necesita. Las instrucciones del repositorio, en cambio, se cargan en todos los
  turnos, y por eso el `AGENTS.md` del repo tiene que ser corto
  ([Skills](https://docs.capy.ai/skills)).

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
falla cuando alguien se olvida. En mi proyecto —el que uso a diario— la mitad son reglas
que algo impide y la otra mitad es disciplina.

**Obligatorio porque lo impide algo técnico:**

- La verificación da **falso** si falla un solo paso. No es un resumen de lo que pasó: es
  un resultado. Si tu comando de verificación termina bien con un paso roto, no sirve.
- El merge está **atado al commit verificado**: si alguien empujó algo después, GitHub
  rechaza el merge. Eso es `--match-head-commit` con `gh pr merge`.
- La protección de rama, si la activás, impide el push directo a la rama principal.
  **Recomiendo activarla.** En repositorios privados GitHub la cobra; en públicos es
  gratis. Mientras no esté activa, nada impide técnicamente un push directo: la regla la
  cumplimos nosotros.
- Un pedido de aprobación que no avanza sin un clic de la persona: mientras el permiso de
  mergear no lo tenga el agente, la entrega se detiene en vos.

**Depende de que se cumpla (disciplina del agente):**

- Un thread por trabajo, una rama por trabajo, nunca trabajar en la rama principal.
- Que el autor de un PR no lo mergee él mismo con hallazgos abiertos. La review deja
  hallazgos; si no hay protección de rama, nadie impide mergear igual.
- Evidencia antes y después. Desde hoy la exige el revisor como bloqueante, y eso la hace
  semi-obligatoria: sigue dependiendo de que el revisor corra.
- Un cambio por publicación, con un chequeo de salud después.
- Máximo dos rondas de arreglos antes de frenar y avisar.
- Que una lección se vuelva regla sólo si la persona la elige.

**Propuesta: todavía no funciona en mi proyecto.** Lo que sigue es lo que quiero que
pase, no lo que pasa hoy.

- Volver a verificar la rama principal después de una tanda de merges. Hoy cada PR se
  verifica contra la principal del momento, y nadie verifica la suma.
- Una prueba de humo después de publicar, además del chequeo de salud.
- Que el Captain abra él mismo el resultado de la verificación en vez de confiar en la
  ruta que le pasa el thread.
- La vuelta atrás escrita antes de publicar: la adoptamos el mismo día que escribí esto y
  todavía no tiene uso real. Está en [reglas/publicar.md](reglas/publicar.md) como
  checklist, y no tengo un caso que la haya probado.

Nada de esto viene con números. No pongo porcentajes ni tiempos porque no tengo una
medición que los respalde.

## Cómo dejar tu opinión

Abrí un [issue](https://github.com/danschwab2002/software-factory/issues/new?template=opinion.md) con la plantilla de opinión: qué
probaste, qué funcionó y qué no. Me sirve sobre todo lo que tuviste que adivinar, porque
eso es exactamente lo que hay que corregir en estas reglas.

## Si no usás Capy

Todo el aislamiento y el reparto que acá damos por hechos hay que declararlo en otras
herramientas. Las reglas listas para copiar están en
[docs/otras-herramientas.md](docs/otras-herramientas.md).

## Índice

| Archivo | Qué tiene |
|---|---|
| [plantillas/AGENTS.md](plantillas/AGENTS.md) | Reglas del proyecto y del Captain. Va en la raíz de tu repositorio. |
| [plantillas/CREW.md](plantillas/CREW.md) | Reglas cortas que leen todos los threads. Va en el drive del Captain. |
| [plantillas/NOTES.md](plantillas/NOTES.md) | Dónde el Captain anota el plan y los aprendizajes, casi vacío. |
| [plantillas/brief.md](plantillas/brief.md) | Pedido, qué es «terminado», cómo se prueba, qué queda afuera. |
| [plantillas/pull-request.md](plantillas/pull-request.md) | Qué cambió, commit verificado, evidencia, cómo volver atrás. |
| [plantillas/reporte.md](plantillas/reporte.md) | Lo que entrega un thread al terminar, con lecciones. |
| [plantillas/pedido-verificacion.md](plantillas/pedido-verificacion.md) | El pedido listo para que un agente arme el comando de verificación. |
| [reglas/evidencia.md](reglas/evidencia.md) | Qué evidencia corresponde a cada tipo de cambio. |
| [reglas/reviewer.md](reglas/reviewer.md) | El texto del revisor automático, listo para una automatización. |
| [reglas/publicar.md](reglas/publicar.md) | Lista para mergear, publicar, comprobar y volver atrás. |
| [docs/ejemplo.md](docs/ejemplo.md) | Un cambio chico e inventado, de punta a punta. |
| [docs/otras-herramientas.md](docs/otras-herramientas.md) | Qué declarar si no usás Capy. |

## Licencia

MIT. Ver [LICENSE](LICENSE).
