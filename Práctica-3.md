## PORTADA 
![](https://github.com/yolandalillo/2020-2021-LTAW-Practicas/blob/main/P0/wiki/portada3.PNG)

## ÍNDICES DE CONTENIDO

* [Manual de usuario](#manual-de-usuario)
* [Documentación técnica](#documentaciÓn-tÉcnica)

## MANUAL DE USUARIO
¡Bienvenidos a mi Chat Web!
Para poner en funcionamiento esta práctica debemos:
* En primer lugar, hay que instalar express y WebSocket utilizando para ello los siguientes comandos:
  *  ---> npm install express
  *  ---> npm install socket.io

Estos comando son necesarios para poder tener una comunicación entre cliente y servidor.

* En segundo lugar, descargamos todos lo archivos necesarios que vemos en la carpeta.
* En tercer lugar, abrimos un navegador y ejecutamos:
  *  ---> node chat-server.js
![](https://github.com/yolandalillo/2020-2021-LTAW-Practicas/blob/main/P0/wiki/p3img3.PNG)

* En cuarto lugar, abrimos Firefox e introducimos la dirección IP de localhost (127.0.0.1) o directamente localhost y el puerto donde escucha el servidor (8080).

* Una vez, tenemos esto ya podríamos inicial la conversación.
![](https://github.com/yolandalillo/2020-2021-LTAW-Practicas/blob/main/P0/wiki/p3img1.PNG)

* Para conectar más usuarios, volvemos a repetir el paso cuatro en otra pestaña del navegador. 
* Cuando conectamos un nuevo usuario, este recibe un mensaje de bienvenida al chat y también sabe que número de usuario es.
* El servidor, o usuario interpreta los siguientes comandos:
  *  /help: Devuelve la lista con todos los comandos soportados
  *  /list: Devuelve número de usuarios conectados
  *  /hello: Devuelve el saludo del servidor
  *  /date: Devuelve la fecha y la hora
![](https://github.com/yolandalillo/2020-2021-LTAW-Practicas/blob/main/P0/wiki/p3img2.PNG)

Estos datos solo los recibirá el usuario que lo solicite.

Ya podréis disfrutar de una conversación amigable.

Por cierto, dentro de poco intentaremos tener alguna mejora.

## DOCUMENTACIÓN TÉCNICA

Sistema operativo usado: Windows 10, Ubuntu o Mac
Programas: Visual Studio Code, Navegador Firefox, Nodejs

* Front-end

Nuestra página principal `chat.html`, tiene su propia hoja de estilo `chat.css`. En la página principal donde podemos ver:
   1. En su cabecera: Tipo de texto, título, icono, biblioteca socket.io, cliente que usa los socket.io.
   2. En su cuerpo: Título de chat, display, botón de enviar, pie de página.

* Back-end

En este chat tenemos dos archivos JavaScript, uno para el servidor y otro para el cliente. ¿Qué hace cada uno de ellos?
* Cliente
   1. Obtenemos los elementos del DOM
   2. Creamos un websocket
   3. Recibimos mensaje 'hello', mostramos en consola y display
   4. Si recibimos mensaje añadimos al display
   5. Si recibimos comando lo mostramos en display
   6. Cuando pulsamos el botón para enviar el mensaje, diferenciamos si lo que se envía es un comando o un mensaje o no se envía nada. 
* Servidor
   1. Cargamos las dependencias 
   2. Creamos una nueva app web
   3. Creamos el servidor
   4. Creamos un contador para almacenar el número de usuarios
   5. Seleccionamos el puerto en el que va a ser lanzado el servidor
   6. Creamos una función para mostrar fecha y hora que usaremos más adelante.
   7. Lanzamos el servidor 
   8. Definimos los puntos de entrada de la web
   9. Coordinamos la comunicación por websocket donde vemos como se conecta un nuevo usuario y se le da la bienvenida, se envían mensajes al resto de clientes, se edita la salida para cada uno de los comandos efectuados, aviso en terminal de conexión o desconexión del usuario.

## LICENCIA
![](https://github.com/yolandalillo/2020-2021-LTAW-Practicas/blob/main/P0/wiki/descarga.png)

Práctica creada por Yolanda Lillo Mata
  
