# Mapa conceptual de Servidores
![](https://15a73bec-a-62cb3a1a-s-sites.googlegroups.com/site/14050007calidad/home/unidad-1/MapaConceptualServidores.jpg?attachauth=ANoY7cpkwOn6vjYIgpm0Luoku_tlRX4PSKQI086FEgAU9ZvIOq8_hwhNTNZLyy7mgQK5urmg18OkHmFVeOay1HaLTBVJKjry44hNimRwQYxbJU82Jxx5U8NTwx7MPA9b2hsp2Jm2WQa3gOKngDGJe0rnv1WQMOui2XUFAEaQZ86S6HbA4wGLK462ODIwm3IcVKAhp0Li7oTn7eI8PwSG55Q3nd_B0ibaXXzJshWU0b5xoIFp8z5pca8AyUrARlwvCKtJ9TknvvUz&attredirects=0) 
## ¿Qué es un servidor?
Un servidor, es un ordenador o máquina informática que provee “servicio” a otras máquinas, ordenadores o personas llamadas clientes y que le suministran a estos, todo tipo de información que requieran.

Existen dos Clasificaciones de Servidores:
* Uso general: dedica todos sus recursos a atender todos los servicios de las solicitudes de los clientes si un servicio llega a fallar todos los demás también.
* Uso compartido: Utiliza sus recursos para brindar un solo servicio para evitar que en caso de que falle ese único mismo los demás sigan funcionando.

## Tipos de Servidores: Existen gran cantidad de tipos de servidores o roles que estos pueden desempeñar. A continuación, mostramos los más comunes:

* Servidor de Archivos: Aquel que almacena y sirve ficheros a equipos de una red.
* Servidor de Dominio: Aquel que mantiene la información sobre los usuarios, equipos y demás información en la RED.
* Servidor de Impresión: Se encarga de servir impresoras a los equipos cliente y poner en la cola los trabajos de impresión que estos generan.
* Servidor de Correo: Se encarga de gestionar el flujo de correo electrónico de los usuarios, envía, recibe y almacena los correos de una organización.
* Servidor Proxy: Su principal función es guardar en memoria cache la página WEB a las que acceden los usuarios de la red durante un cierto tiempo, de esta forma las siguientes veces que estos acceden al mismo contenido la respuesta será más rápida.
* Servidor WEB: Almacena contenido WEB y lo pone al servicio de aquellos usuarios que los solicitan.
* Servidor de Base de Datos: Es que provee servicios de Base de Datos a otros programas o equipos cliente.
* Servidor DNS: Permite intercambiar las direcciones IP por nombres de dominio los cuales los equipos de una red acceden.
* Servidor DHCP: Este dispone de un rango de direcciones el cual va asignando automáticamente los parámetros de configuración IP a las maquinas cliente cuando estas realizan una solicitud.
* Servidor FTP: Su función es permitir el intercambio de ficheros entre equipos, normalmente su aplicación va muy ligada a los Servidores WEB.

## Características de los Servidores

* Caracteristicas Externas:
Tarjeta Madre: Estas Depende si son para un servidor "todo en uno" o un servidor compartido por que hay tarjetas madre que pueden soportar un solo procesador potente de ultima generación o para multiples procesadores (4 CPU´s) en una sola tarjeta madre, de los fabricantes mas Comunes encontramos a: ASUS, MSI, GYGABYTE o las tarjetas madre que vienen hechas por los fabricantes de Procesadores.

MB Servidor todo en uno.
![](https://i.blogs.es/4175c7/gigabyte-x99-g1/450_1000.jpg)

MD Servidor Compartido.
![](https://www.noticias3d.com/imagenes/noticias/200811/image.php.jpg)

* Procesador: Se elegirá ya sea entre un Intel o un AMD, de un solo núcleo o núcleo doble etc. Normalmente para servidores se llegan a utilizar los Intel Xeon o los AMD Optreon que son los más comerciables. 
![](http://cpuboss.com/compare-img/cpus/-9223372036854754683/-9223372036822994942)

Aunque si queremos lo más actual en tecnología podemos utilizar los Intel Core i7 7700K por el otro lado los AMD Ryzen 1700X, ambos procesadores tienen 8 núcleos físicos y 16 hilos. 
![](https://i.ytimg.com/vi/qDXn7CtoeHY/maxresdefault.jpg)

Si queremos una inversión costosa podemos apostar por los futuros Intel Core i9 de 10 a 12 nucleos con 20 y 24 hilos respectivamente y los AMD Ryzen Threadripper 1900x con 16 nucleos y 32 hilos de trabajo. Generalmente los Procesadores AMD cuestan la mitad de un procesador de Intel.
![](https://www.profesionalreview.com/wp-content/uploads/2017/08/AMD-Threadripper-vs-Intel-Core-i9.jpg)

![](http://o.aolcdn.com/hss/storage/midas/9a83458c45791604d144949ad1f05a06/205321566/Intel%2Bx%2Bseries%2Bfamily.jpg)
![](https://images.techhive.com/images/article/2017/05/threadripper_1-100722918-orig.jpg)

Características Internas:
• Recursos Compartidos: Un servidor puede servir a varios clientes al mismo tiempo y regular su acceso a los recursos.

![](https://nmatheus.files.wordpress.com/2012/01/internet2.jpg)

• Centralización del control: los accesos, recursos y la integridad de los datos son controlados por el servidor de forma que un programa cliente defectuoso o no autorizado no pueda dañar el sistema. Esta centralización también facilita la tarea de poner al día datos u otros recursos.

• Escalabilidad: Se puede aumentar la capacidad de clientes y servidores por separado. Cualquier elemento puede ser aumentado (o mejorado) en cualquier momento, o se pueden añadir nuevos nodos a la red (clientes y/o servidores). 

![](https://blog.dataprius.com/wp-content/uploads/2015/04/subir-cloud-computing.jpg)

• Fácil mantenimiento: Al estar distribuidas las funciones y responsabilidades entre varios ordenadores independientes, es posible reemplazar, reparar, actualizar, o incluso trasladar un servidor, mientras que sus clientes no se verán afectados por ese cambio (o se afectarán mínimamente). Esta independencia de los cambios también se conoce como encapsulación.

![](https://www.funcionalia.com/general/images/vps3.png)

• Transparencia de Ubicación: Un servidor puede residir en la misma maquina del cliente o en otra, en la red. Cliente/Servidor oculta la ubicación del servidor. Un programa puede ser cliente, servidor, o las dos cosas.

• Mezclar y Acoplar: Cliente/Servidor es independiente de plataformas de equipos o de sistemas operativos. Se puede mezclar plataformas de clientes y servidores (Windows/Linux, Linux/Windows Server, etc.)

Mac OS x

Es un entorno operativo basado en Unix, desarrollado, comercializado y vendido por Apple Inc. Mac OS X es la décima versión del sistema operativo de Apple para computadoras Macintosh.

Ventajas:
-La instalación y des-instalación de programas es muy sencilla, abres el archivo con extensión “dmg” copias el app a la carpeta dónde quieras, preferentemente aplicaciones y listo, para des-instalar solo borras el archivo app y listo.

-Es mucho más barato que Windows y solo existe una versión, me refiero a que no tienes que andar eligiendo entre version premium, home basic, home premium etc.

-Es menos vulnerable a virus y malware.

-Todos los driver son dados por Apple, así que no habrá ningún problema de compatibilidad entre SO y hardware.
Compatibilidad al convertir periféricos a la Mac, el SO lo detecta automáticamente y puede tener uso sin ningún problema, no hay necesidad de instalar los drivers desde un cd.

-La interfaz es intuitiva, puede hacer todo en muy pocos dias.

-Contiene hardware de ultima generacion.

Desventajas:

- Las piezas del harware son muy costosas.
- Acceso restringido o los archivos del sistema para realizar modificaciones.

Mac OS X Server

Ventajas:
- Interfaz grafica del mercado es muy estable.

Desventajas:
- Costoso aunque nos viene incluido en la maquina.
- Es mas complicado encontrar gente que lo pueda arreglar en caso de fallas.
  

