
    # instalar Apache
    $ sudo apt-get install apache2

    # instalar Mysql 
    $ sudo apt-get install mysql-server
    $ sudo apt-get install libapache2-mod-auth-mysql
    $ sudo apt-get install php5-mysql

nota: se pordria instalar todo los paquetes en una misma linea ej.sudo apt-get install mysql-serve libapache2-mod-auth-mysql php5-mysql
   
    # Configuar Mysql seguro en ubuntu server (opcional)
    $ sudo /usr/bin/mysql_secure_installation

    # instalar Php
    $ sudo apt-get install php5 libapache2-mod-php5 php5-mcrypt

    # crear directorio para comprobar que funciona php
    $ sudo nano  index.html en /var/www/html

![texto que hay que poner comprobar en el navegador que esta correctamente instalado] (http://grabilla.com/05119-f053b692-1c31-493e-8d7f-2b8306c7f303.png)
    
![](http://grabilla.com/05119-c4a35ed8-0ff8-4ae2-93d4-09b47e58b239.png)


    # modulos adicionales que tenemos en php5
    $ sudo apt-cache search php5-

    # instalar  modulo sqlite ( es una librería escrita en lenguaje C que implementa un manejador de base de datos  SQL.Los programas que se enlacen con la librería SQLite pueden tener acceso a una base de datos SQL, sin tener que ejecutar un programa de RDBMS separado...
    $ sudo apt-get install sqlite



    
     



   
   


    