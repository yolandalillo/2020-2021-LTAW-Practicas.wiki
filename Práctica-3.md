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
     ---> node chat-server.js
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



## DOCUMENTACIÓN TÉCNICA
