![](https://github.com/paulasm13/LTAW-Practicas/blob/main/P2/Wiki/main.png)


# Índice de contenidos
* [Manual de usuario](#Manual-de-usuario)
* [Funcionamiento](#Funcionamiento)
* [Documentación técnica](#Documentación-técnica)
* [Mejoras](#Mejoras)


# Manual de usuario
Lo primero que tenemos que hacer, es revisar que tenemos **Node** instalado en nuestro dispositivo. Tras esto, nos descargamos todos los archivos de nuestro [repositorio](https://github.com/paulasm13/LTAW-Practicas/tree/main/P2).<br>
Por último, abrimos un terminal en la carpeta donde hemos descargado el repositorio y ejecutamos el comando _node tienda.js_. Para conectarnos al servidor, utilizamos la URL [http://localhost:9000/](http://localhost:9000/) y ya podemos utilizar nuestra tienda.


# Funcionamiento
Esta práctica consiste en implementar la tienda on-line que hemos creado en la práctica 1, es decir, vamos a perfeccionarla. <br>
Cada producto tiene su propia página donde aparece toda su información, y mantiene el menú de la página principal. La información de los productos, se extrae de la base de datos _(JSON)_ y se visualiza en una página estática _(.html)_.

## Back-End
* **Usuarios / Login**

En la tienda debe de haber dos usuarios previamente registrados: **root** y **user1**. La primera vez que te conectes a la tienda te mostrará su página principal, y podrás navegar por ella, pero no podrás realizar ningún pedido sin registrarte.<br>
Para iniciar sesión, deberás de hacer click en la opción _Iniciar sesión_. En caso de que tu nombre de usuario ya esté registrado, iniciarás sesión. En caso contrario, te redirige a la página principal para que se repita el proceso.<br>
Una vez que hayas iniciado sesión, la sesión se mantendrá iniciada debido a que tu _usuario_ se ha guardado en las **Cookies**, y tu nombre de usuario aparecerá siempre en la página html en vez de el mensaje de _'Iniciar sesión'_.

![](https://github.com/paulasm13/LTAW-Practicas/blob/main/P2/Wiki/registrado.png)

![](https://github.com/paulasm13/LTAW-Practicas/blob/main/P2/Wiki/cookie.png)

* **Procesamiento de la compra (incompleto)**

Se implementará un carrito de la compra donde se irán añadiendo los productos. Una vez que el usuario haya llenado el carrito, podrá hacer click en una opción para **finalizar la compra**. En este momento, la tienda te pedirá los **datos** necesarios para realizar la compra, y una vez introducidos, la tienda confirmará el pedido y se almacenará en una **base de datos**.

* **Búsqueda con autocompletado (incompleto)**

La página principal debe de ofrecer la opción de buscar un producto mediante una **caja de búsqueda**. Al escribir 3 o más caracteres, aparecerá un **menú desplegable** con las posibles opciones.<br>
Esto se implementa con lo que conocemos como **peticiones AJAX**.


## Front- End
La tienda tiene una página principal, donde se muestran los 6 productos disponibles, un producto correspondiente a cada sección. <br>
Al igual que en la práctica 1, en esta práctica he utilizado la libreria **'Bootstrap'** para diseñar los contenedores.


# Documentación técnica
* **tienda.json.** En este archivo se encuentra la base de datos, donde podemos ver que usuarios están registrados, todos los productos de la tienda con sus características, y los pedidos realizados.
* **tienda.js.** En este archivo se encuentra el programa principal de **JavaScript**, se corresponde con el servidor.
* **.....html.** Todos los archivos con la extensión _'.html'_ se corresponden con páginas estáticas. Pueden ser las que se corresponden con cada producto, la principal, la de error, o las páginas en respuesta al formulario para iniciar sesión.

También tenemos el estilo marcado por _'style.css'_, siguiendo el mismo formato que en la práctica anterior. Todas las imágenes utilizadas se han organizado en el directorio **Fotos**.

