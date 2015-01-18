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

![Ranking generado por google trends](http://grabilla.com/0510f-00ac169f-9046-4f2b-b5b1-eef5ac0c9bcb.png)
ranquing generado por google trends

###Java

**" Es un lenguaje simple. Orientado al objeto, distribuido, interpretado, sólido, seguro, de arquitectura neutral, portable, de lato desempeño, de multihilos y dinámico"** 

#####1.Simple
Basado en el lenguaje C++ pero donde se eliminan muchas de las características OOP que se utilizan esporádicamente y que creaban frecuentes problemas a los programadores. Esta eliminación de causas de error y problemas de mantenimiento facilita y reduce el coste del desarrollo de software.
* Java no da soporte a struct, union y pointer
* Java no ofrece typedef ni #define
* No permite la sobrecarga de operadores.
* No ofrece herencia múltiple.
* Maneja los comandos en línea de diferente manera que C++
* Java tienen una clase String, que permite un mejor manejo que los arrays de terminación nula del C y C++.
* Java tiene un sistema automático de asignación y liberación de memoria (recolector de basura) que mejora mucho los sistemas del C++.

#####2.Orientado al objeto
Java da buen soporte a las técnicas de desarrollo OOP y en resumen a la reutilización de componentes de software.

#####3.Distribuido
Java se ha diseñado para trabajar en ambiente de redes y contienen una gran biblioteca de clases para la utilización del protocolo TCP/IP, incluyendo HTTP y FTP. El código Java se puede manipular a través de recursos URL con la misma facilidad que C y C++ utilizan recursos locales (archivos).

#####4.nterpretado
El compilador Java traduce cada fichero fuente de clases a código de bytes (Bytecode), que puede ser interpretado por todas las máquinas que den soporte a un visualizador de que funcione con Java. Este Bytecode no es especifico de una máquina determinada, por lo que no se compila y enlaza como en el ciclo clásico, sino que se interpreta.

#####5.Sólido
El código Java no se quiebra fácilmente ante errores de programación. Así el relaje que existe en la declaración y manejo de tipos en C y C++ se torna en restricciones en Java, donde no es posible la conversión forzada (cast) de enteros en punteros y no ofrece soporte a los punteros que permitan saltarse reglas de manejo de tipos. Así en Java no es posible escribir en áreas arbitrarias de memoria ni realizar operaciones que corrompan el código. En resumen se eliminan muchas de las posibilidades de "trucos" que ofrecía el C y C++.

#####6.Seguro
Como Java suele funcionar en ambiente de redes el tema de seguridad debe interesar en sobremanera. Las mismas características antes descritas que evitan la corrupción de código evitan su manipulación. Actualmente se esta trabajando en encriptar el código.

#####7.Arquitectura neutral
El compilador crea códigos de byte (Bytecode) que se envía al visualizador solicitado y se interpreta en la máquina que posee un interprete de Java o dispone de un visualizador que funciona con Java.

#####8.Portable
Al ser de arquitectura neutral es altamente portable, pero esta característica puede verse de otra manera: Los tipos estándares (int, float ...) están igualmente implementados en todas las máquinas por lo que las operaciones aritméticas funcionaran igual en todas las máquinas.

#####9.Alto desempeño
al ser código interpretado, la ejecución no es tan rápida como el código compilado para una plataforma particular. El compilador Java suele ofrecer la posibilidad de compilar Bytecode en código máquina de determinadas plataformas, y según Sun este código resultar de una eficacia similar a compilaciones de C y C++.

#####10.Multihilos
Java puede aplicarse a la realización de aplicaciones en las que ocurra más de una cosa a la vez. Java, apoyándose en un sistema de gestión de eventos basado en el paradigma de condición y monitores C.A.R. permite apoyar la conducta en tiempo real e interactiva en programas.

#####11.Dinámico
al contrario que C++ que exige se compile de nuevo la aplicación al cambiar una clase madre Java utiliza un sistema de interfaces que permite aligerar esta dependencia. Como resultado, los programas Java pueden permitir nuevos métodos y variables en un objeto de biblioteca sin afectar a los objetos dependientes.


####Php

**"Es uno de los lenguajes para web mas populares,comunidad php,facil de aprender,gran rendimiento, bajo costo,es Open source, lo puedes modificar,librerías Incluidas,portabilidad,soporte para OOP,soporte para gran variedad de Bases de Datos,soporte."**

#####1.- La Comunidad PHP
PHP tiene una comunidad muy grande de desarrolladores, existen miles de lugares donde se pueden encontrar: documentación, tutoriales, ejemplos de código, foros. Si se tiene un problema con PHP puedes encontrar la respuesta en muchos sitios en donde los usuarios comparten el conocimiento adquirido en el proceso de desarrollo.

#####2. Aprender PHP es fácil
PHP es fácil de aprender comparado con otros lenguajes de programación. El lenguajes es semejante a C y Java pues la sintaxis primaria esta basada en Perl. Además si conoces Javascript o ActionScript verás la semejanza entre estos lenguajes por ejemplo en sus estructuras de control. Otro punto es que PHP tiene librerías especializadas en determinados trabajos por lo cual solo necesitas conocer la sintaxis, aplicarla y lograrás grandes resultados.

#####3. Rendimiento
El rendimiento de PHP es muy bueno y verdaderamente eficiente, utilizando un servidor modesto puedes atender millones de peticiones al día. Además de ello si necesitas mejorar este rendimiento Zend Technologies ha desarrollado versiones especiales para incrementar este rendimiento.

#####4. Bajo Costo
El precio para utilizar PHP es cero, PHP es gratuito y lo puedes descargar desde www.php.net. Incluso si contratas un hosting verás que sale mas barato uno con soporte PHP comparado con el que tiene soporte ASP o ASP.NET.

#####5. Es Open Source, lo puedes modificar
PHP es Open Source es decir que se tiene acceso al código fuente. Si deseas agregar o modificar algo para obtener un funcionamiento de acuerdo a tus necesidades puede hacerlo con total libertad. Esto a diferencia de las aplicaciones comerciales en las cuales solo queda esperar versiones mejoradas de la empresa desarrolladora. Este punto es importante también pues teniendo acceso al código miles de desarrolladores detectan bugs y van corrigiendo y mejorando PHP, logrando tener una aplicación muy segura y constantemente mejorada.

#####6. Librerías Incluidas
PHP fue diseñada para trabajar sobre la web por ello trae un conjunto muy amplio de funciones para ser utilizadas en diferentes tares relacionadas con la web. Se puede conectar con bases de datos, conectar a web services, parsear XML, enviar email, generar PDFs, generar imágenes, etc. Basadas en estas librerías existes clases implementadas para facilitar el trabajo de los desarrolladores. Otro punto es que hay desarrolladores que agregan librerías especializadas para extender las funcionalidades de PHP.

#####7. Portabilidad
PHP esta disponible para la mayoría de sistemas operativos existentes. Desde Unix, Linux, Microsoft Windows, MAC, entre otros. Una vez desarrollado tu aplicación PHP esta puede funcionar cualquiera de estos sistemas operativos sin necesidad de modificar el código.

#####8. Soporte para OOP
La versión 5 de PHP esta diseñada para soporte de características de programación orientada a objetos. Características como herencia, métodos y atributos públicos o privados, clases y métodos abstractos, constructores, interfaces y destructores. Si tienes conocimientos de C++ o Java estas características te serán muy familiares con una sintaxis muy similar.

#####9. Soporte para gran variedad de Bases de Datos
PHP tiene soporte para conectarse a una gran variedad de base de datos como: MySQL, PostgreSQL, mSQL, Oracle, dbm, FilePro, HyperWave, Informix, InterBase, Sybase entre otras. Las base de datos hacen que una aplicación sea mas robusta y con este soporte tu aplicación puede conectarse con facilidad a tu base de datos existente.

#####10. Soporte
Si lo que necesitas es soporte, Zend Technologies la empresa que patrocina PHP, ofrece versiones comerciales con todo el soporte que puedas necesitar.

####Phyton

**"Facil de aprender,resultados mas rápidos,especializarte en varias cosas,google lo usa y lo recomienda,puedes crear Webapps, Desktop Apps y Shell Apps,comenzar más rápidamente y escalar,viene pre-instalado en Linux y MacOS,es fácil instalarlo en Windows,existe Ninja IDE,es OpenSource."**

#####1. Es Fácil de aprender
A diferencia de muchos lenguajes allá afuera, Python tiene una sintaxis muy limpia y fácil de entender que es como hablarle en nuestro idioma a la máquina en lugar de tratar de entender idioma de máquina. Cualquier persona puede aprender Python fácilmente gracias a ésto y se sentirá cómodo mientras trabaja con él, aún si nunca ha programado nada en su vida.

Por otro lado, el intérprete interactivo (Python Shell) Tiene un "Debugger" bastante explicativo que prácticamente te muestra tu error cuando te equivocas, exactamente en donde está y dependiendo lo que uses para escribir tu código, casi casi la solución de cómo arreglarlo.

#####2. Resultados más rápido
En Python escribes una línea de código, la guardas como un archivo ".py" y ya tienes un programa hecho. Es un lenguaje que no requiere compilación ni muchísimos pasos para empezar a sentirte como un "programador" y te permitirá desarrollar las más curiosas creaciones desde tus primeras lecciones con tan sólo el conocimiento básico. Su sintaxis es menos estricta que la de otros lenguajes (Como Java) y te permitirá hacer cosas que no son posibles en algunos de los demás, como cambiar el valor de una variable "al vuelo" dentro de tu código "nomás porque así lo deseas" (Tipado Dinámico).

#####3. Puedes "especializarte" en varias cosas
Python te permite elegir "caminos" ya que dominaste lo básico del lenguaje bien a bien. ¿Te interesa la programación orientada a objetos? pues puedes volverte un Pythonista que escribe código orientado a objetos. ¿Te interesa la programación funcional? Puedes escribir python centrado en ése tipo de programación, ¿Qué tal la programación imperativa? Con Python tienes múltiples paradigmas de los cuales escoger.

#####4. Google lo usa y recomienda
El creador de Python, Guido Van Rossum trabaja para Google y no es de extrañarse que gracias a ésto, la mayoría de servicios de Google tengan un backend Python detrás de ellos. Google apoya activamente el uso de Python entre los programadores ya que les permite ser productivos en tiempo record y hacer cosas sorprendentes con pocas líneas de código. Encontrarás "Wrappers" Python para todas las API de Google, (o la mayoría) que hoy por hoy, dominan la web.

#####5. Porque puedes crear Webapps, Desktop Apps y Shell Apps
Python es tan simple como poderoso. Si bien puedes hacer código fácilmente y crear programas en tiempo récord, ésto no significa que por éso "vayan a tener menos chiste" que los de lenguajes más complicados. Python te permite crear LO QUE TE IMAGINES. ¿Quieres hacer una aplicación web despampanante? con Python podrás hacerlo. ¿Te gustaría crear una aplicación de escritorio Multiplataforma? Con Python podrás hacerlo. ¿Qué tal un Script en "shell" para automatizar alguna tarea o proceso de tu sistema? También podrás hacerlo; Podrás hacer lo que quieras!
Otra de las ventajas es que posiblemente algo que quieras que tu aplicación o proyecto haga, (alguna funcionalidad o cosa extra) es posible que alguien más ya la haya implementado en python y te podrás valer de su módulo para enriquecer tu código, fácil, rápido y sencillo. Con Python el límite REALMENTE va a ser tu imaginación y determinación para crear cosas.

#####6. Comenzar más rápidamente y escalar
Gracias a servicios como Google App Engine, cualquier usuario puede empezar a usar Python fácilmente en un ambiente práctico y de mundo real, haciendo (en ése caso) aplicaciones web para la nube, probando resultados, jugando con API's, resolviendo necesidades del usuario... ¿Necesitas escalar? Hacer tu código más grande? Python es TAN ESCALABLE que trabajar en ello no será un problema, al contrario, será todo un placer.

#####7. Viene pre-instalado en Linux y MacOS
Python es un lenguaje tan popular actualmente que sistemas como MacOS y Linux lo traen pre-instalado desde que adquieres tu computadora o instalas tu distribución según el caso. Ésto por el lado del usuario (y/o aspirante a programador) ayuda a que se instale aplicaciones python y las pruebe más directamente, (además de que si quiere se inicie más rápido en el mundo de la programación con el lenguaje) Mientras que del lado del programador, con éso ya tienes "cubierta" una cuota de mercado bastante amplia para tus "PythonApps" (que no estén especialmente "preparadas" por plataforma por ejemplo) sabiendo que los usuarios de Linux y Mac no tendrán mayor problema al tratar de usarlas.

#####8. Es fácil instalarlo en Windows
En el caso de Windows, Python no viene Pre-instalado, pero su instalación es TAN SENCILLA que a nadie se le complicaría por nada del mundo. Basta con descargar el instalador, hacer un "Siguiente>Siguiente>Siguiente" y listo!.

#####9. Existe Ninja IDE
Todo programador sabe que su mejor amigo es el bloc de notas y la consola... Pero qué pasa cuando estamos trabajando en un proyecto grande o simplemente necesitamos las cosas más fáciles? Python tiene EL MEJOR IDE que he visto en mi vida y se llama Ninja-IDE: OpenSource, Multiplataforma y Súper cómodo tanto para el usuario principiante como para el más avanzado. Conócelo y te prometo que te gustará bastante - http://goo.gl/DCFWB

#####10. Es OpenSource
Como el excelente lenguaje de programación que es, Python es de código libre, lo que te permitirá no sólo crear las mejores apps y cosas con él, sino que también INVOLUCRARTE EN SU MISMO DESARROLLO! Python es de todos y para todos.


####"C#"

Es un lenguaje diseñado por Microsoft para generar programas sobre la plataforma .NET. Es fruto de una evolución que partió con el nacimiento de C, que era un lenguaje en el que se trabajaba con programación estructurada, luego apareció C++ que ya permitía la programación orientada a objetos, y por último la evolución dio lugar a C#. Este último coge lo mejor de diferentes lenguajes de programación como C++, Visual Basic, Java o Delphi y lo mete en una coctelera, dando como resultado un lenguaje que combina a partes iguales potencia y sencillez. De este modo además facilita la migración de los programadores de estos otros lenguajes a C#. En definitiva se trata de un lenguaje moderno, intuitivo y muy eficiente, que mejora la productividad en el desarrollo de software. Además es el lenguaje de la plataforma .NET con más y mejores ejemplos; es más, la propia plataforma fue desarrollada con este lenguaje.

C# es un lenguaje orientado a objetos simple, elegante y con seguridad en el tratamiento de tipos, que permite a los programadores de aplicaciones empresariales crear una gran variedad de aplicaciones.
C# también proporciona la capacidad de generar componentes de sistema duraderos en virtud de las siguientes características:
* Total compatibilidad entre COM y plataforma para integración de código existente.
* Gran robustez, gracias a la recolección de elementos no utilizados (liberación de memoria) y a la seguridad en el tratamiento de tipos.
* Seguridad implementada por medio de mecanismos de confianza intrínsecos del código.
* Plena compatibilidad con conceptos de metadatos extensibles.

Además, es posible interaccionar con otros lenguajes, entre plataformas distintas, y con datos heredados, en virtud de las siguientes características:

* Plena interoperabilidad por medio de los servicios de COM+ 1.0 y .NET Framework con un acceso limitado basado en bibliotecas.
* Compatibilidad con XML para interacción con componentes basados en tecnología Web.
* Capacidad de control de versiones para facilitar la administración y la implementación.

####C+

C++ es un lenguaje de programación orientado a objetos. Se suele decir que es un lenguaje híbrido, ya que permite la programación estructurada. 

La política del diseño de C++ heredó de C el siguiente axioma: "el programador sabe lo que hace". Con esto se deja en claro que el programador tiene el control total de lo que está haciendo, permitiendo una máxima eficiencia al no incorporar verificación de errores en tiempo de ejecución. 

Otro axioma es "lo que no se conoce no hace daño". Con esto se apunta a que el código generado por los compiladores del lenguaje no deben incluir una sobrecarga de recursos computacionales, minimizando la implementación de recursos tales como el polimorfismo y la expansión de patrones. 

Es un lenguaje de nivel intermedio, pudiéndose utilizar tanto para escribir software de bajo nivel, como drivers y componentes de sistemas operativos, como para el desarrollo rápido de aplicaciones, según el marco de trabajo con el que se disponga, como VCL de Borland C++ Builder. 

Los compiladores de C++ generan código nativo con un alto grado de optimización en memoria y velocidad, lo que lo convierte en uno de los lenguajes más eficientes. 

A través de los patrones de clase y de funciones, los templates, el lenguaje apoya el desarrollo de clases genéricas con parámetros de tipo y de tamaño. Este recurso es la base de la Bibilioteca de Patrones Estándar, STL, que contiene una gran cantidad de patrones de clase contenedor, como mapas, conjuntos, pilas y colas, y una amplia variedad de algoritmos que pueden especializarse para tipos de datos provistos por el usuario. STL es parte del estándar C++. 

Se puede ver la descripción de todas las bibliotecas de C++ en este sitio: 
http://www.cppreference.com/ 

Las principales características del Lenguaje C son:
1.-Tiene un conjunto completo de instrucciones de control.
2.-Permite la agrupación de instrucciones.
3.-Incluye el concepto de puntero (variable que contiene la dirección de otra variable).
4.-Los argumentos de las funciones se transfieren por su valor.
5.- E/S no forma parte del lenguaje, sino que se proporciona a través de una biblioteca de funciones.
Permite la separación de un programa en módulos que admiten compilación independiente.
Originalmente el Lenguaje C estuvo muy ligado al sistema operativo UNIX como se había mencionado antes que, en su mayor parte, está escrito en C. Más adelante se comenzó a utilizar en otros sistemas operativos para programar editores, compiladores, etc. Aunque se le conoce como un lenguaje de programación de sistemas, no se adapta mal al resto de aplicaciones. De hecho, hoy en día un alto porcentaje de software para ordenadores personales está escrito en Lenguaje C. Por ejemplo, el sistema operativo MS-DOS.

Algunas de las características más importantes que definen el lenguaje y que han permitido que sea tan popular, como lenguaje de programación son: 

Tamaño pequeño. 
Uso extensivo de llamadas a funciones. 
Comandos breves (poco tecleo). 
Lenguaje estructurado. 
Programación de bajo nivel (nivel bit) 
Implementación de apuntadores - uso extensivo de apuntadores para la memoria, arreglos, estructuras y funciones 
Las diversas razones por la cual se ha convertido en un lenguaje de uso profesional son: 

El uso de constructores de alto nivel. 
El poder manejar actividades de bajo-nivel. 
El generar programas eficientes. 
La posibilidad de poder ser compilado en una variedad de computadoras, con pocos cambios (portabilidad). 
Un punto en contra es que tiene una detección pobre de errores, lo cual en ocasiones es problemático para los principiantes


####C

Uno de los lenguajes de programación más antiguos es el llamado lenguaje C, que fue creado en 1972 por Dennis Ritchie.

Entre las características principales del lenguaje de programación que debemos conocer a la hora de crear un sitio web seran las siguientes:
 
* En un principio fue un lenguaje ligado a UNIX, pero después se implementó en otros ambientes como Microsoft y MS-DOS y, además, adquirió el estándar ANSI y luego el ISO.
 
* No es un lenguaje complejo como el Basic, el Cobol o el Pascal, pero es superior a un lenguaje de ensamble.
 
* El lenguaje de programación C sirve para crear aplicaciones y software de sistemas.
 
* Posee un conjunto completo de instrucciones de control, con los cuales se pueden definir todas las tareas dentro de un desarrollo web.
 
* Con el lenguaje C se puede trabajar un programa en módulos lo que permite que se puedan compilar de modo independiente.
 
* El lenguaje C trabaja con librerías de funciones en las que básicamente sólo se necesitan cambiar los valores dentro de una aplicación dada.
 
* Lo importante también es la seguridad que ofrece C, ya que no entrega sólo los mecanismos básicos para tratar los datos que manipula con el hardware. Esto hace que sólo el programador pueda desarrollar el sistema.
 
* Lo anterior hace que el código generado por el lenguaje C sea muy eficiente ya que los datos son tratados directamente por el hardware de números, caracteres y direcciones de los computadores.

####Javascript

JavaScript es el lenguaje de programación del lado cliente más utilizado.

JavaScript permite, desde la programación de pequeños scripts, hasta programas orientados a objetos, con funciones y estructuras de datos muy complejas.

JavaScript permite acceder a todos los elementos que forman la página Web, así como a sus propiedades (color de fondo, tamaño de texto, etc.), y modificarlos dinámicamente.

JavaScript no es un lenguaje de programación propiamente dicho, es un  lenguaje orientado a documento, esto es, no se puede hacer un programa autónomo con JavaScript, tan sólo funcionará dentro de una página Web.

Este lenguaje fue inventado por Netscape.

1.- Java Script es un lenguaje de secuencias de comandos basado en objetos e interpretado. 

2.- Aunque tiene menos capacidades que los lenguajes orientados a objetos de altas prestaciones como C++ y Java, Java Script es más que suficientemente eficiente para los propósitos para los que está creado. 

3.- Java Script no es una versión reducida de cualquier otro lenguaje (sólo está relacionado, distante e indirectamente, con Java, por ejemplo), ni es una simplificación de ningún lenguaje. 

4.- Java Script es un lenguaje limitado. Por ejemplo, no es posible escribir aplicaciones independientes en Java Script y la capacidad de lectura y escritura de archivos es mínima. 

5.-Las secuencias de comandos de Java Script sólo pueden ejecutarse con un intérprete, que bien puede estar en un servidor Web o en un explorador de Web. 

6.- Java Script es un lenguaje en el que no necesita declarar los tipos de datos. Esto significa que no es necesario declarar explícitamente los tipos de datos de las variables. De hecho, no es posible declarar explícitamente los tipos de datos en Java Script. Más aún, en muchos casos Java Script realiza conversiones, automáticamente, cuando son necesarias. Por ejemplo, si intenta agregar un número a un elemento que contiene texto (una cadena), el número se convierte en texto.

####Objective-C

Es un lenguaje de programación orientado a objetos y basado en mensajes, altamente dinámico. Este lenguaje consiste en un pequeño número de incrementos a ANSI C, y está caracterizado por su aplazamiento a muchas decisiones hasta que se cumple el tiempo de corrida del programa creado, soportando envíos dinámicos, escritura y carga dinámica.

Estas características soportan muchos de los patrones de diseño que utiliza Cocoa, incluyendo la delegación, notificación, y Modelo Vista Controlador. Debido a que es una extensión del lenguaje C, y al contener código y librerías de C, incluso aquellas que están basadas en C++, puede trabajar con aplicaciones basadas en Cocoa, sin perder nada del desarrollo original.

#####Objetos
La unidad base de la actividad en todos los lenguajes orientados a objetos es el objeto – una entidad que asocia los datos con las operaciones que pueden ser hechas con esos datos. Objective-C provee un tipo de datos diferenciado, id, definido como un puntero a los datos de un objeto que permite trabajar con objetos. Un objeto puede ser declarado en el código de esta manera: id anObject; Para todas las construcciones orientadas a objetos de Objective-C, incluyendo los valores de retorno de los métodos, id, reemplaza el tipo de datos int, de C, como el tipo de datos de retorno por defecto.

#####Escritura dinámica
El tipo id es completamente ilimitado. Este tipo de datos dice muy poco acerca del objeto, indicando únicamente que el objeto es una entidad del sistema que puede responder a determinados mensajes y ser consultado para su comportamiento. Este tipo de comportamiento, conocido como “escritura dinámica”, permite al sistema encontrar la clase a la cual pertenece el objeto y determinar los mensajes necesarios para las llamadas de los métodos.

#####Escritura estática
Objective-C soporta la escritura estática, en la cual se declara una variable, usando un puntero a su tipo de clase, y no id, por ejemplo: NSObject *object; Esta declaración activará algún grado de chequeo de tiempo de compilación para generar advertencias (warnings), cuando no hay concordancia con un tipo de datos, y además cuando se usan métodos no implementados por una clase.

#####Mensajes
Los objetos en Objective-C son extremadamente autónomos, no son contenedores pasivos de comportamientos y estados, ni son datos y una colección de funciones que pueden ser aplicadas a los datos. Objective-C reafirma este concepto, permitiendo a cualquier mensaje- una solicitud para desarrollar una acción en particular- ser pasado a cualquier objeto.

#####Estructura de un mensaje
Las expresiones de mensajes en Objective-C son encerradas entre corchetes. La expresión consiste de las siguientes partes: el objeto al cual se le envía el mensaje (receptor), el nombre del mensaje, y opcionalmente algunos parámetros.

#####Clases
Los objetos en Objective-C son definidos en términos de una clase. Las nuevas clases de objetos son especificaciones de una clase más general. Cada clase nueva es la acumulación de las definiciones de la clase de la que hereda y puede expandir estas definiciones añadiendo nuevos métodos y variables o redefiniendo métodos existentes para realizar nuevas funcionalidades o expandir las heredadas.

#####Definición de las clases
En Objective-C, las clases son definidas en dos partes, usualmente separadas en dos archivos diferentes: - Una interfaz, la cual declara los métodos de las clases y las variables y nombra sus superclases. La interfaz usualmente es especificada en un archivo con la extensión .h, típico de los archivos cabecera de C. - Una implementación, la cual contiene el código que define los métodos de las clases. Por consenso, los archivos que contienen la implementación de una clase tienen una extensión .m

#####Categorías
Las categorías son una característica de Objective-C que permite la especialización de las clases sin la necesidad de utilizar la herencia. Las categorías pueden ser usadas para añadir comportamientos a clases existentes, sin tener que recompilarlas. Las instancias de clases especializadas adoptan los nuevos comportamientos. Incluso las instancias existentes y las instancias creadas y usadas completamente dentro de la implementación de las clases de Cocoa, adquieren el nuevo comportamiento.

#####Protocolos
Los protocolos de Objective-C son similares a las interfaces de Java. Los protocolos especifican los comportamientos de los objetos independientes de la clase de los objetos.

#####Tiempo de corrida
Objective-C incluye un sistema de tiempo de corrida similar en muchos sentidos a la Máquina Virtual de Java (JVM, del inglés Java Virtual Machine). El tiempo de corrida de Objective-C provee muchas de las características dinámicas de Objective-C y la carga dinámica de objetos. A diferencia de la JVM, el tiempo de corrida de Objective-C es pequeño y no provee características de seguridad. Es escrito en lenguaje C estándar.

#####Fuentes
Cocoa Programming. Autores: Scott Anguish, Erik M. Buck, Donald A. Yacktman. Publicado el 20 de septiembre de 2002.
Cocoa_in_a_Nutshell. Autores: Michael Beam, James Duncan Davidson. Publicado en mayo de 2003.

####Swift

Swift es un lenguaje de programación creado por Apple con el compilador LLVM para los sistemas operativos OS X e iOS presentado el 2 de junio del 2014 en el WWDC 2014 junto con su manual. El lenguaje en un principio coexistirá con Objective-C lenguaje que maneja la plataforma de programación oficial de Apple Xcode y permite la edición de código en tiempo real de Cocoa y Cocoa Touch.

#####Desde el Blog
Apple ha apostado por el formato blog para promocionar y aleccionar a los desarrolladores de su nuevo lenguaje de programación basado en C pero que promete ser más rápido y con un flujo de trabajo más eficiente. El objetivo es convertir a los desarrolladores en expertos del lenguaje de programación de Apple a través de consejos, noticias, actualizaciones y mucho más. Para comenzar, en el blog han explicado cómo funcionará la compatibilidad de las aplicaciones creadas a través de Swift, los diferentes frameworks y demás. Una entrada muy interesante que hace presagiar una apertura, al menos en cuanto a desarrolladores, de la comunicación hacia una modernidad.

#####Características
Enfocado para aquellos que están empezando a programar totalmente compatible con Xcode, incluye guías y referencia para su compresión y las aplicaciones creadas con este lenguaje podrán ser enviadas a la App Store. Además, Swift ha sido construido para ser rápido según Apple usando un compilador LLVM de alto rendimiento que transforma el código de Swift en código nativo optimizado para sacar el máximo provecho del Mac, del iPhone o del iPad y del resto del hardware de la compañía.

En esta línea, Swift recoge las mejores características de C y Objective-C como tipos, control de flujo u operadores e incluye algunas características enfocadas a la programación orientada a objetos como las clases y los protocolos así como otras características para hacer del código algo más expresivo:

Cierres unificadas con punteros de función.
Múltiples valores de retorno.
Iteración rápida y concisa sobre un rango o una colección.
Estructuras que soportan métodos, extensiones y protocolos.
Patrones de programación como mapas o filtros.
Swift es el resultado de las últimas investigaciones sobre los lenguajes de programación, combinada con décadas de experiencia en la construcción de plataformas de Apple. Un paso adelante que ha cogido por sorpresa a todos y que ha sido una de las grandes alegrías de la keynote de la WWDC 2014. Swift adopta los patrones de programación segura y añade características modernas que hacen que programar sea más fácil y flexible según la descripción que se ha recogido en iTunes.

Según el vicepresidente de Ingeniería de Software de Apple Craig Federeghi, Swift es rápido, moderno y diseñado con seguridad. Es como Objetive-C, pero sin C.

A pesar de que todo cambio suele generar resistencia, Apple ha hecho énfasis en que el objetivo es facilitar la vida al desarrollador. Es por esto que Swift cuenta con características que cumplen este fin, como un modo de vista previa o playground que permitirá pre-visualizar el código en ejecución. En su demostración, pudo apreciarse que Swift requiere que sea escrito menos código para construir una aplicación.

El código de Swift puede ser editado en los frameworks Cocoa y Cocoa Touch. Por otro lado se asegura que será mucho más rápido que Objective-C ya que combina el rendimiento y la eficiencia de los lenguajes compilados con la sencillez y la interactividad de los populares lenguajes de scripting. Está optimizado para aprovechar al máximo las capacidades de tus dispositivos OS X y iOS.

#####Historia
El desarrollo de Swift se ha llevado a cabo durante 4 largos años en los que la compañía ha trabajado muy duro. Hay que destacar que gracias a este nuevo lenguaje de programación los de Cupertino también tratarán de limitar que se porten las aplicaciones a otras plataformas móviles, consiguiendo así cierta exclusividad. Como anécdota, debemos decir que durante la presentación de Swift Federeghi trató de llamar la atención de los asistentes señalando que podrían jugar y enredar todo lo que quisieran con su nuevo lenguaje de programación.

Con Swift, Apple pone a disposición de los desarrolladores muchas más funcionalidades y más libertad a la hora de realizar su trabajo gracias a más de 4.000 APIs, entre las que encontramos la integración con Touch ID, integración con Siri, la posibilidad de crear filtros para la aplicación nativa de la cámara o nuevas APIs para iCloud entre otras muchas.

##### Ejenplo de codigo
![](http://grabilla.com/05112-f15f077e-30be-4405-9d7e-5de4036ecf6e.png)



####Ruby

Ruby es un lenguaje de programación interpretado, reflexivo y orientado a objetos, creado por el programador japonés Yukihiro Matz Matsumoto, quien comenzó a trabajar en Ruby en 1993, y lo presentó públicamente en 1995. Combina una sintaxis inspirada en Python, Perl con características de programación orientada a objetos similares a Smalltalk. Comparte también funcionalidad con otros lenguajes de programación como Lisp, Lua, Dylan y CLU. Ruby es un lenguaje de programación interpretado en una sola pasada y su implementación oficial es distribuida bajo una licencia de software libre.

#####Objetivo
El creador del lenguaje, Yukihiro "Matz" Matsumoto, ha dicho que Ruby está diseñado para la productividad y la diversión del desarrollador, siguiendo los principios de una buena interfaz de usuario. Sostiene que el diseño de sistemas necesita enfatizar las necesidades humanas más que las de la máquina.

Ruby sigue el "principio de la menor sorpresa", lo que significa que el lenguaje debe comportarse de tal manera que minimice la confusión de los usuarios experimentados. Matz ha dicho que su principal objetivo era hacer un lenguaje que le divirtiera él mismo, minimizando el trabajo de programación y la posible confusión. Él ha dicho que no ha aplicado el principio de menor sorpresa al diseño de Ruby, pero sin embargo la frase se ha asociado al lenguaje de programación Ruby. La frase en sí misma ha sido fuente de controversia, ya que los no iniciados pueden tomarla como que la características de Ruby intentar ser similares a las características de otros lenguajes conocidos. En mayo de 2005 en una discusión en el grupo de noticias comp.lang.ruby, Matz trató de distanciar Ruby de la mencionada filosofía, explicando que cualquier elección de diseño será sorprendente para alguien, y que él usa un estándar personal de evaluación de la sorpresa. Si ese estándar personal se mantiene consistente habrá pocas sorpresas para aquellos familiarizados con el estándar

#####Semántica
Ruby es orientado a objetos: todos los tipos de datos son un objeto, incluidas las clases y tipos que otros lenguajes definen como primitivas, (como enteros, booleanos, y "nil"). Toda función es un método. Las variables siempre son referencias a objetos, no los objetos mismos. Ruby soporta herencia con enlace dinámico, mixins y métodos singleton (pertenecientes y definidos por un sola instancia más que definidos por la clase). A pesar de que Ruby no soporta herencia múltiple, la clases pueden importar módulos como mixins. La sintaxis procedural está soportada, pero todos los métodos definidos fuera del ámbito de un objeto son realmente métodos de la clase Object. Como esta clase es padre de todas las demás, los cambios son visibles para todas las clases y objetos.

Ruby ha sido descrito como un lenguaje de programación multiparadigma: permite programación procedural (definiendo funciones y variables fuera de las clases haciéndolas parte del objeto raíz Object), con orientación a objetos, (todo es un objeto) o funcionalmente (tiene funciones anónimas, clausuras o closures, y continuations; todas las sentencias tiene valores, y las funciones devuelven la última evaluación). Soporta introspección, reflexión y metaprogramación, además de soporte para hilos de ejecución gestionados por el interprete. Ruby tiene tipificado dinámico, y soporta polimorfismo de tipos (permite tratar a subclases utilizando el interfaz de la clase padre). Ruby no requiere de polimorfismo de funciones (sobrecarga de funciones) al no ser fuertemente tipado (los parámetros pasados a un método pueden ser de distinta clase en cada llamada a dicho método).

#####Características
orientado a objetos
cuatro niveles de ámbito de variable: global, clase, instancia y local.
manejo de excepciones
iteradores y clausuras o closures (pasando bloques de código)
expresiones regulares nativas similares a las de Perl a nivel del lenguaje
posibilidad de redefinir los operadores (sobrecarga de operadores)
recolección de basura automática
altamente portable
Hilos de ejecución simultáneos en todas las plataformas usando green threads
Carga dinámica de DLL/bibliotecas compartidas en la mayoría de las plataformas
introspección, reflexión y metaprogramación
amplia librería estándar
soporta inyección de dependencias
soporta alteración de objetos en tiempo de ejecución
continuaciones y generadores
Ruby actualmente no tiene soporte completo de Unicode, a pesar de tener soporte parcial para UTF-8.

#####Sintaxis
La sintaxis de Ruby es similar a la de Perl o Python. La definición de clases y métodos está definida por palabras clave. Sin embargo, en Perl, las variables no llevan prefijos. Cuando se usa, un prefijo indica el ámbito de las variables. La mayor diferencia con C y Perl es que las palabras clave son usadas para definir bloques de código sin llaves. Los saltos de línea son significativos y son interpretados como el final de una sentencia; el punto y coma tiene el mismo uso. De forma diferente que Python, la indentación no es significativa.

Una de las diferencias entre Ruby y Python y Perl es que Ruby mantiene todas sus variables de instancia privadas dentro de las clases y solo la expone a través de métodos de acceso (attr_writer, attr_reader, etc). A diferencia de los métodos "getter" y "setter" de otros lenguajes como C++ o Java, los métodos de acceso en Ruby pueden ser escritos con una sola línea de código. Como la invocación de estos métodos no requiere el uso de parentesis, es trivial cambiar una variable de instancia en una función sin tocar una sola línea de código o refactorizar dicho código. Los descriptores de propiedades de Python son similares pero tienen una desventaja en el proceso de desarrollo. Si uno comienza en Python usando una instancia de variable expuesta públicamente y después cambia la implementación para usar una instancia de variable privada expuesta a través de un descriptor de propiedades, el código interno de la clase necesitará ser ajustado para usar la variable privada en vez de la propiedad pública. Ruby elimina está decisión de diseño obligando a todas las variables de instancia a ser privadas, pero también proporciona una manera sencilla de declarar métodos set y get. Esto mantiene el principio de que en Ruby no se puede acceder a los miembros internos de una clase desde fuera de esta; en lugar de esto se pasa un mensaje (se invoca un método) a la clase y recibe una respuesta.