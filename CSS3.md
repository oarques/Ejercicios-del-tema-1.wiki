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

