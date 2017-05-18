
Comandos Git

Tu identidad
Lo primero que deberías hacer cuando instalas Git es establecer tu nombre de usuario y dirección de correo electrónico. Esto es importante porque las confirmaciones de cambios (commits) en Git usan esta información, y es introducida de manera inmutable en los commits que envías:
$ git config --global user.name "John Doe"
$ git config --global user.email johndoe@example.com

Tu editor
Ahora que tu identidad está configurada, puedes elegir el editor de texto por defecto que se utilizará cuando Git necesite que introduzcas un mensaje. Si no indicas nada, Git usa el editor por defecto de tu sistema, que generalmente es Vi o Vim. Si quieres usar otro editor de texto, como Emacs, puedes hacer lo siguiente:
$ git config --global core.editor emacs
Tu herramienta de diferencias
Otra opción útil que puede que quieras configurar es la herramienta de diferencias por defecto, usada para resolver conflictos de unión (merge). Digamos que quieres usar vimdiff:
$ git config --global merge.tool vimdiff

Comprobando tu configuración
Si quieres comprobar tu configuración, puedes usar el comando git config --list para listar todas las propiedades que Git ha configurado:

Empezando - Obteniendo ayuda
Obteniendo ayuda
Si alguna vez necesitas ayuda usando Git, hay tres formas de ver la página del manual (manpage) para cualquier comando de Git:
$ git help <comando>
$ git <comando> --help
$ man git-<comando>
Por ejemplo, puedes ver la página del manual para el comando config ejecutando:
$ git help config
Estos comandos están bien porque puedes acceder a ellos desde cualquier sitio, incluso sin conexión. Si las páginas del manual y este libro no son suficientes y necesitas que te ayude una persona, puedes probar en los canales #git o #github del servidor de IRC Freenode (irc.freenode.net). Estos canales están llenos de cientos de personas muy entendidas en Git, y suelen estar dispuestos a ayudar.


Inicializando un repositorio  
Si estás empezando el seguimiento en Git de un proyecto existente, necesitas ir al directorio del proyecto y escribir(marca que carpeta se va seguir de aquí en adelante):
$ git init

Verifica los archivos modificados y los muestra en rojo

$ git status


Agrega el archivo a la lista del commit para ser guardado

$ git add nombre_archivo

Agrega todos los archivo a la lista del commit para ser guardado

$ git add -A


Guarda todo lo que se mando al commit 

git commit -m 'My cool and descriptive message'


VER TODOS LOS COMMIT GUARDADOS
$ git log
Volver a un punto de guardado por el commit
$ git checkout 7164fdf6d028c23328c201f53854ce9be49f4808

(Los números de arriba es la dirección del commit)

BORRAR UN COMMIT

$ git reset –-soft 7164fdf6d028c23328c201f53854ce9be49f4808

Borrar todos los commit
$ git reset –-hard


Parra volver al master
$ git checkout master

Branch son las ramas que guardan los commits
Ver todos los branch
$ git branch

Crear una nueva rama tiene todo los commit de la head
$ git branch nombre_nueva_rama
Crear una nueva rama y se mueve a ella
$ git branch -b  nombre_nueva_rama

Moverse a una rama
$ git checkout nombre_ramaaa_escogida

UNIR COMMITS DE UNA RAMA CON OTRA

-PRIMERO COLOCARSE EN L RAMA QUE VA ALMACENAR LOS COMMITS DEL OTRO

$ git merge test

CLONAR UN PROYECTO DE LA RED
Ubicarse donde se va clonar elproyecto
$ git clone dirección_url


Subir un proyecto a github
Ubicarse en la carpeta local de repositorio y poner el comando
$ git remote add origin https://github.com/RodrigoSalazar1991/ejemplo.git


Luego de estar vinculado ponermos el comando para subir el proyecto
$ git push -u origin master


LUEGO COLOCAR LOS DATOS DE USUARIO Y CONTRASEÑA Y LISTO
