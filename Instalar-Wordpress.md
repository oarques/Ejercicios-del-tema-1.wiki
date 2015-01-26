Descargar la ultima version de [wordpress](https://es.wordpress.org/)

copiaremos la carpeta de wordpress con ***Filezila*** a la carpeta que hemos creado de nuestro servidor 

![](http://grabilla.com/0511a-7e8bdcc7-50d1-487d-8b9a-da9e6c272f72.png)


dentro terminar de nuestro servidor previamente abierto con ***ssh*** con el programa ***putty***
comprobamos que esta en nuestra carpeta home y la copiamos a la direcion de html.

* sudo cp -r wordpress4/ /var/www/

una vez copiado en el directorio iremos al navegador colocaremos nuestra ip y la extension /wordpress4
![](http://grabilla.com/0511a-a3c72516-4726-4f7f-9886-7523350e43b1.png)

pondremos el usuario y contraseña y nos saldra la siguiente pantalla:

![](http://grabilla.com/0511a-6663cc30-277a-485a-9d90-07eb0156090d.png)

los que nos indica la siguiente pantalla que hay un problema de permisos que los solucionaremos dando permisos totales a todos los usuario con el siguiente comando (no es recomendable hacer esto ya que se esta abriendo la puerta a todos los usuario)

* sudo chmod 777 -r wordpress4/
