# Introducción
El presente manual de operación tiene como fin explicar al usuario que debe realizar operaciones a nivel de administrador en el servidor, al nivel de entendimiento básico sobre las tareas que existen, entre estas están, como realizar indexaciones de información a la base de datos, como cambiar cosas en la base de datos, como iniciar el servidor, entre otras. También se tiene en cuenta que el usuario de operación ya realizó los pasos para montar el servidor de manera correcta y clara y este podrá trabajar con las operaciones básicas desde conectarse hasta cambios grandes en MySQL.

## 1. Cómo conectarse al servidor
El primer paso sobre este manual de usuario es saber como conectarse al servidor, para esto debemos ingresar directamente al servidor usando nuestras credenciales, teniendo activado con EDU VPN la conexión a la universidad, en nuestro caso usaremos las credenciales obtenidas por el grupo 1, las cuales se pueden ver en la siguiente forma:

<p align="center">
  <img src="https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Operacion/Imagen1.png?raw=true">
</p>

<p align="center">
  <img src="https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Operacion/Imagen2.png?raw=true">
</p>

Esto se puede hacer con los comandos:

`ssh [username]@[ip_servidor]`

`Password: [pass]`

Donde `[username]` es el usuario que nos dieron, según la credencial a la que estemos ingresando y `[pass]` es la contraseña.

## 2. Cómo conectarse a la base de datos
Una vez dentro del servidor, podemos iniciar sesión en la base de datos usando el siguiente comando:

`mysql -u [username] -p`

`Password: [pass]`

Donde `[username]` es el usuario que nos dieron, según la credencial a la que estemos ingresando y `[pass]` es la contraseña. Esto se ve reflejado en la siguiente imagen:

![conexión a base de datos MySQL](https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Operacion/Imagen3.png?raw=true)

## 3. Cómo usar la base de datos y ver las tablas existentes
Una vez dentro de la base de datos debemos usar los siguientes comandos para pensar y realizar algunas operaciones básicas del servicio de MySQL

`Use database bdgrupo1_v2`

`show tables;`

También tenemos el ejemplo en la siguiente imagen:

![Ingreso a base de datos y vista tablas](https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Operacion/Imagen4.png?raw=true)

## 4. Cómo seleccionar algunas cosas en la base de datos
En la base de datos podemos realizar muchas operaciones para seleccionar algunas cosas que queremos ver en el aplicativo, por lo que veremos algunos ejemplos básicos con el comando `SELECT`, en el caso de querer usarlo:

![Uso de comando SELECT en la base de datos MySQL](https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Operacion/Imagen5.png?raw=true)

Si se quiere ver más formas de usar el comando `SELECT`, podemos ver esta página: [Mayores usos de comando SELECT](https://hazloexpress.com/sentencia-select/#:~:text=Descripci%C3%B3n,campos%20queremos%20incluir%20y%20excluir.).

## 5. Cómo hacer actualizaciones en la base de datos
También en la base de datos podemos realizar actualizaciones de algunos datos, para esto se recomienda usar primero el comando:

`DESCRIBE[Table];`

Donde `[Table]` es la tabla asociada a la que queremos ver los atributos, y luego de esto, podemos usar el comando `UPDATE` como se ven en los siguientes ejemplos:

![Uso de comando UPDATE en la base de datos MySQL](https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Operacion/Imagen6.png?raw=true)

Si deseamos conocer mayor información sobre el comando `UPDATE`, podemos visitar esta página: [Comando UPDATE ejemplos](https://www.anerbarrena.com/mysql-update-5183/).

## 6. Cómo borrar datos en la base de datos
En caso de tener que eliminar uno o más datos, se usa el comando `DELETE` el cual permite eliminar datos que cumplan con una condición en particular. En las siguiente imagen hay ejemplos de este proceso:

![Uso del comando DELETE en la base de datos MySQL](https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Operacion/Imagen8.png?raw=true)

Si deseamos conocer mayor información sobre el comando `DELETE`, podemos visitar esta página: [Comando delete: ejemplos de uso](https://www.anerbarrena.com/mysql-delete-5148/).

## 7. Cómo hacer indexaciones en la base de datos
Para realizar indexaciones en la base de datos debemos usar el comando INSERT, según lo que necesitemos indexar, podrían pedirnos ingresar más talleres a la base de datos, por lo que tenemos que ingresar datos como en el ejemplo siguiente:

![Indexación de datos del taller en MySQL](https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Operacion/Imagen16.png?raw=true)

Siempre debe existir una persona en la tabla persona, para hacer indexaciones vista en la imagen anterior, También debemos ingresar horarios:

![Indexación de horarios del taller en MySQL](https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Operacion/Imagen9.png?raw=true)

En otro caso, si deseamos ingresar imágenes en la base de datos debemos poner el nombre de la imagen en la base de datos, como se muestra en la próxima imagen:

![Indexación de dirección multimedia del taller en MySQL](https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Operacion/Imagen10.png?raw=true)

Finalmente si buscamos ingresar una imagen podemos verla en la sección del **“Manual de usuarios de mantención”**, en la sección sobre **“¿Cómo ingresar una imagen para que se vea reflejada en el taller?”**

## 8. Cómo salir de la base de datos
Una vez realizados todos los procedimientos dentro de la base de datos, para salir de esta se utiliza el comando `exit` la cual finaliza la sesión de MySQL y regresa al servidor. En la siguiente imagen, se aprecia este proceso:

![Salida de base de datos MySQL](https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Operacion/Imagen11.png?raw=true)

## 9. Cómo iniciar el servicio de la REST-API
Para iniciar el servicio de la REST-API, es necesario entrar a la carpeta SERVER/src y ejecutar el servicio. Para ello se usan los comandos:

`cd SERVER/`

`cd src/`

`npm run dev`

Este proceso se aprecia de mejor manera en la imagen siguiente:

![Ingreso a la carpeta src e incio del servidor](https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Operacion/Imagen12.png?raw=true)

## 10. Tengo problemas con la conexión del servidor, ¿Cómo puedo apagar el servicio, en este caso, si estamos cambiando cosas en modo desarrollo?
En un caso de que se nos caiga la conexión al servidor y estemos cambiando cosas en modo desarrollo podemos usar el comando `top` en el servidor de _CentOS 7_, para buscar el archivo:

![comando top en CentOS 7](https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Operacion/Imagen13.png?raw=true)

Si nuestro servicio no aparece podemos buscar apretando la `u` y poniendo el `user` en el cual estamos ingresados como en la siguiente imagen:

![tecla u con el usuario que buscamos](https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Operacion/Imagen14.png?raw=true)

Para concluir esto, debemos ver el servicio que diga `Node`, o `npm run dev`, y poner la `k` seguido del `PID`, que es la `id` del proceso al cual debemos eliminar como en la imagen:

![tecla k para realizar el kill del PID correspondiente](https://github.com/MauricioDeJuanPalavecino/ManualesUsuarioTITEC2/blob/main/Imagenes%20Manual%20de%20Operacion/Imagen15.png?raw=true)

Si todo sale correctamente podemos correr el comando `npm run dev` como se vio en la subsección anterior y si el paso es correcto sabremos podremos seguir trabajando sin problemas. También para salir solo debemos presionar la q de nuestro teclado y saldremos a la consola normalmente.
