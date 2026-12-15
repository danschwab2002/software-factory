# NOTES

<!--
Va en el drive del Captain. Es su plan y su memoria de trabajo: lo escribe él, vos lo
leés. Arranca casi vacío y crece con el proyecto. Este ejemplo es de un proyecto
inventado: cuando copies el archivo, dejá sólo la estructura.
-->

## Qué es este proyecto

Pizarra es una app inventada para listas compartidas: alguien carga ítems y los demás los
tachan desde el teléfono. Lo que importa ahora: que dos personas puedan cargar a la vez sin
duplicar.

## Estado

- Andando: listas, invitaciones, tachado.
- En curso: que un ítem repetido no se duplique (PR abierto).
- Frenado: exportar a PDF, espera una decisión de producto.

## Decisiones que no están en el spec

- Las listas no se borran, se archivan. El porqué: alguien las puede estar usando.
- El total de una lista se calcula al mostrarla, no se guarda. Se guardaba y se
  desincronizaba cuando dos personas cargaban juntas.

## Aprendizajes

<!-- Lo que aprendimos trabajando. Sólo pasa a las reglas si la persona lo elige. -->

- Un cambio que toca la pantalla necesita la captura del antes **antes** de programar. En
  dos trabajos la pedimos al final y no se pudo mostrar el estado original.
- Si el pedido dice «no funciona» sin el caso exacto, conviene pedir el caso antes de
  planificar: dos rondas de arreglos salieron de ahí.
