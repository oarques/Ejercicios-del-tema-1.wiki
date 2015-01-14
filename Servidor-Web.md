# 1.Que es apache,mysqul y php?

## Apache 
![](http://grabilla.com/0510e-32483e5e-42c6-4b55-93d7-6f655dcfb3ed.png)
* Apache es un servidor web HTTP de código abierto para la creación de páginas y servicios web. Es un servidor multiplataforma, gratuito, muy robusto y que destaca por su seguridad y rendimiento...El servidor Apache se desarrolla dentro del proyecto HTTP Server (httpd) de la Apache Software Foundation.

* Para entender mejor  lo que es Apache, primeramente definiremos lo que es un servidor web. La definición más sencilla de servidor web, que es un programa especialmente diseñado para transferir datos de hipertexto, es decir, páginas web con todos sus elementos (textos, widgets, baners, etc). Estos servidores web utilizan el protocolo http...Los servidores web están alojados en un ordenador que cuenta con conexión a Internet. El web server, se encuentra a la espera de que algún navegador le haga alguna petición, como por ejemplo, acceder a una página web y responde a la petición, enviando código HTML mediante una transferencia de datos en red.

VENTAJAS:
* Instalación/Configuración.  Software de código abierto.
* Coste. El servidor web Apache es completamente gratuito.
* Funcional y Soporte. Alta aceptación en la red y muy popular, esto hace que muchos programadores de todo el mundo contribuyen constantemente con mejoras, que están disponibles para cualquier persona que use el servidor web y que Apache se actualice constantemente.
* Multi-plataforma. Se puede instalar en muchos sistemas operativos, es compatible con Windows, Linux y MacOS.
* Rendimiento. Capacidad de manejar más de un millón de visitas/día.
* Soporte de seguridad SSL y TLS.

INCOVENIENTES:
* Falta de integración
* Posee formatos de configuración NO estándar.
* No posee un buen panel de configuración.


## Myscl
![](http://grabilla.com/0510e-d0949ae9-f0ce-4e44-b471-416050c701d0.png)

* MySQL Database Server es la base de datos de código fuente abierto más usada del mundo. Su ingeniosa arquitectura lo hace extremadamente rápido y fácil de personalizar. La extensiva reutilización del código dentro del software y una aproximación minimalística para producir características funcionalmente ricas, ha dado lugar a un sistema de administración de la base de datos incomparable en velocidad, compactación, estabilidad y facilidad de despliegue. La exclusiva separación del core server del manejador de tablas, permite funcionar a MyQSL bajo control estricto de transacciones o con acceso a disco no transaccional ultrarrápido.

* Que es Mysql?.MySQL es un sistema de administración de bases de datos. Una base de datos es una colección estructurada de datos. Esta puede ser desde una simple lista de compras a una galería de pinturas o el vasto monto de información en un red corporativa. Para agregar, accesar y procesar datos guardados en un computador, usted necesita un administrador como MySQL Server. Dado que los computadores son muy buenos manejando grandes cantidades de información, los administradores de bases de datos juegan un papel central en computación, como aplicaciones independientes o como parte de otras aplicaciones.

MySQL es un sistema de administración relacional de bases de datos. Una base de datos relacional archiva datos en tablas separadas en vez de colocar todos los datos en un gran archivo. Esto permite velocidad y flexibilidad. Las tablas están conectadas por relaciones definidas que hacen posible combinar datos de diferentes tablas sobre pedido.


MySQL es software de fuente abierta. Fuente abierta significa que es posible para cualquier persona usarlo y modificarlo. Cualquier persona puede bajar el código fuente de MySQL y usarlo sin pagar. Cualquier interesado puede estudiar el código fuente y ajustarlo a sus necesidades. MySQL usa el GPL (GNU General Public License) para definir que puede hacer y que no puede hacer con el software en diferentes situaciones. Si usted no se ajusta al GLP o requiere introducir código MySQL en aplicaciones comerciales, usted pude comprar una versión comercial licenciada.

Porqué usar MySQL Server? MySQL Database Server es muy rápido, confiable y fácil de usar. Si eso es lo que usted está buscando, debe tenerlo y usarlo. MySQL  Server también tiene un práctico set de características desarrollado en cercana cooperación con nuestros usuarios. MySQL Server fue desarrollado inicialmente para manejar grandes bases de datos mucho más rápidamente que las soluciones existentes y ha sido usado exitosamente por muchos años en ambientes de producción de alta demanda. A través de constante desarrollo, MySQL Server ofrece hoy una rica variedad de funciones. Su conectividad, velocidad y seguridad hacen a MySQL altamente satisfactorio para accesar bases de datos en Internet.

##Php
![](http://grabilla.com/0510e-110df0fc-c2ec-4c91-859f-276a58be2d98.png)
![](https://www.youtube.com/watch?v=UnJQ7axRW1k)

* PHP (Hypertext Preprocessor) es un lenguaje de programación interpretado que se utiliza para la generación de páginas web de forma dinámica. Éste código se ejecuta al lado del servidor y se incrusta dentro del código HTML. Cabe destacar que es un lenguaje de código abierto, gratuito y multiplataforma.

###FUNCIONAMIENTO

1. Enviamos una petición al servidor, ejemplo www.ibrugor.com/blog/index.php
2.El servidor recibe la petición y busca la página a entregar.
3.Si la página contiene la extensión “.php”, el intérprete de PHP la procesa.
4.El servidor ejecuta el código PHP de la página y prepara el resultado final, el HTML.
5.Se envía la página HTML al cliente final.

###VENTAJAS

* Lenguaje multiplataforma.
* Fácil de aprender.
* Orientado para desarrollar aplicaciones web donde la información esté en una base de datos.
* Buena integración con la mayoría de conectores a base de datos. MySQL, PostgreSQL, Oracle, etc.
* Lenguaje modular.
* Mucha documentación debido a su gran popularidad y una gran comunidad. (Web Oficial php.net).
* Programación orientada a objetos.
* Lenguaje de código libre y gratuito.
* Biblioteca muy amplia de funciones nativas.
* Múltiples Frameworks PHP que permiten que tu código sea más ordenado, estructurado, manejable y permiten
* trabajar utilizando patrones de diseño cómo Modelo-Vista-Controlador (MVC).

####DESVENTAJAS

* Se necesita instalar un servidor web.
* Se realiza todo el trabajo en la parte del servidor, por esto, si se tienen muchas peticiones, el rendimiento de  nuestra aplicación podría verse afectado sensiblemente.
* Al mezclar HTML + PHP, dificulta la legibilidad de nuestro código.
* Seguridad. Como es un lenguaje de código abierto, todas la personas pueden ver el código fuente, y si hay errores, la gente puede utilizar estas debilidades de codificación.
* Es un leguaje de programación NO tipado.
* Difícil de mantener.

####EJEMPLO

A continuación ponemos un ejemplo de paginas web utilizando php:

![](http://grabilla.com/0510e-267c6705-0098-4960-838d-ccf737bce128.png)

####FRAMEWORKS

Hay una amplia gama de frameworks para aplicaciones web disponibles que utilizan PHP, entre los más conocidos destacan:

* CakePHP
* Zend Framework
* Symfony
* Yii
* CodeIgniter
* Silex
* Laravel

La utilización de un framerowk es necesaria, pero es muy importante escojer el framework según las necesidades del cada proyecto.

Video muy resumido sobre que es php: https://www.youtube.com/watch?v=UnJQ7axRW1k


****

#Que es Lamp, wamp, manp? 

####Lamp

El acrónimo LAMP se refiere a un conjunto de subsistemas software necesarios para alcanzar una solución global, en este caso configurar sitios web o Servidores dinámicos con un esfuerzo reducido.

Es decir la combinación de varios programas de codigo libre para crear un servidor. Las siglas significan lo siguiente:

* Linux (Sistema operativo de codigo libre)
* Apache (servidor web)
* MySQL (gestor de bases de datos)
* Perl, PHP, o Python (lenguajes de programación, en mi caso uso php)

####Wamp

Es lo mismo que lamp pero sobre windows 

* Windows, como sistema operativo;
* Apache, como servidor web;
* MySQL, como gestor de bases de datos;
* PHP (generalmente), Perl, o Python, como lenguajes de programación.

####Mamp

Es lo mismo que wamp y Lamp pero sobre Mac

* Mac OS X: Sistema operativo.
* Apache: Servidor Web.
* MySQL: Sistema Gestor de Bases de Datos.
* PHP, Perl ó Python, lenguajes de programación usados para la creación de sitios web.

****

#Enumera los lenguages de programación para desarrollar web



