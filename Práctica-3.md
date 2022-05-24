![](https://github.com/paulasm13/LTAW-Practicas/blob/main/P3/Wiki/P3_1.png)


# Índice de contenidos
* [Manual de usuario](#Manual-de-usuario)
* [Funcionamiento](#Funcionamiento)
* [Documentación técnica](#Documentación-técnica)
* [Mejoras](#Mejoras)


# Manual de usuario
En esta práctica, hemos implementado lo aprendido respecto a **WebSockets** para crear una _aplicación Web de Chat_. La función de **WebSockets** nos proporciona un canal de comunicación bidireccional y full-duplex entre cliente y servidor. Puedes obtener más información acerca de esto en el siguiente [enlace](https://github.com/myTeachingURJC/2021-2022-LTAW/wiki/S9:-Websockets#utilidad-wscat).<br><br>
La aplicación web consiste en un programa servidor hecho en _node.js_, al que se conectan los clientes desde los navegadores. 
Cada vez que un usuario se conecte al chat, recibirá un mensaje de bienvenida. Además, al resto de usuarios del chat, les llegará un mensaje notificando que un nuevo usuario se ha conectado, indicando su _id_. Esto también sucederá en el caso de que algún usuario decida abandonar el chat.<br>
Cuando el usuario comience a enviar mensajes, éstos serán recibidos por todos los usuarios. Pero existen unos comandos especiales, donde solo recibirán respuesta aquellos que usuarios que los emitan:
* **/help**. Mostrará los únicos comandos con validez.
* **/list**. Informa sobre el número de usuarios conectados al chat.
* **/hello**. El servidor envía un saludo al cliente.
* **/date**. Proporciona la fecha.

En caso de no introducir un comando incluido en **/help**, no se dará por válido y se tendrá que volver a introducir.


# Funcionamiento
Inicialmente un usuario se conecta al chat, y posteriormente lo hace el usuario **'jqLpVK1vPrAEBUxsAAAD'**, por lo que se notifica su entrada mediante un mensaje al resto de usuarios.<br>
Después, empiezan a intercambiar mensajes, hasta que finalmente el usuario **'jqLpVK1vPrAEBUxsAAAD'** abandona el chat, y se vuelve a notificar la salida del chat utilizando el nick del usuario correspondiente.

![](https://github.com/paulasm13/LTAW-Practicas/blob/main/P3/Wiki/P3_2.2.png)

En esta imagen, se puede visualizar la comprobación de los comandos, según lo que se indica en el [manual de usuario](#Manual-de-usuario).

![](https://github.com/paulasm13/LTAW-Practicas/blob/main/P3/Wiki/P3_3.png)


# Documentación técnica
En cuanto al repositorio, he implementado el servidor en el archivo **'chat-server.js'**, y en la carpeta **Public** se encuentra todo lo correspondiente al cliente.<br>

Antes de ejecutar mediante _'node chat-server.js'_ la aplicación web, debemos de instalar los módulos correspondientes para que la aplicación funcione correctamente:
* **npm i express**
* **npm i socket.io**
* **npm i colors**

El módulo **npm i colors** se utiliza para proporcionar colores a la fuente del terminal, y así poder distinguir los distintos momentos propios del desarrollo de la aplicación.

![](https://github.com/paulasm13/LTAW-Practicas/blob/main/P3/Wiki/terminal.png)

En el navegador, mediante la URL [http://localhost:8080/chat.html](http://localhost:8080/chat.html) lanzamos tantos clientes como queramos, para poder chatear entre sí.


# Mejoras
* Reproducción de sonidos cuando se envía un mensaje, ya sea mediante entrada de teclado o de botón. Esto se hace mediante la función **audio.play()**.
* Se identifica a cada usuario con un _nickname_ aleatorio. Esto lo implemento para informar de la entrada o salida del chat de cada usuario, entre otras cosas.
