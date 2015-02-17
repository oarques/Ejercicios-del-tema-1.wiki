![](https://curiosoando.com/wp-content/uploads/2013/12/smtp_pop_imap.png)

Existen tres estándares que utilizan actualmente la mayoría de servicios de correo electrónico (email). Estos son el SMTP, el POP3 y el IMAP. El estándar SMTP son las siglas de Simple Mail Transfer Protocol (Protocolo Simple de Transferencia de Correo). POP es el acrónimo de Post Office Protocol (Protocolo de Oficina Postal). Aunque pueda sonar algo confuso, POP es el protocolo de almacenamiento de email mientras que SMTP es el protocolo de envío y recepción. POP3 es la tercera versión desarrollada del estándar POP. IMAP (Internet Message Access Protocol) es otro protocolo de almacenamiento más moderno que POP3 y con más posibilidades.

Si hacemos una analogía con el correo postal, el protocolo SMTP sería el análogo al cartero o a los servicios de transporte de cartas. El o ella entrega y recoge el correo para transferirlo a otra localización. El protocolo POP3 y el protocolo IMAP serían como el buzón de correos de tu casa o un apartado postal. Es el sitio dónde el correo es enviado y dónde permanece hasta que el receptor está listo para leerlo. El correo saliente también puede ser puesto en el buzón de correo, es decir, los protocolos POP3 e IMAP también se utilizan para almacenar el correo enviado.

###SMTP: El transporte de emails

La inmensa mayoría de emails que viajan por internet lo hacen utilizando el estándar SMTP, un protocolo de transferencia. Aunque fue inventado a principios de la década de 1980, se considera un protocolo muy fiable, principal motivo por el que sigue siendo el más utilizado de forma casi universal. La mayoría de correos electrónicos enviados utilizando SMTP llegan rápido al receptor sin problemas.

No obstante, SMTP presenta algunos inconvenientes ante eventos que no se tuvieron en cuenta cuándo se inventó, principalmente por ser problemas que no existían entonces y que no fueron anticipados. Por ejemplo, el protocolo SMTP no tiene forma de verificar si el remitente de un email es realmente quien dice ser. Si volvemos la vista a los años 1980, cuándo internet era utilizado por un selecto grupo de personas, principalmente en organismos gubernamentales y centros de docencia e investigación, esto no era un gran problema.

A partir de los años 1990 la incapacidad de verificación del remitente comenzó a ser un problema importante y lo que ha permitido el continuo incremento del SPAM y otros usos malintencionados del email, como la transferencia de virus o el email spoofing (suplantación de identidad). Por ejemplo, un programa puede buscar en el buzón de email y enviar un virus como archivo adjunto a toda la lista de contactos de una persona en nombre de esa persona en la que los receptores confían. Se han realizado avances para mejorar la seguridad del estándar SMTP pero está aún muy lejos de ser verdaderamente seguro.





###POP3 e IMAP: El almacenamiento y organización

El estándar POP es el protocolo utilizado para el almacenamiento y organización de los correos electrónicos. Se diseñó en 1984 con la idea de permitir a los usuarios tener acceso a un servidor de correo, recibir los mensajes y almacenarlos en una carpeta local del ordenador propio y poder desconectarse de internet para leer y escribir mensajes. La capacidad de estar offline para leer o escribir era realmente útil cuándo permanecer conectado a internet era caro y se pagaba por minutos de conexión. Actualmente la mayoría de servidores de correo utilizan POP3, la tercera versión del estándar POP que fue desarrollada en 1988, o el estándar IMAP.

El protocolo IMAP es más moderno y ofrece más posibilidades que POP3. Por ejemplo, permite administrar varias bandejas de entrada, varios accesos a la vez o múltiples criterios de organización. Si deseas información detallada sobre cada protocolo puedes consultar los

![](http://grabilla.com/05211-30aabf15-c705-4e6d-a8fe-8120d934c82c.png)

***Principales diferencias***

* POP - Descargas de correo electrónico a nivel local

* IMAP - Mail se almacena en el servidor de correo


##SERVIDORES MICROSOFT EXCHANGE

Una de las primeras reflexiones que tiene que hacer el dueño de una pyme, es que cuando opta por gestionar sus correo electrónico con un servidor POP3/IMAP, en realidad lo que está haciendo es optar por un producto que ha sido diseñado para el usuario doméstico y que por lo tanto, no recoge muchas de las características que son interesantes en el mundo corporativo.

***¿De qué características estamos hablando?*** En primer lugar Exchange nos permite trabajar con varios buzones de forma simultánea, todos bajo el mismo nombre de dominio, a lo que hay que añadir una segunda característica básica: poder contar con un directorio común y unificado al que tienen acceso todos los usuarios de la empresa.
En el terreno de la seguridad, un servidor Exchange nos ayuda a realizar copias de seguridad de todo el correo recibido, pudiendo recuperar mensajes con posterioridad, ofreciéndonos por otro herramientas que nos ayudan a implantar políticas de seguridad comunes (antispam, antivirus).

Por otro lado, junto a la recepción de nuestro correo electrónico a través de programas como Microsoft Outlook o similares, Exchange nos ofrece un interfaz web para que podamos consultar nuestros mails de forma segura (acceso VPN si así lo deseamos) desde cualquier equipo, y por otro lado ofrece soluciones para los principales dispositivos móviles (iPhone, BlackBerry, etc.)
Y por supuesto, no podíamos concluir este apartado sin hablar de las posibilidades que nos ofrece en el ámbito de la colaboración. El poder compartir agendas o el disponer de un espacio propio para compartir documentos (Sharepoint) constituye otra de las ventajas visibles que saltan a la palestra cuando se habla de este desarrollo.

####Sendmail

Es probablemente el servidor SMTP más conocido y de más renombre. En sus orígenes, en los años '80, era encargado de transportar prácticamente el 100% de mensajes de toda la Internet, hacia mediados de los años '90, las encuestas arrojaban un 80% de utilización entre los servidores de SMTP, más del 50% por el año 2000 y actualmente sigue en primer lugar con un estimativo de 35%.

Sendmail [130] es un software que obtuvo su posición de "más utilizado" gracias a que muchas empresas de sistemas tipo UNIX, lo incluían junto con el sistema operativo, incluso empresas como IBM incluían el producto con otros sistemas operativos como ser OS/2 Warp. Dichas empresas tomaban sendmail, lo compilaban, empaquetaban, lo pre-configuraban y lo distribuían con su sistema operativo.

El problema que padece sendmail, y es por ello que su uso esta en constante decrecimiento, es un largo historial de problemas de seguridad ("uno de los puntos de ataque del famoso gusano de Internet de 1984 era una backdoor en el servicio SMTP de Sendmail que habilitaba a ejecutar programas como superusuario"). Muchos alegan que gracias a su diseño monolítico, Sendmail aún tiene problemas graves de seguridad, y que actualmente las mejoras más significativas en la seguridad distribuciones son pre-configuradas con algunos servicios deshabilitados que antes lo estaban. Si bien existen métodos para asegurar a sendmail de ataques foráneos, es una tarea bastante costosa que otros servidores lo implementan en su diseño, facilitando la tarea del administrador.

Otro problema es que es común ver sistemas operativos que vienen con sendmail de una forma muy enganchada con el sistema operativo y con una versión desactualizada, y gracias al primer factor, se hace muy difícil la actualización del producto. Y en general, encontramos en varios reviews que es imprescindible realizar el upgrade de sendmail a la última versión ya que la mayoría de vulnerabilidades se solucionan simplemente con ello.

Otro problema que es asociado con sendmail es que su configuración (mediante archivo de configuración) es extremadamente oscura y requiere conocimientos avanzados del tema. Con este problema de sintaxis no clara y confusa, se pueden obtener resultados no deseados en la configuración con facilidad. La documentación resulta también difícil de entender.

Sin embargo, más allá de todo lo dicho y criticado tenemos que ***sendmail***

* Ha sido mejorado de buena forma en la parte de seguridad, performance y capacidades en los años 1999-2001.

* La mayoría de las vulnerabilidades son solucionadas vía upgrades.

* En instalaciones simples, la configuración por defecto alcanza (o muy poca modificación de la misma) .

* Tiene muchos más expertos en el mercado que cualquier otro MTA dada su antigüedad.

***Soporta:***

* Dominios Virtuales

* SMTP AUTH2 (utiliza biblioteca Cyrus SASL3)

* Soporte para sesiones encriptadas vía TLS

* IPv6

* Formato de almacenamiento Mbox

* Soporte para LDAP


####Postfix

Postfix  (licenciado bajo la IBM Public License) fue escrito por un especialista en seguridad, Wietse Venema, y comenzó como una alternativa a Sendmail. Los objetivos de Postix fueron el ser rápido, de fácil administración y seguro, pero a la vez ser lo suficientemente compatible con Sendmail pensando en los administradores y usuarios de este último. Postfix es distribuido como servidor de correo predeterminado en las distribuciones de Mandrake, SuSE, RedHat y Fedora Core.

Postfix consiste de varios programas aunque esta modularidad no se ve en la configuración, ya que consta de 2 archivos grandes (master.cf y main.cf) y si bien dicho software fue diseñado para ser más fácil de configurar que Sendmail, el ser más fácil es un término relativo ya que el comportamiento de un MTA robusto es intrínsecamente complejo. Postfix consta de muchas opciones de configuración, sin embargo los valores por defecto son en general una buena opción y solamente algunas pocas opciones deben ser modificadas para un sistema dado. También las opciones son más claras que aquellas encontradas en Sendmail.

A diferencia de Sendmail, los procesos de Postfix corren en el servidor con privilegios restringidos, solo los necesarios para realizar su tarea, y dichos procesos son aislados unos de otros haciendo que el trabajo de Postfix se divida en rutinas pequeñas y desconectadas.

En cuanto a performance y confiabilidad, hay reportes que hablan de pruebas hechas a Postfix y concluyendo que es capaz de entregar cerca de un millón de mensajes por día en un equipo con características de Desktop sin mayores problemas.

Para facilitar la migración de Sendmail a Postfix, Venema intencionalmente diseñó su producto como un reemplazo directo de sendmail. Esto es, Postfix puede utilizar la misma infraestructura (colas de mail, localización de directorios) que una instalación estándar de sendmail.

Soporta :

* Entrega a casillas de mail con formato Maildir y mbox.

* Enmascaramiento de usuario y host

* Dominios virtuales

* SMTP AUTH (utiliza biblioteca Cyrus SASL)

* Soporte para LDAP, MySQL, Berkley DB, PostrgeSQL

* IPv6

* Cuota de usuario

* Soporte para sesiones encriptadas vía TLS

* Consultas a Base de Datos de listas negras y blancas de clientes SMTP

* Control por host de SMTP Relay4


####ExIM

ExIM (Experimental Internet Mailer) [131] deriva de otro MTA Open/Free llamado smail 3, el cual había sido también creado originalmente como una alternativa mejor a Sendmail. Exim también es un reemplazo directo (drop-in) de Endilgamos. Exim está licenciado bajo los términos de la GPL.

ExIM se comporta y es similar a cualquier otro programa daemon de UNIX, con un componente monolítico, un solo archivo de configuración y un número pequeño de archivos de log. Si bien en la configuración por defecto esto es así, la flexibilidad del producto permite muchas más alternativas, por ejemplo: en vez de que un demonio exim atienda las conexiones en el puerto SMTP, se puede configurar para que inetd escuche en el puerto SMTP y ejecute un proceso exim por cada una de las conexiones que le llegan.

A diferencia de sendmail no tiene un mal historial de problemas de seguridad, se encontraron tanto reportes de que soporta sin problemas grandes volúmenes de correo como reportes que dicen que no escala de manera adecuada frente a ese tipo de situaciones.

La configuración de ExIM apunta a ser sencilla y entendible (sobreponiendo uno de los problemas más famosos de Sendmail). Está diseñado para evitar pérdida de mensajes aún si el hardware servidor falla. Soporta integración con servidores de LDAP y DBMS.

La documentación de ExIM es la más completa y abundante de todos los Servidores de correo Open/Free. La “ExIM Specification” del sitio oficial (exim.org) es altamente detallada, bien presentada y extensiva. Cubre tanto el diseño del sistema a alto-nivel como las opciones y configuraciones de forma individual. Las F.A.Q. de ExIM también cubren un amplio espectro de temas. En ciertos aspectos la documentación tiende a ser muy técnica y de difícil entendimiento.

Soporta :

* Formatos Mbox, Maildir y Mbx

* Enmascaramiento de usuario y host

* Dominios virtuales

* SMTP AUTH (métodos Login/Plain/CRAM-MD5 nativos)

* Sesiones encriptadas vía TLS

* LDAP y MySQL

* Ipv6

* Cuota de usuario

* Control por host de SMTP Relay

6.3.1.5 Qmail

Desarrollado por Dan Bernstein, un profesor de matemáticas ahora en la University of Illinois en Chicago y experto en seguridad. Los objetivos de Qmail [132] fueron los mismos que los de Postfix, ser un sustituto seguro, performante, y confiable de Sendmail. Otro dato interesante acerca de Qmail es que se le atribuye el formato de almacenamiento Maildir. Si bien Qmail resulta una alternativa viable y está contemplado en nuestro estudio, nos encontramos con dos grandes factores en contra:

Estrictamente no es Software Libre de Código Abierto - Dan Bernstein prohíbe la distribución de versiones modificadas de Qmail, y pide que cualquier cambio que se realice se le debe de enviar para escrutarlo para ser incorporado en futuras versiones de qmail.

Continuidad del proyecto - El primer lanzamiento público de Qmail, versión beta 0.70, tuvo lugar el 24 de enero de 1996. La primera versión gamma, 0.90, se lanzó el 1 de agosto de 1996. La versión 1.0, el primer lanzamiento general, se anunció el 20 de febrero de 1997. La versión actual, 1.03, se lanzó el 15 de Junio de 1998. El creador de Qmail no ha anunciado el lanzamiento de una nueva versión y gracias a la restricción impuesta por el mismo, se han creado versiones más recientes pero en forma de anexos a la versión 1.03 en la cual se deja inmodificado dicho paquete y le agregan funcionalidades como add-ons.

De todas formas Qqmail puede utilizarse sin restricciones y cuenta con características interesantes a tener en cuenta:

Es modular - así como Postfix, qmail está compuesto de un set de programas, cada uno con un trabajo específico y las interfaces entre cada una de las partes son simples y bien documentadas. Esto hace a qmail flexible, permitiendo realizar substituciones propias de cada una de los componentes si así se requiere.

A diferencia de Postfix, la configuración también es modular y cada archivo de configuración tiene un único trabajo (ej: el nombre de los dominios locales están en un solo archivo llamado 'locals').

Muchas tareas de configuración pueden automatizarse fácilmente utilizando scripts (que manipulen el archivo simplemente con los comandos echo y cat)

Es seguro - fue diseñado para ser seguro, no solo el servidor no confía del mundo exterior sino que los distintos módulos del mismo servidor no confían entre ellos. Partes diferentes del sistema corren con diferentes usuarios no privilegiados (“qmaild”, “qmailr”, “qmailq”, etc.).

Provee mecanismos para correr en sistemas de pocos recursos - qmail puede configurarse como “mini-qmail”, dicho mecanismo elimina procesos propios del qmail para consumir menos recursos, dicha configuración de mini-qmail utiliza un protocolo llamado QMTP (Quick Mail Transfer Protocol), en lugar de utilizar el estándar SMTP, dicho protocolo fue diseñado para servidores de conexiones intermitentes o discadas. Otra característica para ahorro de recursos es que minimiza el uso de un DNS. El autor de Qmail asegura que en tests realizados en un PC Pentium con BSD/OS, Qmail puede distribuir 200000 mensajes por día y en el envío qmail puede enviar simultáneamente hasta 20 mensajes.

Provee los métodos para remplazar de forma fácil a Sendmail - si bien el reemplazo de Sendmail no es tan directo como en Postfix o Exim, Qmail provee un componente para que sea linkeado como el comando sendmail y también provee de instrucciones paso a paso para realizar el upgrade desde sendmail y describe las mejoras visibles.

Soporta

Entrega en casillas de formato Maildir y Mbox
Enmascaramiento de usuarios y hostnames
Usuarios virtuales
Dominios virtuales
SMTP AUTH ( métodos Login/Plain/CRAM-MD5)
Sesiones encriptadas vía TLS
LDAP y MySQL
Ipv6
Cuota de usuario
Consultas a Base de Datos de listas negras y blancas de clientes SMTP.
Control por host de SMTP Relay
Mucho de las características de qmail (SMTP AUTH, TLS, Ipv6, cuota de usuario, LDAP y MySQL) son parches o addons de usuarios no están en la implementación original de Qmail.



##WEBMAIL

Webmail, correo electrónico de sitio web, correo basado en web o correo web, es un servicio que permite acceder a tu cuenta de correo electrónico a través de una página web utilizando un navegador y sin descargar los mensajes al propio ordenador.

Este servicio es muy útil, ya que puedes leer, enviar y organizar tu correo electrónico desde cualquier ordenador, desde cualquier parte del mundo, con conexión a Internet.

La privacidad de los usuarios de webmail se lleva a cabo mediante la utilización de nombres de usuario y contraseña únicos.

Los principales servidores de webmail son:

* hotmail

* gmail

* yahoo

***Ventajas de webmail***

* Los mensajes pueden leerse, escribirse y enviarse desde cualquier lugar con un explorador y conexión a Internet.

* Los mensajes no tienen que descargarse al ordenador.

* Las cuentas de correo pueden crearse fácilmente, lo que permite crear cuentas para uso anónimo fácilmente.

***Desventajas de webmail***

* El usuario tiene que estar conectado a Internet mientras lee y escribe los mensajes.

* Los servidores de webmail comerciales normalmente ofrecen espacio limitado para el almacenamiento de los mensajes y muestran propaganda en los mensajes

* No se pueden guardar los mensajes en el disco duro.

* Cuando la conexión a Internet es lenta, puede ser difícil enviar los mensajes.

* Los mensajes enviados utilizando webmail son unas veinte veces más grandes, ya que el mensaje se envuelve en código html, por lo que hace más lento su uso.