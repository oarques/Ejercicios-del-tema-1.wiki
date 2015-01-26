     $ sudo apt-get install vsftpd

     $ sudo cp /etc/vsftpd.conf /etc/vsftpd.old # "copia de seguridad"

Editar /etc/vsftpd.conf y cambiar las siguientes lineas:


     # desconectar usuario anonimo    
***anonymous_user=No***

     # los usuarios pueden escribir
***write_enable=YES***

     # los usuarios solo ven su ventana
***local_umask=022***

     # solo accede a su carpeta personal
***chroot_local_user=NO***

     # permiso para conectar a los usuarios locales
***local_enable=YES***


REINICIAR SERVIDOR

     $ sudo /etc/init.d/vsftpd restart
     $ sudo service vsftpd restart ( si no funciona el anterior )
