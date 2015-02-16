# Configuración sftp con servidor

 1.  Comenzaremos creando una carpeta  en el servidor en html 

*  ***/var/www/html/nueva carpeta*** (editaremos con nano ***index.php*** para comprobar que funciona)

2. Iremos al navegador [sftp sublimer](http://wbond.net/sublime_packages/sftp/usage) 

* ***installation*** y ***package control*** y copiaremos el text del sublimetext 3

![](http://grabilla.com/05210-94f4e930-bd1b-4a8e-9db6-830f50de3efe.png)

3.  Pegaremos el texto anterior en el ***show console*** que esta en la pestaña de ***view*** en sublimetext

![](http://grabilla.com/05210-61d3594a-83f8-4079-8d04-bc5ebbe5bac1.png)

* En al ventanita de abajo y le daremos a intro. 

1. abriremos el menu de opciones con las teclas ***crtl+shilf+p***

*seleccionaremos la ***package control:install package***

*escribiremos  ***sftp*** y seleccionaremos la 1 primera de ***sftp***

* seleccionaremos sftp/ftp y nos saldra la siguiente pantalla con los siguientes valores:

![](http://grabilla.com/05210-06c15b2e-6428-4a76-b2ef-83946b9e7dfd.png)

Modificaremos:

* ***"upload_on_save"*** de false a true (esto nos va permitir gravar los cambios en el servidor)

* ***"hot"*** donde pondremos la ***ip*** de nuestro servidor

* ***"user"*** nuestro usuario en el servidor

* ***"password"*** nuestro password del servidor (hay que descomentarlo)

* ***"remote_path"*** la ruta donde tengamos la carpeta de nuestro proyecto ***/var/www/html/nombre de carpeta***

le daremos a grabar y nos generara una carpeta llamada ***sftp-config.json***

le daremos los permisos a nuestra carpeta del servidor

seleccionaremos ***sftp/ftp*** upload folder y sincronizaremos con nuestro servidor en ambas direcciones y ya lo tenemos.


