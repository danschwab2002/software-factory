# Un cambio de punta a punta (ejemplo inventado)

Todo lo que sigue es un proyecto inventado, con datos inventados. Sirve para ver el
recorrido completo sin tener que imaginar nada.

**El proyecto.** *Pizarra* es una aplicación web para listas compartidas: alguien carga
ítems de compras y los demás los tachan desde el teléfono. Tiene una pantalla, un botón
«Agregar» y una lista.

**Las palabras que van a aparecer** (cada una, la primera vez):

- **Repositorio**: la carpeta del proyecto con todo su historial de cambios.
- **Rama**: una línea de trabajo paralela. La principal se llama `main`.
- **Commit**: una foto del código en un momento, con una huella única (el **SHA**) que
  cambia si cambia una sola letra.
- **PR (pull request)**: el pedido de sumar una rama a `main`, con el cambio a la vista.
- **Merge**: aceptar ese pedido y sumar el cambio a `main`.
- **Verificación**: el comando que corre las pruebas sobre un commit y dice si está bien.
- **Evidencia**: la captura, el audio o el número que muestra cómo estaba antes y cómo
  quedó después.

---

## 1. Intención

La persona escribe en el chat del Captain, en sus palabras:

> Si toco dos veces rápido «Agregar», el ítem me aparece dos veces en la lista. Hoy lo
> vengo borrando a mano.

No hay nombre de archivo, ni sospecha de la causa, ni solución propuesta. Eso está bien: el
pedido es el problema, no el arreglo.

## 2. Plan

El Captain abre un issue y escribe el brief. El brief es el archivo
[plantillas/brief.md](../plantillas/brief.md) completado:

> **Issue**: PIZ-41
>
> **Pedido**: «Si toco dos veces rápido Agregar, el ítem me aparece dos veces en la lista.»
>
> **Qué significa terminado**: tocar dos veces rápido «Agregar» deja **un** ítem en la
> lista. Lo comprueba una prueba automática nueva que hoy no existe y que tiene que fallar
> antes del cambio y pasar después. Lo confirma también una captura del antes y del
> después.
>
> **Cómo se prueba**: comando de verificación del proyecto, más la prueba nueva del área
> de listas.
>
> **Evidencia**: pantalla. Antes: captura del teléfono con el ítem duplicado. Después:
> captura del teléfono con un solo ítem, mismo escenario.
>
> **Qué queda afuera**: no se toca el botón «Borrar», ni la sincronización entre dos
> teléfonos (hoy la lista tarda hasta tres segundos en actualizarse en el otro teléfono, y
> eso es otro problema).
>
> **Límites**: máximo dos rondas de arreglos.

Dos cosas del brief valen la pena:

- «Terminado» no es «que funcione»: es un criterio con un evaluador.
- «Qué queda afuera» evita la discusión de después.

## 3. Evidencia del antes

Antes de tocar una línea, el thread captura el problema: abre la aplicación en el teléfono
de prueba, toca dos veces «Agregar» y saca la captura. Todavía no hay prueba automática,
así que la captura es toda la evidencia disponible del estado original.

Esto es lo primero que hace el thread, y no lo último. Al final, el estado original ya no
existe: la única forma de mostrar el antes es haberlo guardado antes.

## 4. Construcción aislada

El Captain abre un thread con su propia máquina. El thread:

1. Lee el `AGENTS.md` del repositorio.
2. Crea una rama: `fix(listas)-doble-carga`.
3. Escribe una prueba que reproduce el problema (falla, porque el problema existe).

```text
✗ listas › tocar dos veces «Agregar» deja un solo ítem
    esperado 1 ítem, recibido 2
```

4. Arregla el código.
5. Hace commit, y el commit tiene un SHA, por ejemplo `4f2b1c9…` en versión corta.

Nada de esto tocó `main`. Si el trabajo se abandona, no queda nada roto.

## 5. Verificación (paso 4a: ejecutar)

```bash
./scripts/verify.sh --sha 4f2b1c9 --spec listas
```

```text
paso       resultado   segundos
install    ok          38.4
types      ok          12.1
tests      ok          64.7
migrate    ok           9.3
build      ok          41.0
extra      ok          18.2   (listas)
--------------------------------
success: true    commit 4f2b1c9a…    total 183.7
reporte: ~/.cache/pizarra-verify/4f2b1c9a/run-01/report.json
```

La verificación corre sobre una copia limpia del repositorio en ese commit, con una base de
datos vacía que se borra al terminar. Si un solo paso falla, el resultado es `success:
false` y el PR no se abre.

## 6. Revisión (paso 4b: leer)

El revisor lee el diff y escribe:

> **Review automática @ 4f2b1c9: 0 bloqueantes, 1 menor, 1 nit.**

Y dos comentarios en línea:

> **[menor]** `listas/agregar.ts:41` — El bloqueo es sólo en la pantalla. Si la misma
> función se llama desde el atajo de teclado del escritorio, sigue duplicando. Cerrarlo
> pidiendo el bloqueo en la función que guarda, no en el botón.

> **[nit]** `listas/agregar.test.ts:12` — El nombre de la prueba dice «click» pero simula
> dos toques. Renombrarla aclara qué cubre.

El thread arregla el `[menor]` (mueve el bloqueo a donde corresponde), contesta el
`[nit]` con un renombre, hace un commit nuevo y **todo vuelve a empezar**: la verificación
y la evidencia se rehacen sobre el commit nuevo. Ese es el tope de dos rondas: si a la
segunda el revisor sigue encontrando lo mismo, se frena y se avisa.

## 7. Evidencia del después

Sobre el commit verificado, el mismo escenario: teléfono, dos toques en «Agregar», captura.
Ahora hay un solo ítem. Las dos capturas se ponen una al lado de la otra en el PR.

## 8. El PR

```markdown
fix(listas): tocar dos veces «Agregar» ya no duplica el ítem

## Qué cambia
Cuando alguien toca «Agregar» dos veces rápido, ahora se guarda un solo ítem.
Antes se guardaban dos y había que borrar uno a mano.

## Commit verificado
- Commit: 7a91de0f3c5b2e88a1d4c6b90f2e7a3d5c8b1e64
- Verificación: ./scripts/verify.sh --sha 7a91de0 --spec listas
- Resultado: success: true en 6 pasos, 181.2 s
- Reporte: ~/.cache/pizarra-verify/7a91de0f/run-02/report.json

## Evidencia
Antes: un ítem duplicado (imagen adjunta, capturada antes del cambio, 2026-12-14).
Después: un solo ítem, mismo escenario (imagen adjunta).

## Cómo se vuelve atrás
git revert 7a91de0f. No hay migración ni datos que deshacer.

## Qué no cambia
El botón «Borrar» y la sincronización entre teléfonos.

## Riesgos
- Migraciones: no
- Cambia datos existentes: no
- Requiere una variable nueva: no
```

## 9. Decisión

La persona mira dos capturas y una frase. No mira código. Dice que sí.

Si hubiera dicho «no, el problema es que el botón queda apretado», eso no es un arreglo:
es un pedido nuevo, con su brief.

## 10. Entrega controlada

```bash
gh pr merge 41 --merge --match-head-commit 7a91de0f3c5b2e88a1d4c6b90f2e7a3d5c8b1e64
```

Si alguien hubiera empujado algo a la rama después de la verificación, GitHub rechaza el
merge. Lo que entra es exactamente lo que se verificó.

## 11. Observación

Se publica y, treinta segundos después, el chequeo de salud del servicio responde bien. La
persona abre la aplicación en su teléfono y toca «Agregar» dos veces: hay un solo ítem.
Punto 7 cumplido.

Si el chequeo de salud hubiera fallado, no se investiga: se vuelve a la versión anterior y
después se mira con calma.

## 12. Aprendizaje

El thread deja su reporte en el drive del Captain:

```markdown
## Resultado
La doble carga de un ítem quedó bloqueada en la función que guarda, no en el botón.

## PR
PR 41 · commit verificado 7a91de0f · success: true · review con 1 menor resuelto, 1 nit

## Qué falta
Nada.

## Costo
Tokens del thread: 3.912.480 · Costo: US$ 0,84 · Total: US$ 0,84

## Lección
El brief pedía bloquear el botón. El revisor encontró que el mismo problema existía en
otro camino de entrada. La próxima vez que un pedido describa un botón, el brief dice
«bloquear la acción», no «bloquear el botón».
```

Esa lección **no** entra sola a las reglas. La persona la lee y decide: si la elige, se
suma una línea a `CREW.md`.

## Qué sería distinto en tu proyecto

- El comando de verificación es tuyo: acá es `./scripts/verify.sh`. Se arma una vez con
  [plantillas/pedido-verificacion.md](../plantillas/pedido-verificacion.md).
- Los horarios y los números de este ejemplo son inventados. Los costos de un trabajo real
  los da el thread, y se leen de su reporte.
- La revisión puede ser la de Capy o la automatización de
  [reglas/reviewer.md](../reglas/reviewer.md). Lo que importa es que sea alguien que no
  escribió el cambio.
