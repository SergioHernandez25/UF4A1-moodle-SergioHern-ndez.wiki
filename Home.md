<H1 align="center"> Bienvenidos a la wiki de instalación de moodle </H1>

Requisitos previos para la instalación de moodle.

Antes de todo los programas necesarios, que podéis verlo en mi anterior wiki, que hice sobre el XAMPP y el wordpress local en el siguiente enlace: 

https://github.com/SergioHernandez25/UF3A4-wordpress/wiki

En este caso necesitaremos también tener instalado el XAMPP y que nuestra maquina cumpla con los siguiente requisitos.

> 1. Espacio en el disco duro mínimo de 200 MB y una vez instalado como y tamaño máximo ocupara aproximadamente 5 Gb.
> 1. Para el procesador 1 Ghz mínimos y 2 Ghz de recomendado de doble núcleo o más.
> 1. Para la memoria ram 512 MB mínimo, 1 Gb para recomendado y para un gran servidor 8 Gb.

Ahora empezamos con la instalación del moodle:

Primero de todo vamos a la pagina oficial del moodle y descargamos la ultima versión disponible en este caso uso la  3.0.1. 

![Descarga](https://github.com/SergioHernandez25/UF4A1-moodle-SergioHern-ndez/blob/main/pagina%20descarga%20version%203.10.1.PNG)

Una vez descargado se nos guardara un winrar en este caso en la carpeta de descargas.

![Winrar](https://github.com/SergioHernandez25/UF4A1-moodle-SergioHern-ndez/blob/main/moodle%203.10.1.PNG)

Y este winrar lo extraeremos en la carpeta donde tenemos instalado el xampp y dentro de ella en la carpeta htdocs.

![htdocs](https://github.com/SergioHernandez25/UF4A1-moodle-SergioHern-ndez/blob/main/poner%20el%20moodle%20en%20el%20htdocs.PNG)


Ahora iniciamos el xampp en modo administrador e iniciamos también los dos procesos necesarios para poder seguir con la instalación del moodle.

![xampp](https://github.com/SergioHernandez25/UF4A1-moodle-SergioHern-ndez/blob/main/xampp.PNG)

Ahora ponemos la ruta de localhost en nuestro navegador y vamos al apartado de phpmyadmin y en base de datos creamos una nueva que en este caso la llamaremos igual que nuestra carpeta del proyecto que se llama moodle.

![Phpadmin](https://github.com/SergioHernandez25/UF4A1-moodle-SergioHern-ndez/blob/main/moodle_bd.PNG)

Ahora abrimos una nueva pestaña en el navegador y ponemos la ruta que es el nombre de la carpeta y empezamos con la configuración de la instalación y escogemos el idioma que queremos la instalación:


![1](https://github.com/SergioHernandez25/UF4A1-moodle-SergioHern-ndez/blob/main/instalación1.PNG) 

Después de darle a siguiente dejamos la ruta donde se va a guardar los datos y el proyecto:

![](https://github.com/SergioHernandez25/UF4A1-moodle-SergioHern-ndez/blob/main/instalación2.PNG)

Ahora nos dice que tipo de base de datos queremos usar y yo lo deje por defecto pero luego sale un error que lo solucionaremos más adelante y le damos a siguiente:

![](https://github.com/SergioHernandez25/UF4A1-moodle-SergioHern-ndez/blob/main/instalación3.PNG)

En la siguiente captura nos pide el ajuste de base datos que únicamente añadimos el nombre del usuario de root y con la contraseña en blanco de la página dejamos todo por defecto:

![](https://github.com/SergioHernandez25/UF4A1-moodle-SergioHern-ndez/blob/main/instalación4.PNG)

Ahora aceptamos los términos de uso y continuamos con la instalación:

![](https://github.com/SergioHernandez25/UF4A1-moodle-SergioHern-ndez/blob/main/instalación5.PNG)

Nos sale dos errores:

![](https://github.com/SergioHernandez25/UF4A1-moodle-SergioHern-ndez/blob/main/instalación6.PNG)

Vamos a la configuración php.ini localizada en el xampp/php:

![](https://github.com/SergioHernandez25/UF4A1-moodle-SergioHern-ndez/blob/main/instalación7a.PNG)

Abrimos el documento y añadimos la siguiente linea y le quitamos el comentario:

![](https://github.com/SergioHernandez25/UF4A1-moodle-SergioHern-ndez/blob/main/instalación7.PNG)

Bajamos hasta el int.default_locate: y añadimos lo que veremos en la siguiente captura.

![](https://github.com/SergioHernandez25/UF4A1-moodle-SergioHern-ndez/blob/main/instalación8.PNG)

Por ultimo buscamos en el mismo documento la línea extension=itl y también la des-comentamos.

![](https://github.com/SergioHernandez25/UF4A1-moodle-SergioHern-ndez/blob/main/instalación9.PNG)
 
Una vez realizado todos estos cambios podemos seguir con la instalación por que solucionamos los errores en rojo.

![](https://github.com/SergioHernandez25/UF4A1-moodle-SergioHern-ndez/blob/main/instalación10.PNG)

Nos llevara a esta siguiente paso de la instalación que tarda un rato en cargar e instalar todo los servicios y empezar a rellenar la base de datos

![](https://github.com/SergioHernandez25/UF4A1-moodle-SergioHern-ndez/blob/main/instalación11.PNG)

Veremos que nos saldrán las siguientes líneas con este mensaje que se instalado con éxito: 

![](https://github.com/SergioHernandez25/UF4A1-moodle-SergioHern-ndez/blob/main/instalación12.PNG)

Una vez acabada toda la instalación nos redirigirá a la pagina de administración para rellenar con nuestros datos personales y configurar la cuenta.


![](https://github.com/SergioHernandez25/UF4A1-moodle-SergioHern-ndez/blob/main/instalación13.PNG)

Y por ultimo nos llevara al entorno de moodle nos dice que pongamos un nombre para la página y ponemos el que nos indicaste en la practica que es el siguiente Moodle SMX MP8, después ponemos el nombre pero en una sola palabra y recortado en este caso MP8 y guardamos. Ya tendríamos listo el moodle para poder interactuar con el y empezar a hacer cambios.

![](https://github.com/SergioHernandez25/UF4A1-moodle-SergioHern-ndez/blob/main/ultimopaso.PNG) 

 
 
