![](https://github.com/paulasm13/LTAW-Practicas/blob/main/P1/Wiki/P1.png)


# Índice de contenidos
* [Manual de usuario](#Manual-de-usuario)
* [Funcionamiento](#Funcionamiento)
* [Mejoras](#Mejoras)


# Manual de usuario
En esta práctica, he creado una tienda de libros on-line, desarrollando tanto el servidor web **(back-end)** como la presentación al usuario **(front-end)**.

## Back-end
En esta parte de la práctica, he utilizado **nodejs**. También he utilizado los módulos **http**, **fs** y **url**, que se corresponden con módulos de Node que se importan con la orden _'require()'_.<br>
He implementado el servidor en el archivo **tienda.js**, y permanece a la escucha en el **puerto 9090**.


## Front-end
La tienda principal se encuentra en **main.html**, mejorada con el archivo **style.css**.<br> 
Cada producto, libro en este caso, tiene su propia página html. Lo mismo pasa con cada sección.


# Funcionamiento
El cliente pide conectarse al puerto **9090** donde se conecta a **main.html**. Desde aquí, puede navegar por diferentes secciones, y dentro de cada sección puede ver las características de un libro.<br>

![](https://github.com/paulasm13/LTAW-Practicas/blob/main/P1/Wiki/P1_2.png)

![](https://github.com/paulasm13/LTAW-Practicas/blob/main/P1/Wiki/P1_3.png)

El servidor servirá los recursos pedidos, siempre que sean correctos. En caso de solicitarse algún recurso no disponible, se generará una página de error.

# Mejoras
* He añadido un total de 6 productos, y varias secciones, para que la página sea un poco más interactiva. Hay 1 producto por sección habilitado para ver sus características.
