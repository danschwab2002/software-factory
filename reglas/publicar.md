# Publicar: la lista de antes, durante y después

Tres momentos y una pregunta cada uno: ¿está listo para entrar?, ¿se puede volver atrás?,
¿funciona después de publicar?

Los comandos de este archivo los corre el **Captain**, no la persona. La persona dice que sí
antes del paso 2.

## 1. Antes de mergear

Todo sobre el **mismo commit**, el que es la punta del PR hoy:

- [ ] La verificación corrió sobre ese commit y dio `success: true`. La ruta del reporte
      está citada en el PR y el commit del reporte es el del PR.
- [ ] Las pruebas extra del área que se tocó se corrieron, no sólo las generales.
- [ ] El revisor del commit revisado no deja ningún `[bloqueante]` abierto. Los
      `[menor]` están arreglados o contestados con el porqué. Los `[nit]` pueden quedar.
- [ ] El PR no tiene conflictos con la rama principal.
- [ ] La evidencia del antes y del después está en la descripción y es del mismo commit.
- [ ] Está escrita la vuelta atrás.
- [ ] Nadie pidió esperar.

Si falta un ítem, el PR no está listo: se dice cuál falta, no se saltea.

## 2. Mergear, atado al commit

```bash
gh pr merge <NÚMERO> --merge --match-head-commit <COMMIT COMPLETO>
```

`--match-head-commit` es lo que hace que la regla sea técnica y no una promesa: si alguien
empujó algo después de la verificación, GitHub rechaza el merge. Sin ese parámetro se
puede mergear un commit que nadie verificó.

Anotá el commit del merge. Es el que se va a verificar y a observar.

## 3. Publicar

- **Un cambio por publicación.** Si se publican tres cambios juntos y algo se rompe, no se
  sabe cuál fue. Si de verdad hay que publicar varios, se verifica la rama principal
  **después** de mergear todos y **antes** de publicar (esto hoy es una propuesta: ver la
  sección honesta del README).
- Si la publicación corre sola al mergear: el merge **es** la publicación, y el paso 2 ya
  te comprometió. En ese caso el punto anterior no es opcional.

## 4. Comprobar que funciona

- El chequeo de salud del servicio responde bien (el que devuelve 200 y dice «estoy
  vivo»). Si falla: vuelta atrás inmediata, sin investigar primero. Si tu proyecto no tiene
  un chequeo de salud, la comprobación es abrir la aplicación y hacer la acción principal.
- Una prueba de humo del camino principal: abrir la pantalla principal, hacer la acción
  más común, ver que responde. No es la suite: son treinta segundos.
- Si el cambio toca algo que sólo se juzga en el uso real (una pantalla en el teléfono,
  audio, un envío), la persona prueba y confirma.

## 5. Volver atrás

Se escribe **antes** de publicar, y tiene que ser una frase que alguien pueda ejecutar sin
pensar:

- **Revertir el commit**: `git revert -m 1 <COMMIT DEL MERGE>` sobre la rama principal,
  PR y publicar. Es el camino normal si no hay migraciones.
  `-m 1` es obligatorio cuando el PR entró con un merge: ese commit tiene dos padres y git
  no sabe por dónde deshacer. Sin `-m 1` responde «is a merge but no -m option was given» y
  no hace nada. El `1` significa «el lado principal», o sea la rama a la que mergeaste.
  Revertir el merge deshace **todos** los commits del PR; revertir el último commit del PR
  deja adentro el resto.
- **Volver al despliegue anterior** desde el panel del servicio, si la publicación falló y
  hay que recuperar rápido.
- **Datos**: si el cambio migró datos, la vuelta atrás del código no alcanza. Si no hay una
  vuelta atrás de los datos, esto no se publica sin una copia de seguridad y el sí explícito
  de la persona.

## 6. Si algo falló

Se avisa en el acto, con el commit, el síntoma y la vuelta atrás que se aplicó. No se
arregla «en caliente»: el arreglo es un PR nuevo con su verificación y su evidencia.
