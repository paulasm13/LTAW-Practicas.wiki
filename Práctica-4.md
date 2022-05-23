![](https://github.com/paulasm13/LTAW-Practicas/blob/main/P4/Wiki/P4.png)

# Índice de contenidos
* [Descripción](#Descripción)
* [Datos técnicos](#Datos-técnicos)
* [Mejoras](#Mejoras)

# Descripción
En esta práctica hemos implementado la funcionalidad de **Electron** a nuestra aplicación Web de Chat.<br>
Como resultado, obtenemos una aplicación con una _interfaz gráfica_ donde se muestra información acerca del sistema donde se está ejecutando el chat, información sobre el número de usuarios conectados y sobre los mensajes recibidos, un botón de pruebas para comprobar el funcionamiento del chat, y además, incluye la URL y el código QR que nos da acceso al chat.

# Datos técnicos
En cuanto al contenido del repositorio, en el directorio **'Public'** tengo los archivos que manejan el propio chat. En el directorio _'P4'_, encontraremos dos archivos de tipo **'.json'** que se corresponden con los módulos que hemos incorporado. También encontramos dos ficheros **'index'** y un fichero de tipo **'.css'**, que se corresponden con la aplicación de Electron.<br>
Por último, encontramos el archivo **'chat-server.js'**, que se corresponde con el programa principal.<br>

Una vez descargado el repositorio, debemos de instalar todos los módulos correspondientes para que la aplicación funcione correctamente.
Esto podemos hacerlo mediante el comando _npm install_, o instalando cada modulo uno por uno:
* **npm i websocket**
* **npm i express**
* **npm i socket.io**
* **npm i ip**
* **npm i process**
* **npm i electron**
* **npm i qrcoder**
* **npm i qrcoder-terminal**
* **npm i electron-builder**

Una vez que tengamos los módulos instalados, mediante el comando **npm start** ponemos en funcionamiento nuestra aplicación.
Para conectarnos al chat, y poder interactuar con la aplicación, podemos hacerlo con esta URL [http://localhost:8080/chat.html](http://localhost:8080/chat.html) o con la que nos proporciona el código QR.<br>

En caso de introducir el comando **npm run dist**, tendríamos como resultado el empaquetado de nuestra aplicación. Esto podemos obtenerlo porque hemos utilizado el módulo **npm i electron-builder**. <br>Sin embargo, no he logrado conseguirlo de manera correcta, así que finalmente no lo he implementado. En caso de haber obtenido un buen resultado, habríamos conseguido obtener nuestro archivo ejecutable para utilizar nuestra aplicación en cualquier dispositivo.


# Mejoras
* Reproducción de sonidos cuando se envía un mensaje, ya sea mediante entrada de teclado o de botón. Esto se hace mediante la función **audio.play()**.
* Se ha creado un código QR que nos redirecciona a la página web del Chat. Podemos visualizarlo en el apartado de _'Dirección IP'_.
* Se ha incluido información adicional: _arquitectura, plataforma y directorio_.
