# Mapa conceptual de Servidores
![](https://15a73bec-a-62cb3a1a-s-sites.googlegroups.com/site/14050007calidad/home/unidad-1/MapaConceptualServidores.jpg?attachauth=ANoY7cpkwOn6vjYIgpm0Luoku_tlRX4PSKQI086FEgAU9ZvIOq8_hwhNTNZLyy7mgQK5urmg18OkHmFVeOay1HaLTBVJKjry44hNimRwQYxbJU82Jxx5U8NTwx7MPA9b2hsp2Jm2WQa3gOKngDGJe0rnv1WQMOui2XUFAEaQZ86S6HbA4wGLK462ODIwm3IcVKAhp0Li7oTn7eI8PwSG55Q3nd_B0ibaXXzJshWU0b5xoIFp8z5pca8AyUrARlwvCKtJ9TknvvUz&attredirects=0) 
## ¿Qué es un servidor?
Un servidor, es un ordenador o máquina informática que provee “servicio” a otras máquinas, ordenadores o personas llamadas clientes y que le suministran a estos, todo tipo de información que requieran.
Un servidor, como la misma palabra indica, es un ordenador o máquina informática que está al “servicio” de otras máquinas, ordenadores o personas llamadas clientes y que le suministran a estos, todo tipo de información.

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

Sistema Operativo Linux
 
Linux es uno de los sistemas operativos más robustos, estables y rápidos.Es austero: Linux funciona hasta en un 386.El manejo de la memoria de Linux evita que los errores de las aplicaciones detengan el núcleo de Linux.
Linux es multitarea y multiusuario: Esta característica imprescindible está en Unix desde su concepción pero le llevó a Microsoft más de 20 años ofrecerlo en su sistema operativo de consumo

Ventajas:

•Es totalmente gratuito aunque posee versiones de paga, pero más baratas que la competencia de Microsoft

•Un punto importante es la seguridad, los hackers, rara vez atacan al software de Linux.

•Carga y realiza tareas con mayor eficiencia que Windows

•La constante actualización y nuevas versiones. Existen inactividades de distribuciones Linux.

Desventajas:

El origen técnico de Linux aún se percibe; antes de la puedas creerlo, estarás abriendo una terminal (Shell) en Linux y escribiendo comandos para actualizar o instalar paquetes.
Instalar controladores de hardware resulta ser más complicado que en Windows


Sistema Operativo Linux server 

Linux cuenta con un estimado de 67 millones de usuarios en todo el mundo, de acuerdo a linuxcounter.net. Las versiones libres abundan, pero las empresas que adoptan Linux como parte de la infraestructura crítica general requieren más que el apoyo que una comunidad de voluntarios no remunerada, aunque entusiasta, pueden proporcionar.
Los cinco productos que probamos -SUSE Enterprise Server 11 Service Pack 2, Mandriva Business Server 1.0, ClearOS 6 Professional, Red Hat Enterprise Linux 6.4 y Ubuntu 12.04 LTS- son todas las versiones de servidor empresarial que ofrecen opciones de soporte comercial, ya sea a nivel de sistema operativo o en forma de herramientas de gestión comercial y planes de apoyo.

Ventajas:

•Muy rápidos, los servidores compila la misma interfaz del llamado, del sistema

•Los servidores Linux pueden compartir un sistema de archivos común y no tienen que estar respaldados por imágenes

•Los sistemas virtuales ejecutan procesos regulares como si se ejecutaran en S.O artificial

Desventajas 
No se incluyen capacidades de  alusk, o de migración de procesos, de manera que el núcleo del anfitrión y la computadora anfitrión son un único punto de falla para otros servidores locales.  


                                        Sistemas Operativos Windows Para Servidores


                                                    Introducción
Dentro de los Sistemas Operativos, una de las grandes funcionalidades es la participación en los procesos informáticos orientados a Servidores de Datos que manejan grandes volúmenes de información. Por tal motivo debe ser una necesidad de los especialistas en Gestión de Base de Datos el conocimiento específico de los diferentes tipos de sistemas operativos para servidores que está pidiendo el mercado nacional e internacional en sus actividades empresariales.
Definición
Un sistema operativo para Servidor es un software utilizado como plataforma que soporta programas multiusuarios, aplicaciones en redes y herramientas críticas en procesos empresariales. El objetivo de este tipo de sistemas se centraliza en la seguridad, los recursos compartidos, estabilidad de aplicaciones.
Aplicaciones comunes
Entre muchas aplicaciones comunes que debe tener cualquier sistema operativo de servidor podemos mencionar: • Servicios de aplicaciones: uno de los grandes objetivos de los Sistemas Operativos de servidores es la facilidad de utilizar recursos y archivos de configuración que permitan el funcionamiento de cualquier tipo de aplicaciones y la interoperabilidad de las mismas, configuración de Gateway y otras configuraciones de red.

• Recursos compartidos de almacenamiento de archivos e impresiones: dentro de las organizaciones se necesita que los servidores manejen las carpetas de los archivos de las empresas. • Servicios de sitios web: Un servidor http (HyperText Transfer Protocol) normalmente se encuentra incluido dentro de los Sistemas Operativos de Servidor. Es muy utilizado para que puedan correr aplicaciones diseñadas bajo entorno web, ftp, entre otros.

                                            *Sistemas Operativos servidores y clientes

De acuerdo con las funcionalidades y criterios de los sectores empresariales, se han clasificado los sistemas operativos orientados a los servidores y los creados para clientes. En el caso del ambiente de trabajo para clientes se denota un trabajo de Aplicaciones de correo electrónico, navegación por la web, acceso a distintos servidores de gestión, uso de archivos, aplicaciones ofimática y documentos personales. Para los ambientes de trabaja de servidor, el sistema operativo requiere el uso adecuado de recursos compartidos y manejo óptimo de ese uso por parte de los clientes. De igual manera toda la arquitectura del sistema debe estar diseñada para el manejo de concurrencia y de todos los procesos generados en este tipo de plataforma.

                                  *Comparaciones entre Sistemas Operativos para servidores

Los grandes grupos de sistemas operativos para servidores se han movido de acuerdo con las tendencias del sector empresarial en el mundo. Las comercialización de las plataformas de Microsoft, el auge e innovación de los procesos de Apple, el mercado globalizado que exige productos orientados a los servicios como los sistemas Linux han marcado la pauta de los tipos de sistemas operativos en estos entornos Existen grandes grupos de Sistemas Operativos para servidores los cuales han estado en la lucha comercial para el domino en las empresas. Los grandes grupos están compuestos por: Sistemas operativos Windows, Sistemas operativos Linux, Sistemas operativos Unix y Sistemas Operativos Mac. Entre algunos de ellos tenemos:
Entre las características de los sistemas operativos de la familia de Windows Server se encuentran la facilidad de uso, alta difusión y disponibilidad de aplicaciones. Son sistemas comerciales, es decir, tiene costo de licencia y son desarrollados por la empresa Microsoft.
Desde el año 2003 apareció la tecnología Windows para servidores basándose en la tecnología NT. Los sistemas operativos para Servidores de Microsoft que se han presentado en el mercado son: • Windows 2000 server • Windows Server 2003 • Windows HPC Server 2008 • Windows Server 2008 • Windows Server 2008 R2 • Windows Server 2012 • Windows Small Business Server • Windows Essential Business Server • Windows Home Server En la actualidad Windows Server 2012 está integrando características como redes, virtualización, computación en la nube, almacenamiento y automatización entre otras.



