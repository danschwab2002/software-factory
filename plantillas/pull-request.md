# Título del PR

<!--
Formato sugerido: <tipo>(<área>): qué hace, en una línea. Ejemplo:
fix(listas): cargar dos veces el mismo ítem ya no lo duplica
-->

## Qué cambia

<UNA O DOS FRASES PARA LA PERSONA, SIN JERGA: qué va a notar distinto.>

## Commit verificado

Resumen pegado acá, no sólo una ruta de máquina:

- Commit: `<SHA COMPLETO>`
- Verificación: `<COMANDO_DE_VERIFICACION> --sha <SHA>`
- Resultado: `success: true` en <N> pasos, <TIEMPO> en total
- Pasos salteados: <NINGUNO / CUÁLES Y POR QUÉ>
- Pruebas extra del área: <CUÁLES, O «NINGUNA»>

Un push nuevo a esta rama invalida esta línea: la descripción se actualiza con el commit
nuevo y su resultado nuevo. La ruta del reporte se puede sumar al final, pero no reemplaza
al resumen: quien lee el PR no tiene esa máquina.

## Evidencia

### Antes

<CAPTURA, AUDIO, SALIDA DE LA PRUEBA O NÚMEROS, SEGÚN reglas/evidencia.md. Con el commit
o la fecha en que se capturó.>

### Después

<LO MISMO, SOBRE EL COMMIT VERIFICADO.>

## Cómo se vuelve atrás

Acá va la **forma** de deshacer esto, porque el commit del merge todavía no existe: lo
completa el Captain después de mergear.

<UNA LÍNEA CONCRETA. Ejemplo: «revertir el merge con `git revert -m 1 <COMMIT DEL MERGE>`
sobre la rama principal; no hay migración ni datos que deshacer». El `-m 1` no es opcional
cuando el PR entra con merge: sin él, git no puede revertir un commit de dos padres.>

## Qué no cambia

<PARA QUE LA PERSONA SEPA QUÉ MIRAR Y QUÉ NO. Si no se puede listar nada, decilo.>

## Riesgos

- Migraciones: <sí/no>
- Cambia datos existentes: <sí/no, cuáles>
- Requiere una variable nueva: <sí/no, nombre sin valor>
