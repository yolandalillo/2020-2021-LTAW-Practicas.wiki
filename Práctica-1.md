## PORTADA 
![](https://github.com/yolandalillo/2020-2021-LTAW-Practicas/blob/main/P0/wiki/portada1.PNG)

## ÍNDICES DE CONTENIDO

* [Manual de usuario](#manual-de-usuario)
* [Documentación técnica](#documentaciÓn-tÉcnica)

## MANUAL DE USUARIO

¡Bienvenidos a la floristería tierra viva!

Para poner en funcionamiento esta práctica debemos:
* En primer lugar, descargar todos los archivos necesarios para poner la página en funcionamiento, así como la carpeta de imágenes.
![](https://github.com/yolandalillo/2020-2021-LTAW-Practicas/blob/main/P0/wiki/captura11.PNG)
* Después abrimos el terminal y ponemos el siguiente comando
![](https://github.com/yolandalillo/2020-2021-LTAW-Practicas/blob/main/P0/wiki/terminal.PNG)
* De este modo, iniciaremos el servidor de nuestra página web.
* A continuación abrimos un navegador, lo más recomendable es abrir Firefox e introducimos la dirección IP de localhost (127.0.0.1) y el puerto donde escucha el servidor (8080).
* Ahora ya podemos navegar por nuestra página web y por cada uno de sus apartados.
![](https://github.com/yolandalillo/2020-2021-LTAW-Practicas/blob/main/P0/wiki/inicio.PNG)


* Podemos elegir entre 4 tipos de productos:
  1. Flores
![](https://github.com/yolandalillo/2020-2021-LTAW-Practicas/blob/main/P0/wiki/flores.PNG)
  2. Ramos
![](https://github.com/yolandalillo/2020-2021-LTAW-Practicas/blob/main/P0/wiki/ramos.PNG)
  3. Plantas
![](https://github.com/yolandalillo/2020-2021-LTAW-Practicas/blob/main/P0/wiki/plantas.PNG)
  4. Regalos
![](https://github.com/yolandalillo/2020-2021-LTAW-Practicas/blob/main/P0/wiki/regalo.PNG)

* También se puede obtener más información sobre nuestra tienda y el contacto.
* Por cierto, tranquilitos que el carrito todavía no funciona, estamos en proceso.

## DOCUMENTACIÓN TÉCNICA

Sistema operativo usado: Windows 10, Ubuntu o Mac
Programas: Visual Studio Code, Navegador Firefox, Nodejs

* Front-end

Debemos recordar que el front-end consiste en la conversión de datos en una interfaz gráfica para que el usuario pueda ver e interactuar con la información de forma digital usando HTML, CSS y JavaScript

Nuestra página principal (tienda.html), tiene su propia hoja de estilo. En la página principal donde podemos ver:
   1. En su cabecera: Tipo de texto (UTF-8),link a las hojas de estilo de css del resto de productos, el icono de la página, el título de la página....
   2. En su cuerpo: Barra de inicio, carrito, contacto, más sobre nosotros, también podemos ver cada uno de los documentos html que hemos utilizado en los que cada uno de ellos tiene su propio archivo css, también tenemos el logo y cada una de las imágenes de los productos.
      
* Back-end

Debemos recordar que el back-end es la parte o rama del desarrollo web encargada de que toda la lógica de una página funcione. Consiste en el conjunto de acciones que pasan dentro de una web, pero que no podemos ver. Un ejemplo de esto es la comunicación con el servidor.

En nuestra tienda solo tenemos un archivo JavaScript en el que encontramos:
   1. Importación de los módulos que se utilizan.
   2. Indicamos el puerto que vamos a utilizar, en este caso, 8080.
   3. Mensaje de arranque de servidor.
   4. Creación del servidor.
   5. Activamos el servidor, así escuchará en el puerto que le hemos definido.
   6. Mensaje de inicio del servicio.

### LICENCIA
![](https://github.com/yolandalillo/2020-2021-LTAW-Practicas/blob/main/P0/wiki/descarga.png)

Práctica creada por Yolanda Lillo Mata
