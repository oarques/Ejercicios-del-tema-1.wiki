### Para saber configuar el wire mail smtp pincha [aqui](https://processwire.com/talk/topic/5704-wiremailsmtp/page-3)


## Copia de seguriad/exportar web


![](http://grabilla.com/05508-89915f58-425b-4f3d-a367-3b7a50c0be03.png)


Descargamos el modulo desde aqui [siteprofileExporter](http://modules.processwire.com/modules/process-export-profile/)


lo instalamos como cualquier modulo.

Vamos a configuración de nuestro processwire.

y en configuracion veremos que hay una pestaña nueva llamada expotersiteprofile la seleccionaremos y
pondremos un nombre y la descargaremos.(nos creara un archivo zip).

## Instalación en servidor ubuntu de PW con Bitnami desde un script.

[script](https://processwire.com/talk/topic/9858-script-to-create-new-pw-in-bitnami-stack/?hl=bitnami)



Pasos a tener en cuenta:

1. Creamos un archivo llamado createWeb.sh y copiamos todo el el script.(donde pone PASSWORD al final del script lo sutituiermos por la de nuestro servidor en esta caso bitanmi.

![](http://grabilla.com/05515-48c33589-167a-4106-8e24-b0077467b852.png)


2. Le damos permisos a al archivo createWeb.sh
3. Creamos nuestra carpeta en el servidor y apuntamos la contraseña que nos generar para la BD.
4. Iremos htdocs y descargaremos y descomprimiremos el processwire y aremos una copia.
5. Remobrar el archivo site-classic por site. recordar el comando es 'mv'.
6. Cambiaremos permisos de intallacion.
7. Renombrar el archivo  htaccess.txt  a .htaccess
8. Ahora iremos a la intalacion Pw desde navegador.WWW.*****/nombreproycto.
9. en la siguiente pantalla introduciremos la contraseña de la BD que nos ha generado antes.Y el nombre de BD que es le nombre del proyecto que le hemos dado , que es el mismo que para usuario BD.

![](http://grabilla.com/05513-5e9eec30-c421-4837-b6b0-d279b4049870.png)

10 . Le daremos nombre de usuario y contraseña para entrar en pw.

11 . Ahora desde el servidor cambiaremos los permisos del config y find como indica las secuencias del script.

![](http://grabilla.com/05513-1847fda2-1d94-4fb9-ae10-a699bc811a57.png)

12 . Entraremos en el servidor en el archivo .htaccess y des-comentaremos la siguiete linea y le pondremos el nombre de nuestro proyecto.

![](http://grabilla.com/05513-f3301b0f-419b-4c27-bf12-6da14cbab59a.png)

En caso de que nos salga el error **This request was aborted because it appears to be forged.** : borrar del servidor  todo lo que hay dentro de las carpetas /cache, /logs, /sessions,



