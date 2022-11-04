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

## 4.Cómo respaldar algún cambio hecho en la Rest API  en producción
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
