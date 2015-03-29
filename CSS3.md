Existen varios métodos para seleccionar cuáles elementos HTML serán afectados por las reglas CSS:

* referencia por la palabra clave del elemento
* referencia por el atributo **id**
* referencia por el atributo **class**

Al declarar las reglas CSS utilizando la palabra clave del elemento afectamos cada elemento de la misma clase en el
documento. Por ejemplo, la siguiente regla cambiará los estilos de todos los elementos < p >: ej:
p { font-size: 20px }.

El atributo **id** es como un nombre que identifica al elemento. Esto significa que el valor de este atributo no puede ser
duplicado. Este nombre debe ser único en todo el documento.
Para referenciar un elemento en particular usando el atributo **id** desde nuestro archivo CSS la regla debe ser declarada
con el símbolo # al frente del valor que usamos para identificar el elemento:
ej:
 #texto1 { font-size: 20px }.

La mayoría del tiempo, en lugar de utilizar el atributo id para propósitos de estilos es mejor utilizar **class**. Este atributo es
más flexible y puede ser asignado a cada elemento HTML en el documento que comparte un diseño similar:
ej:
 .texto1 { font-size: 20px }

***Expresiones regulares para reconocer sectores***

![](http://grabilla.com/05313-4e83d714-3ce2-4865-8255-0d705f0378ca.png)

* La regla con el selector ^= será asignada a todo elemento <p> que contiene un atributo name con un valor
comenzado en “mi” (por ejemplo, “mitexto”, “micasa”).
* La regla con el selector $= será asignada a todo elemento <p> que contiene un atributo name con un valor
finalizado en “mi” (por ejemplo “textomi”, “casami”).
* La regla con el selector *= será asignada a todo elemento <p> que contiene un atributo name con un valor que
incluye el texto “mi” (en este caso, el texto podría también encontrarse en el medio, como en “textomicasa”).

***clase nth-child()***

La pseudo clase nth-child() nos permite encontrar un hijo específico. Esto significa que todos ellos tienen el mismo padre.Lo que esta pseudo clase está realmente indicando es algo como: “el hijo en la posición…” por lo que el
número entre paréntesis será el número de la posición del hijo, o índice

es posible asignar estilos a todos los elementos creando una regla para cada
uno de ellos ejemplo:

![](http://grabilla.com/05313-3c84f4bc-97e5-43ef-9d6e-d215e20eda51.png)

resultado:

![](http://grabilla.com/05313-203ce451-50d7-4ae7-b086-aacb99bb7300.png)

Tambien se podria aplicar **nth-child(odd)** que seria para todos los hijos que sean impares.

Y para **nth-child(even)** que seria para todo los hijos que sean pares.

o tambien **first-child**, para el primer hijo
**last-child**, para el ultimo y  **only-child**,  para el unico hijo. 


La propiedad **font**, asignada a los elementos < h1 > y < h2 >  nos permite declarar todos los estilos para
el texto en una sola línea. Las propiedades que pueden ser declaradas usando font son: ***font-style, font-variant,
font-weight, font-size/line-height, y font-family*** en este orden. Con estas reglas estamos cambiando el grosor,
tamaño y tipo de letra del texto dentro de los elementos < h)1> y < h2 > a los valores que deseamos.

![](http://grabilla.com/0531d-ab0524ef-d53c-4a61-9883-8fbcc2f8a2fa.png)

La propiedad ***padding*** trabaja exactamente como **margin**. Cuatro valores pueden ser
especificados: superior, derecho, inferior, izquierdo, en este orden. Si solo declaramos un valor, el mismo será
asignado para todos los espacios alrededor del contenido del elemento. Si en cambio especificamos dos valores,
entonces el primero será asignado como margen interno de la parte superior e inferior del contenido y el segundo valor
será asignado al margen interno de los lados, izquierdo y derecho.

Dentro de la barra de navegación hay una lista creada con las etiquetas < ul > y < li >. Por defecto, los ítems de una lista
son posicionados unos sobre otros. Para cambiar este comportamiento y colocar cada opción del menú una al lado de la
otra, referenciamos los elementos < li > dentro de este elemento < nav > en particular usando el selector #menu li, y luego
asignamos a todos ellos el estilo ***display: inline-block*** para convertirlos en lo que se llama cajas inline. A diferencia de
los elementos  block, los elementos afectados por el parámetro ***inline-block*** estandarizado en CSS3 no generan ningún
salto de línea pero nos permiten tratarlos como elementos block y así declarar un valor de ancho determinado. Este
parámetro también ajusta el tamaño del elemento de acuerdo con su contenido cuando el valor del ancho no fue
especificado.
En esta última regla también eliminamos el pequeño gráfico generado por defecto por los navegadores delante de cada
opción del listado utilizando la propiedad ***list-style***.

![](http://grabilla.com/0531d-5ae09197-d58b-4477-89a0-e2814f76eda6.png)


La propiedad de CSS ***float*** es una de las propiedades más ampliamente utilizadas para aplicar el Modelo de Caja
Tradicional. Hace que el elemento flote hacia un lado o al otro en el espacio disponible. Los elementos afectados por ***float***
actúan como elementos  block (con la diferencia de que son ubicados de acuerdo al valor de esta propiedad y no el flujo
normal del documento). Los elementos son movidos a izquierda o derecha en el área disponible, tanto como sea posible,
respondiendo al valor de ***float***.

La propiedad ***float*** mueve la caja al espacio disponible del lado especificado por su valor,
**width** asigna un tamaño horizontal y **margin**, por supuesto, declara el margen del elemento