## PORTADA 
![](https://github.com/yolandalillo/2020-2021-LTAW-Practicas/blob/main/P0/wiki/portada2.PNG)

## ÍNDICES DE CONTENIDO

* [Manual de usuario](#manual-de-usuario)
* [Documentación técnica](#documentaciÓn-tÉcnica)

## MANUAL DE USUARIO
Para poner en funcionamiento esta práctica debemos:
* En primer lugar, descargar todos los archivos necesarios para poner la página en funcionamiento así como la carpeta de imágenes.
![](https://github.com/yolandalillo/2020-2021-LTAW-Practicas/blob/main/P0/wiki/p2img1.PNG)
* Después abrimos el terminal y ponemos el siguiente comando:
`node tienda.js`
* A continuación abrimos un navegador, lo más recomendable es abrir Firefox e introducimos la dirección IP de localhost (127.0.0.1) y el puerto donde escucha el servidor (8080).
* Para registrarte correctamente y ver su funcionamiento utiliza el usuario root o yolima

Ahora ya puedes navegar por nuestra floristería y realizar tus compras.

## DOCUMENTACIÓN TÉCNICA

Sistema operativo usado: Windows 10, Ubuntu o Mac

Programas: Visual Studio Code, Navegador Firefox, Nodejs

* Front-end

Observamos una página principal en la que podemos ver:

1. La barra de búsqueda de artículos.
2. 4 artículos, con sus características además de su respectivo carrito y formulario.
3. Acceso al login, para poder realizar el pedido.
4. Así como el logo e imágenes y más diseño aunque no este del todo bonito y pueda producir algo de TOC a las personas muy sensibles.
  
* Back-end

Se lleva a cabo la programación de un servidor web utilizando `nodejs` para así tener nuevas características en nuestra tienda con respecto a la anterior (práctica 1). En esta práctica se van añadir mecanismos para permitir una interación entre cliente y servidor.Las páginas que nos devuelve el servidor son dinámicas, y contendrán información generada al vuelo. Además nuestra incluye registro de usuarios, carrito de la compra, búsqueda con autocompletado y el procesamiento de la compra.

A continuación, vemos como se ha ido haciendo el servidor principal `tienda.js`:

1. Importamos los módulos.
2. Indicamos el puerto que vamos a utilizar, en este caso, 8080.
3. Declaramos todas las constantes que vamos a usar (tipo mime, archivos HTML...)
4. Creamos la listas variables con los datos de clientes registrados y productos disponibles,
5. Creamos una función para procesar una cookie correspondiente a un usuario registrado.
6. Creamos una función para procesar una cookie correspondiente al carrito.
7. Creamos una función para obtener la lista de artículos añadidos al carrito, procesando la cookie correspondiente.
8. Creamos del servidor (procesamos URL, obtenemos recurso, declaramos los casos para los distintos procesos…)
9. Se activa el servidor en el puerto 8080.


### LICENCIA
![](https://github.com/yolandalillo/2020-2021-LTAW-Practicas/blob/main/P0/wiki/descarga.png)

Práctica creada por Yolanda Lillo Mata
