## PORTADA 
![](https://github.com/yolandalillo/2020-2021-LTAW-Practicas/blob/main/P0/wiki/portada4.PNG)

## ÍNDICES DE CONTENIDO

* [Manual de usuario](#manual-de-usuario)
* [Documentación técnica](#documentaciÓn-tÉcnica)

## MANUAL DE USUARIO

¡Bienvenidos a mi SERVER CHAT! Para poner en funcionamiento esta práctica debemos:

* Descargar todo los archivos y carpetas que vemos en la captura a excepción de S10 que son ejercicios de clase.
![](https://github.com/yolandalillo/2020-2021-LTAW-Practicas/blob/main/P0/wiki/p4img1.PNG)

* Instalar todas las dependencias, ejecutando los siguientes comandos en el terminal y en el mismo repo que tengamos los archivos
  *  `npm i websocket`
  *  `npm i socket.io`
  *  `npm i express`
  *  `npm i electron`
  *  `npm i ip`
  *  `npm i process`

* Abrir un terminal localizado en la dirección donde tenemos la carpeta con los archivos de la aplicación, y ejecutamos la instrucción:
  *  `npm start`

![](https://github.com/yolandalillo/2020-2021-LTAW-Practicas/blob/main/P0/wiki/p4img2.PNG)

* Se inicia el servidor y se nos abrirá la aplicación ELECTRON donde veremos información relevante, usuarios conectados, mensaje de prueba y mensajes mandados.
![](https://github.com/yolandalillo/2020-2021-LTAW-Practicas/blob/main/P0/wiki/p4img3.PNG)

* Abrir un navegador como puede ser Firefox, e introduce la dirección IP de localhost (127.0.0.1) o directamente localhost y el puerto donde escucha el servidor (8080). Realizar este paso tanta veces como usuarios quieras en el chat.
![](https://github.com/yolandalillo/2020-2021-LTAW-Practicas/blob/main/P0/wiki/p4img4.PNG)

* Y....¡Ya puedes utilizar mi CHAT SERVER!

* MEJORAS: Se obtiene más información del sistema

## DOCUMENTACIÓN TÉCNICA
* **Front-end**

Dentro de está práctica tenemos:
  *  Una carpeta **node_modules**, donde están los módulos instalados en `node`.
  *  Una carpeta **public**, donde están los archivos de la P3 necesarios para esta práctica, lo que consideramos cliente (`chat-client.js`, `chat.html`, `chat.css` y el icono).
  *  Los ficheros **`package.json`** y **`package-lock.json`**, donde están las dependencias del programa.
  *  Fichero **`main.js`**, archivo JS que es el programa principal de la web más conocido como el servidor.
  *  Fichero **`index.js`**, archivo JS donde se realiza el proceso de renderizado (interfaz gráfica).
  *  Fichero **`index.html`**, archivo HTML donde se realiza el proceso de renderizado (interfaz gráfica).
  *  Fichero **`style.css`**, archivo CSS donde se realiza el proceso de renderizado (interfaz gráfica).

* **Back-end**

Pasamos a explicar más detenidamente cada uno de los archivos que tenemos.

  *  MAIN.JS

Una parte de este fichero es similar al `chat-server.js` de la práctica 3, explicamos lo nuevo:
    ---> Variable para acceder a la ventana principal.

    ---> Definir el nuevo punto de entrada principal de mi aplicación web, que está dentro de la carpeta public.

    ---> Renderizar los mensajes y usuarios que ya teníamos de la practica anterior.

    ---> Función de inicio de elctron donde creamos su ventana principal, se deja el menú y se da acceso al sistema. Por último, cargamos la interfaz gráfica de HTML.

    ---> Esperar a recibir los mensajes de botón apretado (Test) del proceso de renderizado. Al recibirlos se escribe una cadena en la consola.

    ---> Lanzar el servidor HTTP

  *  INDEX.JS

    ---> Declaración de los elementos de la interfaz.
    ---> Acceso a la API de node para obtener la información.
    ---> Inicialización del contador.
    ---> Botón
    ---> Recibir IP
    ---> Recibir mensajes
    ---> Recibir número de usuarios

  *  INDEX.HTML

    ---> Encontramos la cabecera HEAD donde está la compatiblidad, el formato de texto, códigos de seguridad así como el link con su hoja de estilo, el fichero JAVASCRIPT correspondiente al cliente y el título de la página.
    ---> Encontramos el cuerpo BODY que está dividida en dos. La parte derecha donde está la información del sistema (Versión de node, chrome y electron, directorio, arquitecutura, plataforma, usuarios conectados, IP). La parte izquierda, donde está el botón para enviar mensaje de prueba y el display para visualizar los mensajes del chat.

  *  STYLE.CSS

    ---> Hoja de estilo de la página principal

Para ver información sobre los archivos de la wiki ir a [Práctica 3](https://github.com/yolandalillo/2020-2021-LTAW-Practicas/wiki/Pr%C3%A1ctica-3#documentaci%C3%93n-t%C3%89cnica)

### LICENCIA
![](https://github.com/yolandalillo/2020-2021-LTAW-Practicas/blob/main/P0/wiki/descarga.png)

Práctica creada por Yolanda Lillo Mata