# Pedido listo: armá el comando de verificación

<!--
Se lo pedís al **Captain**, en el chat del Captain: él abre el thread que lo arma. Lo que
devuelve es un comando único que sirve para todos los cambios. Se arma una vez; después se
usa igual siempre. Los comandos los corre el agente, no vos.
-->

---

Necesito el comando de verificación de este proyecto. Es el que va a correr un thread
antes de abrir un PR, y tiene que poder decir «este commit está bien» o «este commit está
mal» sin que nadie más mire.

Antes de escribir nada:

1. Lee el repositorio y contame qué hay: cómo se instala, qué chequeos existen hoy, qué
   pruebas hay, si hay base de datos, si hay más de una aplicación.
2. Si ya existe algo parecido, usalo como base. No inventes otro sistema.

El comando tiene que:

- Correr sobre un commit exacto, en una copia limpia del repositorio (no sobre la carpeta
  de trabajo, que tiene cosas sueltas).
- Instalar desde cero con las versiones fijas del lockfile.
- Correr, en este orden: chequeo de tipos, pruebas automáticas, migraciones sobre una base
  vacía, y build de producción. Los pasos que no aplican a este proyecto (por ejemplo, un
  proyecto que no tiene tipos) los saltea y lo dice en la salida.
- Devolver **error** si falla cualquiera de esos pasos. Un solo paso rojo y el resultado
  tiene que ser «mal».
- Aceptar pruebas extra por parámetro, por ejemplo `--spec nombre`, para correr además las
  del área que se tocó.
- Necesitar una base de datos descartable y no tocar ninguna base real. Si el proyecto no
  tiene base, saltear ese paso y decirlo en la salida.
- Dejar un reporte en una ruta fija con: commit verificado, resultado, cada paso con su
  tiempo, y qué pruebas extra se corrieron.
- Tardar lo razonable. Si algún paso tarda demasiado, proponeme cómo recortarlo y por qué
  no se pierde cobertura.

Entregame:

1. El comando, escrito como un script del repositorio.
2. Qué falta instalar en una máquina nueva para que corra (Docker, navegadores, versiones).
3. Una corrida de prueba real, con su reporte, sobre el commit actual.
4. El pedido de una línea para poner en `AGENTS.md` bajo «Verificación».

Abrí un PR como cualquier otro cambio, sobre una rama, nunca en la principal. Ese PR es el
único que puede no tener un resultado de verificación previo: verificálo corriendo el
comando nuevo sobre su propio commit y pegá el resultado. Si el comando todavía no puede
correr completo, decilo en el PR y que la persona decida.
