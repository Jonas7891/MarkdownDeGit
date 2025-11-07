# Contenidos de Git y GitHub

## 1 - Comandos básicos de la terminal

Aqui inicialmente se mostraran cuales son los principales comandos para saber un poco sobre que es git y como utilizarlo en la terminal de comandos del dispositivo.

# `git`

![](img/img2.png)

En caso tal de querer confirmar que se ha completado la descarga y que esta funcionando correctamente el git ponemos dicho comando y nos saldra la información mostrada.

# `git --version`

![](img/img1.png)

Aqui se mostrara la version en la que se encuentra actualmente instalado el programa de git

# `git --help`

![](img/img3.png)

Con este comando podremos consultar cuales son todos los comandos que utiliza git y como se escriben especificamente para no cometer errores.

# `dir`

![](img/img4.png)

Con este comando nosotros podemos ver que archivos estan en nuestro dispositivo el cual inicializamos la terminar del CMD.

# `cd`

![](img/img5.png)

En la imagen se presencia como luego de poner el comando y el nombre de la carpeta a donde nosotros queremos ingresar nos muestra que ingresamos exitosamente a dicha carpeta alojada en el dispositivo.

Con este comando podemos ingresar a carpetas las cuales estan en nuestro dispositivo. Gracias a esto podremos crear nuestra carpeta de Git en donde guardar todo lo que se realizara.

# `cd ..`

![](img/img5.png)

En la imagen se presencia como luego de poner el comando nos muestra que regresamos a la carpeta de donde nosotros ingresamos anteriormente en la terminal.

Con este comando volvemos a donde inicialmente nos encontrabamos antes de ingresar a la carpeta en la que estabamos actualmente.

# `mkdir "Nombre de la carpeta"`

![](img/img6.png)

Con dicho comando nosotros podemos crear una carpeta en donde nosotros estamos alojados actualmente.

Luego como dicho anteriormente ingresamos a la carpeta y ahi es donde se mostraran los siguientes ejemplos.

# `code .`

![](img/img7.png)

Con este simple comando nosotros podremos ingresar a nuestro Visual Estudio Code ejecutando la carpeta donde se realizo el comando.

![](img/img8.png)

Aqui se muestra como ingresamos a nuestro editor de codigo en la carpeta que creamos anteriormente.


## 2 - Configuración de Git

# `git config --global user.name " "`

# `git config --global user.email " "`

![](img/img9.png)

Dentro del archivo .gitconfig que esta en nuestra carpeta de usuarios del dispositivo podemos encontrar como se creo exitosamente nuestro usuario y contraseña.

![](img/img10.png)

con estos 2 comandos nosotros podremos configurar nuestro usuario y contraseña de nosotros en Git.

# `copy con archivo.py`

![](img/img11.png)

Con este comando podemos crear un archivo dentro de nuestra terminal y se vera reflejado en el nuestro editor de codigo al momento de terminar de hacer el archivo.

# `print("Hola mundo")`

![](img/img12.png)

Con este comando podemos mostrar en pantalla de python un simple Hola Mundo que fue creado desde la terminal de nuestro dispositivo.

## 3 - "git init"

# `git init`

![](img/img13.png)

Este comando es el que se utiliza para realizar el inicio de git dentro de nuestra carpeta antes creada (EjemplosGit)

## 4 - Ramas en Git

# `git branch -m nombre-de-la-rama`

![](img/img14.png)

Con este comando nosotros podremos realizar la creacion de una nueva rama dentro de nuestro dispositivo. Tambien con este mismo si queremos realizar un cambio de rama, ahí se ve como se hace el cambio directamente luego de ejecutar el comando.

## 5 - "git add" y "git commit"

# `git add`

![](img/img16.png)

con este comando nosotros podemos ingresar un archivo en especifico que nosotros queremos agregar a nuestro repositorio en git y así realizar nuevas acciones tanto en el Github como directamente en el Git.

Luego de agregar el archivo a nuestra rama, vemos de nuevo con el comando *Git Status* que ya esta correctamente subido y que todo esta funcionando correctamente.

# `git commit -m "Este es mi primer commit"`

![](img/img17.png)

Este comando sirve para realizar comentarios con respecto a las actualizaciones que se estan realizando hasta el momento con base a lo que llevamos de la creacion de un fichero y todo lo que viene a continuacion.

## 6 - "git log" y "git status"

# `git log`

![](img/img18.png)

Este comando nos permite ver los comentarios que nosotros realizamos con base lo que estamos subiendo al repositorio local del git.

# `git status`

![](img/img15.png)

Con este comando nosotros podemos ver que archivos tenemos en la carpeta donde ejecutamos el git bash para poder realizar acciones con estos archivos y ver como afontunadamente se subio nuestro "archivo.py".

## 7 - "git checkout"

Para poner en contexto de que es un git checkout debemos realizar algun cambio dentro de nuestro "archivo.py" para poder ver la funcionalidad del mismo:

![](img/img19.png)

Así es como incialmente se tiene el "archivo.py". Ahora se le va a realizar un pequeño cambio y realizaremos el comando:

![](img/img20.png)

Listo, con el codigo hecho de una manera diferente y sin guardar un commit del mismo realizamos el comando y vemos su funcionamiento:

# `git checkout`

![](img/img19.png)

Aqui se muestra como despues de realizar el comando en git, se restablece automanticamente el archivo de vuelta a cuando se realizo la insercion del mismo a el repositorio local y a cuando se realizo el commit.

## 8 - "git alias"

# `git log --graph --decorate --all --oneline`

Este comando nos ayuda a ver nuestros logs de una manera mas simple y formalizada, detallada y especifica sobre todos los commits que se han realizado en nuetros repositorio local.

# `git config --global alias.tree --graph --decorate --all --oneline`

Con este comando nosotros podemos realizar comandos de una manera mas rapida, llamando comandos creados por nosotros a partir de la configuracion de nuestro git.

![](img/img21.png)

## 9 - "git diff"

En muchos casos, nosotros no queremos realizar una fotografia de los cambios que se le estan realizando a un fichero internamente, si nosotros estamos trabajando con una copia de ese fichero sin registrar, nosotros podemos hacer con el siguiente comando ver que cambios se han realizado dentro del fichero.

![](img/img22.png)

# `git diff`

![](img/img23.png)

Con esto se puede ver que se elimino, que se agrego y cuantas nuevas lineas fueron cambiadas, editas o manipuladas.

## 10 - Desplazamiento en una rama

# `git log --oneline --graph --decorate --all`

![](img/img24.png)

con ese comande se pueden ver cuales fueron las ramas que hicieron algun cambio en la carpeta donde nosotros iniciamos el git y que se realizo.


## 11 - "git reset --hard" y "git reflog"

# `git reset --hard <commit>`

![](img/img25.png)

mueve el HEAD y la rama al commit indicado y descarta cambios del área de trabajo, Este proceso es irreversible por en caso tal de fallar en algun comando o demas. En el ejemplo se muestra como es el antes y el despues de subir el archivo que habia en la carpeta

# `git reflog`

Muestra que cambios se han hecho en la sesion que se inicio y cuales fueron los comandos que se hicieron al igual que: 

# `git log`

## 12 - "git tag"

![](img/img26.png)

Este comando se usa para crear marcadores estáticos en commits específicos de tu historial de Git, como si fueran puntos de referencia o "etiquetas" para versiones importantes de los proyectos.

## 13 - "git branch" y "git switch"

# `git branch -M "Nombre de la nueva rama a crear"`

![](img/img27.png)

Se usa para crear una nueva rama dentro del local de Git para poder subir archivos ejemplando como si fuera desde otra cuenta de usuario para ser subido a un repositorio de Github

# `git swith "Nombre de la rama a la cual se desea cambiar"`

![](img/img28.png)

Como se muestra en el ejemplo se puede cambiar de rama por si se desea realizar cambios o demas comandos dentro de esa rama con los archivos que se han subido o editado.

## 14 - "git merge"

![](img/img29.png)

Como se muestra en la imagen, convina todas las ramas para saber en su totalidad cuales han sido todos los comandos y commits que se han realizado.

![](img/img30.png)

## 15 - Resolución de conflictos en Git

Para la resolucion de conflictos en git nos podemos apoyar con el:

# `git diff`
# `git status`

En caso tal de un error borrar el archivo que se subio al repositorio local, actualizarlo, corregirlo y volver a realizar el proceso para subirlo al Github.

## 16 - "git stash"

![alt text](img/image-1.png)

Muestra como ya se han hecho los cambios y si se hizo el guardado correcto de los datos subidos en caso tal de que se haya hecho un cambio dentro de uno de los archivos.

## 18 - Reintegración de ramas en Git

Con comandos como: 

# `git switch`

Se peude volver a ramas las cuales se han creado anteriormente y ver que archivos hay en caso tal de que se quiera realizar algun cambio

## 19 - Eliminación de ramas en Git

![alt text](img/image.png)

# `git branch -D "Nombre de la rama que desea eliminar"`

De esta manera nosotros podemos eliminar una rama creada en git 

## 20 - Introducción a GitHub

Se debe crear una cuenta en git sea en google o de manera convencional con el correo.

![alt text](img/image-2.png)

## 21 - Primeros pasos en GitHub

![alt text](img/image-3.png)

En ese apartado se puede editar datos personales los cuales para cada usuario los vea necesario implementar o tener en el perfil de Github

## 22 - Repositorio personal

![alt text](img/image-4.png)

En el apartado superior en la flecha del mas nosotros podemos hacer nuestro repositorio sea local o remoto

![alt text](img/image-5.png)

## 23 - Local y Remoto

Luego de crear el repositorio, se puede ajustar para saber si se desea hacer de manera local o remoto, la diferencia es que:

Remotamente solo la ve el usuario el cual creo el repositorio

Remoto es que todos los usuarios pueden ver el repositorio que fue creado

## 24 - Autenticación SSH en GitHub

![alt text](img/image-6.png)

Esta es la manera para crear un SSH dentro de GitHub y sirve para que cada que se quiera hacer un:

# `git push`

A un repositorio, no es necesario colocar contraseña y usuario para ingresar directamente y subir los archivos.

## 25 - Repositorio proyecto

![alt text](img/image-7.png)

Así se ve luego de agregar archivos al repositorio luego de haber subido los necesarios y requeridos para subir.

## 26 - "git remote"

# `git remote`

![alt text](img/image-8.png)

Sirve para saber si originalmente tenemos iniciada la sesion de git en nuestro computador o si directamente estamos conectados desde otra fuente. En este caso al ser ingresados los archivos desde el computador personal aparece que desde donde yo subi todo es el Original.

## 27 - Subida de un proyecto a GitHub

![alt text](img/image-7.png)

Aqui vemos al igual que el repositorio todo lo que nosotros subimos y hace parte de nuestro proyecto. Recordar que se puede compartir con mas personas para que vean y/o editen los archivos subidos.

## 28 - "git fetch" y "git pull"

![alt text](img/image-9.png)

# `git fetch`

Este comando sirve para descarga los commits, archivos y referencias de un repositorio remoto a tu repositorio local, pero no modifica tu rama de trabajo actual.

# `git pull`

![alt text](img/image-10.png)

Este comando nos ayuda a subir los archivos al repositorio remoto, en este caso los archivos ya fueron subidos al repositorio como se mostro anteriormente en imagenes.

## 29 - "git clone"

# `git pull`

![alt text](img/image-11.png)

Este comando surve para clonar un repositorio que ya ha sido creado. Esto se ve en los repositorios creados de Github

## 30 - "git push"

# `git push`

![alt text](img/image-12.png)

Aqui se muestra como se suben los archivos que actualmente no estaban en el repositorio remoto.

## 31 - "Fork" en GitHub

El Fork es un tipo de practica que se usa en Github para copiar un repositorio ageno al de nosotros para copiarlo y hacerle cambios los cuales usted crea convenientes para hacer y mostrar al propietario una mejor manera de hacer lo que estaba anteriormente en el repositorio del propietario.

## 32 - Flujo colaborativo en GitHub

El flujo colaborativo en GitHub se refiere al conjunto de pasos y buenas prácticas que permiten que varios desarrolladores trabajen de manera organizada sobre un mismo proyecto. Este proceso comienza con la creación de issues para definir las tareas o problemas a resolver. Luego, cada integrante del equipo crea una rama (branch) independiente donde desarrolla su funcionalidad o corrección.
Una vez finalizados los cambios, se genera un Pull Request (PR) para solicitar la revisión del código por parte de otros miembros. Esto permite mantener la calidad del proyecto y detectar errores antes de integrarlos a la rama principal. Finalmente, cuando el código ha sido aprobado y probado, se realiza el merge hacia la rama principal (generalmente main o develop), asegurando que la integración sea limpia y estable.

## 33 - "Pull Request (PR)" en GitHub

Durante el proceso de colaboración, es común que dos o más desarrolladores modifiquen las mismas líneas de un archivo. Cuando esto sucede, GitHub no puede determinar automáticamente qué versión conservar, lo que genera un conflicto de fusión.

## 36 - Sincronización de un Fork en GitHub

Cuando un usuario realiza un fork, crea una copia de un repositorio ajeno dentro de su cuenta personal, lo que le permite hacer modificaciones sin afectar el proyecto original. Con el tiempo, el repositorio original puede recibir actualizaciones, por lo que es necesario sincronizar el fork para mantenerlo actualizado.
Esto se logra agregando el repositorio original como remoto secundario (upstream) y ejecutando comandos como git fetch upstream y git merge upstream/main. De esta forma, los cambios recientes del repositorio principal se incorporan en el fork del usuario, evitando conflictos y asegurando que las contribuciones se realicen sobre la versión más actualizada del proyecto.

## 37 - Markdown en GitHub

![alt text](img/image-13.png)

Siempre que nosotros vamos a subir un proyecto o archivos a un repositorio, se deberia de crear un README.md 

En el cual nosotros vamos a hablar sobre que hay en su totalidad de las cosas que nosotros subimos como si fuera un commit dentro del git.

## 38 - Herramientas gráficas (GUI) para Git y GitHub

Las herramientas gráficas las cuales permiten gestionar repositorios Git sin necesidad de usar la línea de comandos. Estas aplicaciones facilitan la visualización del historial de cambios, ramas, commits, y conflictos de manera más intuitiva.

## 39 - Git y GitHub "flow"

El término Git Flow o GitHub Flow se refiere a un conjunto de estrategias de ramificación diseñadas para organizar el trabajo en proyectos de software.

## 40 - Ejemplo Gitflow

El ejemplo mas practico es nosotros ver en que rama vamos a realizar los cambios despues de haber subido el proyecto a nuestro repositorio compartido con los miembros de mi equipo.