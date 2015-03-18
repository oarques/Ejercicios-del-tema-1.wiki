## Etiquetas

***< meta >***

Es la etiqueta que define el juego de caracteres a utilizar para mostrar el documento. Ésta es una
etiqueta < meta > que especifica cómo el texto será presentado en pantalla.

La innovación de este elemento en HTML5, como en la mayoría de los casos, es solo simplificación. La nueva etiqueta
<meta> para la definición del tipo de caracteres es más corta y simple. Por supuesto, podemos cambiar el tipo iso-8859-1
por el necesario para nuestros documentos y agregar otras etiquetas < meta > como description o keywords para definir
otros aspectos de la página web.

Conceptos básicos: lo que llamamos “información adicional” dentro de la cabecera en nuestra descripción previa es
conocido como ***Metadata. Metadata*** es un conjunto de datos que describen y proveen información acerca de otro grupo
de datos. En nuestro ejemplo, ***Metadata*** es la fecha en la cual cada mensaje fue publicado.

[Otros atributos de la etiqueta meta](http://codecriticon.com/html5-meta/)

[Como usar las META etiquetas](http://www.analizosuweb.com/blog/como-usar-las-meta-etiquetas-de-html5/#.VQhmtI5wvQw)

Listado completo [Meta Tags](http://code.lancepollard.com/complete-list-of-html-meta-tags/)


***< nav >***

El elemento < nav > fue creado para ofrecer ayuda para la navegación, como en menús principales o grandes bloques de
enlaces, y debería ser utilizado de esa manera.


Las etiquetas < nav > hay dos elementos que son utilizados para crear una lista. El propósito del elemento < ul > es
definir la lista. Anidado entre las etiquetas < ul > encontramos varias etiquetas < li > con diferentes textos representándolas opciones del menú Las etiquetas < li >, como probablemente ya se ha dado cuenta, son usadas para definir cada ítem de la lista.

Ejemplo de la utilizacion de este item con css.[video](https://www.google.es/url?sa=t&rct=j&q=&esrc=s&source=web&cd=8&cad=rja&uact=8&ved=0CEoQtwIwBw&url=http%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DtH-q7AnPAK0&ei=f3gIVaijDIbrUvKwhLAG&usg=AFQjCNEyGg0YX7JHU-RUn1zu3sYWG_oU4Q&sig2=KmHrfV1YfKZ-Wl6828G0Cg)

Hay atributos globales que tambien se pueden utilizar con < nav > [link](http://www.w3schools.com/tags/ref_standardattributes.asp)


***< article >***

El elemento < article > no está limitado por su nombre (no se limita, por ejemplo, a artículos de noticias). Este elemento
fue creado con la intención de contener unidades independientes de contenido, por lo que puede incluir mensajes de foros,
artículos de una revista digital, entradas de blog, comentarios de usuarios, etc… Lo que hace es agrupar porciones de
información que están relacionadas entre sí independientemente de su naturaleza.

***< hgroup >***

Esta etiqueta fue creada para agrupar las etiqueta < h > y evitar interpretaciones incorrectas por parte de los navegadores.

IMPORTANTE: El elemento < hgroup > es necesario cuando tenemos un título y subtitulo o más etiquetas H juntas en la misma cabecera.

***< mark >***

La etiqueta < mark > fue agregada para resaltar parte de un texto que originalmente no era considerado importante pero ahora
es relevante acorde con las acciones del usuario. El ejemplo que más se ajusta a este caso es un resultado de búsqueda. El
elemento < mark > resaltará la parte del texto que concuerda con el texto buscado:

Ej..< span >Mi < mark >coche< /mark > es rojo< /span >

En el pasado, normalmente obteníamos similares resultados usando el elemento < b >. El agregado de < mark > tiene el
objetivo de cambiar el significado y otorgar un nuevo propósito para éstos y otros elementos relacionados:

* < em > es para indicar énfasis (reemplazando la etiqueta <i> que utilizábamos anteriormente).
* < strong > es para indicar importancia.
* < mark > es para resaltar texto que es relevante de acuerdo con las circunstancias.
* < b > debería ser usado solo cuando no hay otro elemento más apropiado para la situación.


***< time >***

El nuevo elemento < time > para
mostrar la fecha en la que el mensaje fue publicado. El atributo datetime tiene el valor que representa la fecha comprensible
para el navegador (timestamp). El formato de este valor deberá seguir un patrón similar al del siguiente ejemplo: 2011-10-
12T12:10:45. También incluimos el atributo pubdate, el cual solo es agregado para indicar que el valor del atributo
datetime representa la fecha de publicación.

![Ej..](http://grabilla.com/05312-09c6fe08-2316-439d-bbde-f0d7f4b6b6f9.png)

### Referencia rápida

***< header >*** Este elemento presenta información introductoria y puede ser aplicado en diferentes secciones del
documento. Tiene el propósito de contener la cabecera de una sección pero también puede ser utilizado para
agrupar índices, formularios de búsqueda, logos, etc…

***< nav >*** Este elemento indica una sección de enlaces con propósitos de navegación, como menús o índices. No todos
los enlaces dentro de una página web tienen que estar dentro de un elemento <nav>, solo aquellos que forman
partes de bloques de navegación.

***< section >*** Este elemento representa una sección general del documento. Es usualmente utilizado para construir varios
bloques de contenido (por ejemplo, columnas) con el propósito de ordenar el contenido que comparte una
característica específica, como capítulos o páginas de un libro, grupo de noticias, artículos, etc…

***< aside >*** Este elemento representa contenido que está relacionado con el contenido principal pero no es parte del
mismo. Ejemplos pueden ser citas, información en barras laterales, publicidad, etc…

***< footer >*** Este elemento representa información adicional sobre su elemento padre. Por ejemplo, un elemento
***< footer >*** insertado al final del cuerpo proveerá información adicional sobre el cuerpo del documento, como el pie
normal de una página web. Puede ser usado no solo para el cuerpo sino también para diferentes secciones dentro
del cuerpo, otorgando información adicional sobre estas secciones específicas.

***< article >*** Este elemento representa una porción independiente de información relevante (por ejemplo, cada artículo de
un periódico o cada entrada de un blog). El elemento  < article > puede ser anidado y usado para mostrar una lista
dentro de otra lista de ítems relacionados, como comentarios de usuarios en entradas de blogs, por ejemplo.

***< hgroup >*** Este elemento es usado para agrupar elementos H cuando la cabecera tiene múltiples niveles (por ejemplo,
una cabecera con título y subtítulo).

***< figure >*** Este elemento representa una porción independiente de contenido (por ejemplo, imágenes, diagramas o
videos) que son referenciadas desde el contenido principal. Esta es información que puede ser removida sin afectar
el fluido del resto del contenido.

***< figcaption >*** Este elemento es utilizado para mostrar una leyenda o pequeño texto relacionado con el contenido de un
elemento < figure >, como la descripción de una imagen.

***< mark >*** Este elemento resalta un texto que tiene relevancia en una situación en particular o que ha sido mostrado en
respuesta de la actividad del usuario.

***< small >*** Este elemento representa contenido al margen, como letra pequeña (por ejemplo, descargos, restricciones
legales, declaración de derechos, etc…).

***< cite >*** Este elemento es usado para mostrar el título de un trabajo (libro, película, poema, etc…).

***< address >*** Este elemento encierra información de contacto para un elemento < article > o el documento completo. Es
recomendable que sea insertado dentro de un elemento < footer >.

***< time >*** Este elemento se utiliza para mostrar fecha y hora en formatos comprensibles por los usuarios y el navegador.
El valor para los usuarios es ubicado entre las etiquetas mientras que el específico para programas y navegadores
es incluido como el valor del atributo datetime. Un segundo atributo optativo llamado pubdate es usado para
indicar que el valor de datetime es la fecha de publicación.

![](http://grabilla.com/05312-40790192-f169-4671-9eed-5611daeac648.png)