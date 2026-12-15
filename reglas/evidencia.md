# Evidencia: qué se muestra del antes y del después

Todo PR deja la evidencia que corresponde a lo que toca, **antes y después**, sobre el
commit que se pide mergear. Si un cambio no altera nada visible ni medible, el PR dice
**por qué** no hay evidencia, en vez de omitirla.

Los comandos de este archivo los corre el thread. La captura o el audio los puede sacar el
agente en su máquina **o la persona en su teléfono**, y en los dos casos se adjunta al PR.

La regla que hace que esto funcione es el orden: **el «antes» se captura antes de tocar el
código**. Si se captura al final, ya no existe el estado original y no hay nada que
comparar.

## Elegí el tipo según lo que cambia

| Cambia | Evidencia | Formato |
|---|---|---|
| Algo que se ve en una pantalla | Captura del antes y del después | PNG. Una imagen lado a lado por **estado** que cambie (normal, vacío, error), en los tamaños que puedas: teléfono y escritorio si tenés los dos |
| Un texto, un documento o un correo | El texto completo antes y el después | Bloque de código o captura, con el cambio resaltado |
| Una cuenta, un cálculo o una decisión | La salida de una prueba que falla antes y pasa después | Log o captura de la prueba en rojo y en verde |
| Datos guardados | Cuántos registros y con qué forma, antes y después | Una consulta y su resultado, o una tabla |
| Voz o audio | Un tramo de la salida real, con la misma entrada | Audio, más duración y una comprobación objetiva (por ejemplo, que el audio dure lo que debe) |
| Video o una animación | Un fragmento con un cuadro extraído | MP4 y captura de un cuadro |
| Tiempos o rendimiento | El número medido, no la impresión | Tres corridas, con el promedio y el peor caso |
| Algo que manda un mensaje, un correo o un pago a un tercero | El registro del envío de prueba | Captura de la bandeja o del panel del proveedor de prueba, nunca el real |

## Reglas de la evidencia

- **Sin datos reales.** Capturas, audios y registros sólo con datos de prueba inventados.
  Si el caso real es necesario, se reproduce con datos falsos que lo imiten.
- **El mismo escenario antes y después.** Mismo tamaño de pantalla, misma entrada, mismos
  datos. Dos capturas de casos distintos no comparan nada.
- **Sobre el commit verificado.** Si después de la evidencia hay un push nuevo, la
  evidencia se vuelve a hacer.
- **Una imagen lado a lado por estado tocado**, no diez capturas sueltas. Si el cambio se
  ve igual en los dos tamaños, alcanza la captura de uno; si sólo tenés uno, decilo.
- **Sólo los estados que cambian.** Si el cambio toca la pantalla con datos y también el
  estado de error, son dos imágenes lado a lado. Los estados que el cambio no toca no se
  capturan.
- **La evidencia no se puede explicar sola.** Debajo de cada imagen va una línea de qué
  se está mirando.
- **Si no aparece en la pantalla, no es evidencia.** Un cambio de comportamiento se
  demuestra con el escenario donde antes fallaba y ahora funciona, no con «buen día».

## Qué hacer cuando el cambio no admite evidencia

Hay cambios que no se pueden mostrar: un renombre interno, una actualización de
dependencias sin efecto visible, un comentario.

En ese caso el PR escribe una sección «Evidencia» con una frase: «este cambio no altera
nada visible; la prueba automática <NOMBRE> cubre el comportamiento y pasa en el commit
verificado». El revisor puede pedir más, pero no puede pedir una captura de algo invisible.

## Dónde queda

- La imagen, el audio o el video se adjuntan a la descripción del PR (se arrastran al
  cuadro de texto del PR, o se pega el link del drive donde quedaron). Un audio de más de
  veinte segundos no reemplaza al dato: va con su duración medida.
- Una copia va al drive del Captain, en `renders/<CODIGO DEL THREAD>/`, con el nombre
  `antes-...` y `despues-...`.
- El PR enlaza esas imágenes, no una ruta local de una máquina.
