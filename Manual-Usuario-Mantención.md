#  Introducción
Este manual tiene como objetivo explicar las tareas principales para la mantención del servidor Rest API, estas tareas consisten en la actualización, carga y descarga de la base de datos y la propia Rest API. Se requiere que el usuario de mantención tenga acceso a las credenciales del servidor y base de datos. 

## 1. Cómo actualizar la Rest API en producción
Para actualizar un cambio en la Rest API en producción debemos conectarnos al servidor con nuestras credenciales, la forma de cómo hacerlo está en el manual de usuario de operación en la sección de **“Cómo conectarse al servidor”**, luego de esto nos ubicamos en la carpeta de la rest api en TITEC1-APIREST, para luego traer cambios si es los hemos hecho en el servidor, debemos estar verificados en el repositorio para traerlos:


<p align="center">
  <img src="https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Mantencion/Picture1.png?raw=true">
</p>


Recordar que hay que usar un `sudo git pull` para ejecutar este trabajo, aquí se nos exigirá nuestras credenciales de GitHub, poniendo todo correctamente, nos aparecerá lo visto en la imagen anterior. En caso de no tener actualizado el repositorio nos trae los cambios hechos en desarrollo.

## 2. Cómo respaldar la base de datos
Para realizar el respaldo de la base de datos debemos ver cual es el nombre de la base de datos, en este caso usaremos una de ejemplo que solo tiene una tabla, la que se ve en la imagen:

<p align="center">
  <img src="https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Mantencion/Picture2.png?raw=true">
</p>


Luego debemos salir de MySQL para después ponernos en la carpeta SERVER, y finalmente ser **super usuarios** con el comando `sudo su`, despues ingresamos este comando:

`mysqldump -u [usuario] -p "prueba_backup" > prueba_backup.sql`

Donde `[usuario]` es nuestro usuario de la base de datos, lo que es `prueba_backup` y `prueba_backup.sql` podemos definirlo nosotros según lo que corresponda, recordar que `prueba_backup` es el nombre de la base de datos y `prueba_backup.sql` es el nombre con el cual respaldamos la base de datos, en la imagen a continuación, se muestra el ejemplo si sale correctamente:

<p align="center">
  <img src="https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Mantencion/Picture3.png?raw=true">
</p>

Luego esto podemos subirlo si buscamos respaldar los cambios, aunque se muestra más a detalle en la subsección **“Cómo respaldar algún cambio hecho en la Rest API en producción”**

## 3. Cómo cargar una copia de la base de datos
Para cargar una copia de la base de datos usaremos la base de datos que respaldamos en la subsección anterior como ejemplo, primero debemos borrar todos los datos y tablas hechas de la base de datos que creamos anteriormente como se muestra en la siguiente imagen:

<p align="center">
  <img src="https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Mantencion/Picture4.png?raw=true">
</p>

Ahora debemos ubicarnos en la carpeta de la sección anterior y utilizar el siguiente comando:

`mysql -u [usuario] -p “prueba_backup” < prueba_backup.sql`

Lo que es `prueba_backup` y `prueba_backup.sql` podemos definirlo nosotros según lo que corresponda, recordar que `prueba_backup` es el nombre de la base de datos y `prueba_backup.sql` es el nombre con el cual respaldamos la base de datos. Si todo sale correctamente podremos ver en la imagen siguiente que todo salió exitosamente:

<p align="center">
  <img src="https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Mantencion/Picture5.png?raw=true">
</p>

## 4. Cómo respaldar algún cambio hecho en la Rest API  en producción
Teniendo en cuenta que si realizamos algún cambio importante en la base de datos, debemos respaldar nuestros cambios en GitHub, para esto vamos a respaldar el archivo creado de la base de datos creada, para esto nos colocamos en SERVER y ponemos lo siguiente:

`git add`

`git commit -m “estoy haciendo un respaldo de ejemplo”`

`git push origin master`

En algún caso nos pedirá credenciales o ser super usuario dependiendo de la situación el ejemplo siguiente no es la excepción:

<p align="center">
  <img src="https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Mantencion/Picture6.png?raw=true">
</p>

Si buscamos guardar todo de forma exitosa, en el `commit -m` no es necesario siempre poner el mismo caso para subir los archivos, de todas maneras para saber más respecto a esto, se deja un enlace a un tutorial que explica de mejor manera lo que hay que hacer para subir archivos a un repositorio: [Subida a GitHub archivos locales](https://rogerdudler.github.io/git-guide/index.es.html).
Finalmente, si se guardaron las cosas bien nos mostrará como la siguiente imagen:

<p align="center">
  <img src="https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Mantencion/Picture7.png?raw=true">
</p>

## 5. Cómo ingresar una imagen para que se vea reflejada en el taller
Para ingresar una nueva imagen y que esta se vea reflejada en el taller usaremos los datos que indexamos en el **manual de operación** ya preparados con anterioridad, como ejemplo, para esto veremos en primera instancia donde esta ubicado el taller con la la siguiente imagen:

<p align="center">
  <img src="https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Mantencion/Picture7.jpg?raw=true">
</p>

Al ver que tenemos la imagen no disponible lo que haremos con será subir directamente al GitHub, una imagen llamada _golf.jpg_, la siguiente imagen, lo representa:

<p align="center">
  <img src="https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Mantencion/Picture8.jpg?raw=true">
</p>

Ahora debemos subir al repositorio de TITEC1-APIREST la imagen correspondiente, la cual es este de aca: [Repositorio REST API](https://github.com/DarkHandler/TITEC1-APIREST), luego debemos dirigirnos a la carpeta img, la cual se en encuentra en la siguiente ruta:

<p align="center">
  <img src="https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Mantencion/Picture9.png?raw=true">
</p>

En el botón que dice add file debemos hacer click y clickear en `Upload Files`, en la imagen a continuación, debería quedarnos lo siguiente:

<p align="center">
  <img src="https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Mantencion/Picture10.png?raw=true">
</p>

Debemos seleccionar en “choose your files” y seleccionar la imagen de “golf.jpg” que descargamos, aquí será subida directamente a GitHub, cuando estemos listos clickeamos “Commit changes”, como se ve en la imagen, quedará unificada a la RESTAPI:

<p align="center">
  <img src="https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Mantencion/Picture11.png?raw=true">
</p>

Por último debemos realizar con el comando `git pull` visto en la primera sección de este manual, y finalmente quedaría visible:

<p align="center">
  <img src="https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Mantencion/Picture12.png?raw=true">
</p>

## 6. Cómo monitorear rápidamente los cambios
Docker integrado con Jenkins no permite hacer respaldos de la imagen, por lo que se deberá implementar de nuevo como se vió en la **sección de preparación del ambiente**, sin embargo, si estamos integrando el proyecto y no queremos verlo cada 15 minutos, podemos hacer click en _“Construir ahora”_, y ver los cambios realizados si es que los hay:
<p align="center">
  <img src="https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Mantencion/Imagen13.png?raw=true">
</p>

<p align="center">
  <img src="https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Mantencion/Imagen14.png?raw=true">
</p>