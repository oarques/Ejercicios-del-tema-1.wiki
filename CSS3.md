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


### Bordes y Sombras

**border-radius** nos permitira redondear los bordes.

Si todas las esquinas tienen la misma curvatura podemos utilizar un solo
valor. Sin embargo, como ocurre con las propiedades ***margin y padding***, podemos también declarar un valor diferente por
cada una.Recorriendo la caja en dirección de las agujas del reloj, los valores se aplicarán en el siguiente orden: esquina
superior izquierda, esquina superior derecha, esquina inferior derecha y esquina inferior izquierda. Los valores son siempre
dados en dirección de las agujas del reloj, comenzando por la esquina superior izquierda

Al igual que con margin o padding, border-radius puede también trabajar solo con dos valores. El primer valor será
asignado a la primera y tercera equina (superior izquierda, inferior derecha), y el segundo valor a la segunda y cuarta esquina
(superior derecha, inferior izquierda).
También podemos dar forma a las esquinas declarando un segundo grupo de valores separados por una barra. Los
valores a la izquierda de la barra representarán el radio horizontal mientras que los valores a la derecha representan el radio
vertical. La combinación de estos valores genera una elipsis:

![](http://grabilla.com/05406-bcde464d-b6aa-4728-a38d-31469bdb6886.png)

**box-shadow** podremos aplicar sombras a nuestras cajas con una simple linea de codigo:

![](http://grabilla.com/05406-7ef9fdef-7066-4939-82e7-4cf61851e9ef.png)

La propiedad ***box-shadow*** necesita al menos tres valores. El primero,es el color. Este valor fue construido aquí utilizando la función rgb() y números decimales, pero podemos escribirlo en números
hexadecimales también.Los siguientes dos valores, expresados en pixeles, establecen el desplazamiento de la sombra. Este desplazamiento
puede ser positivo o negativo. Los valores indican, respectivamente, la distancia horizontal y vertical desde la sombra al
elemento. Valores negativos posicionarán la sombra a la izquierda y arriba del elemento, mientras que valores positivos
crearán la sombra a la derecha y debajo del elemento. Valores de 0 o nulos posicionarán la sombra exactamente detrás del
elemento, permitiendo la posibilidad de crear un efecto difuminado a todo su alrededor.

Un cuarto valor que se puede agregar a la propiedad ya estudiada es la distancia de difuminación. Con este efecto ahora
la sombra lucirá real.

![](http://grabilla.com/05406-c5f5c407-e9b6-4aa8-9d40-94abfdf9f8c2.png)

Agregando otro valor más en pixeles al final de la propiedad desparramará la sombra. Este efecto cambia un poco la
naturaleza de la sombra expandiendo el área que cubre. A pesar de que no recomendamos utilizar este efecto, puede ser
aplicable en algunos diseños.

El último valor posible para ***box-shadow*** no es un número sino más bien una palabra clave: inset. Esta palabra clave
convierte a la sombra externa en una sombra interna, lo cual provee un efecto de profundidad al elemento afectado.

**box-shadow: rgb(150,150,150) 5px 5px 10px inset;**

IMPORTANTE: Las sombras no expanden el elemento o incrementan su tamaño, por lo que tendrá que controlar
cuidadosamente que el espacio disponible es suficiente para que la sombra sea expuesta y correctamente dibujada en
la pantalla.

**Text-shadow** La propiedad ***box-shadow*** fue diseñada especialmente para ser aplicada en cajas. Si intenta aplicar este efecto
a un elemento <span>, por ejemplo, la caja invisible ocupada por este elemento en la pantalla tendrá una sombra, pero no el
contenido del elemento. Para crear sombras para figuras irregulares como textos, existe una propiedad especial llamada
***text-shadow***

![](http://grabilla.com/05406-f31d9201-ab4a-425d-aa19-237eef613aba.png)

Los valores para ***text-shadow***son similares a los usados para ***box-shadow***. Podemos declarar el color de la sombra, la
distancia horizontal y vertical de la sombra con respecto al objeto y el radio de difuminación.

ej:una sombra azul fue aplicada al título de nuestra plantilla con una distancia de 3 pixeles y un radio de
difuminación de 5.

![](http://grabilla.com/05406-d1f9567b-cfc9-4afe-a1df-99899eee4ef9.png)