# WIKI DANI
## Comandos de git
### Comandos básicos
+ Git --version <br />
sirve para ver la versión de mi git
+ Git help <br />
me ayuda a ver los comandos básicos de git 
+ Git (comando) help <br />
me permite ver los comandos que pueda tener ese comando.
+ mkdir <br />
sirve para crear una carpeta 
+ cd (carpeta) <br />
sirve para moverme hacia una carpeta, es decir, hacia delante.
+ cd .. <br />
me permite moverme hacia atras 
+ ./ <br />
me dice el directorio en el que estoy
+ ../ <br />
me dice el directorio en el que estaba
+ ls -la <br />
me muestra el contenido de la carpeta

### Inicializar un respositorio en una carpeta
Antes de realizar cualquier respositorio primero hay que crear una carpeta en cualquier ruta, hacer "git bash here" desde dentro de la carpeta y inicializarlo. tambien se puede crear la carpeta desde dentro del git local.
<br />
+ Git init <br />
Inicializa la carpeta y crea un repositório.
+ git config --global user.name "" y git config --global user.email <br />
antes de añadir ficheros al repositorio tengo que configurar datos personales para poder hacer un seguimiento de los cambios. 
+ Git clone (url) <br />
Sirve para copiar un repositorio GIT. Si quiero copiar un repositorio en el mío primero tengo que clonar mi repositorio. 
+ ls -la <br />
me muestra el contenido de la carpeta.
+ Git status <br />
Sirve para poder ver el estado del repertorio. Si no tengo hecho ningun commit saldrá vacio.
+ nano ejemplo.txt <br />
Con este comando estoy diciendo que voy a crear una fichero .txt, con el que voy a trabajar mas adelante. Puedo hacer un git status para ver el contenido del repositorio. 
+ git add ejemplo.txt <br />
añade al repositorio el fichero ejemplo.txt para que podamos commitearlo despues. 
+ git commit -m "ejemplo añadido" <br />
graba una instantanea del staging area. Al usar -m estoy permitiendo que agrege los cambios y que los confirme. 
+  git commit -a  <br />
permite saltarme el paso de git add ., ya que al usar -a estoy diciendo que a la vez que grabo estoy agregando el último commit que he grabado. 
+ git reset <br />
Deshace cambios y commits
+ git reset HEAD <br />
Deshace el último commit y saca del staging area los archivos modificados.
+ git reset -soft <br />
Deshace el último commit pero no saca del staging area los archivos modificados. 
+ git reset -hard <br />
Deshace el último commit, saca del staging area los archivos modificados y pisa los cambios del directorio de trabajo. 
+ git rm <br />
Remueve archivos del staging area. 
+ git stash <br />
Guarda cambios realizados en el stage y el index para confirmarlos mas tarde. 
### Creando y administrando ramas <br />
+ gi branch NombreRama<br />
Enlista, crea y administra una rama.
+ git checkout NombreRama <br />
Permite cambiar de rama. 
+ git branch -d NombreRama <br />
Elimina una rama.
+ git merge NombreRama <br />
Combina 2 ramas. Preferentemente hacerlo con la rama master.
+ git tag NombreEtiqueta <br />
Añade una etiqueta a la rama en la que estamos. 
+ git tag <br />
Visualiza todas las etiquetas que tenemos. 
+ git tag -d NombreEtiqueta <br />
Elimina una etiqueta. 
### Intercambio y actualización de proyectos. 
+ git remote add origin <br />
Pegar enlace de gitHub
+ git remote -v <br />
Permite ver todos los enlaces que tenemos pegados. 
+ git pull origin master <br />
Descarga el proyecto pegado desde GitHub.
+ git push -u origin (RamaActual) <br />
Sube el repositorio a GitHub. Puede pedirme iniciar sesión. 
 








