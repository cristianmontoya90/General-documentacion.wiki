Este articulo pretende explicar los pasos que se deben tener presente al momento de configurar un certificado SSL con Let's encrypt en una instancia ubuntu alojada en AWS-EC2 con Apache.

Requisitos:
1. Tener una instacia con apache instalaod.
2. Tener un dominio o subdominio publico apuntando a la IP de la instacia donde tenemos el apache.
3. Tener en el servidor una aplicativo o pagina de prueba (hola mundo)

Pasos:
En la instacia debemos instalar "certbot" mediante el gestor de paquetes que utilicemos, en mi caso estoy trabajndo con ubuntu para lo cual corri los siguientes comandos.

$ sudo apt-get update
$ sudo apt-get install software-properties-common
$ sudo add-apt-repository ppa:certbot/certbot
$ sudo apt-get update
$ sudo apt-get install python-certbot-apache 

Para probar si "certbot" quedo instalado podemos utilizar el comando

$ certbot --version

Luego procedemos a instalar el certificado para nuestro sitio, para esto debemos tener presentte el nombre de dominio o subdominio que vamos a utilizar ya que al instalar el certificado se realiza una verificacion.

$ certbot certonly -w /var/www/let.cdmapps.com -d let.cdmapps.com -d www.let.cdmapps.com

Cuando la ejecucion de dicho comando termina en la carpeta "/etc/letsencrypt/live/" va a crear una carpeta con el nombre de dominio que ingresaste y donde de esta se encuentran dos archivos ".pem" que necesitas para configurar el certificado en tu servidor.
En mi caso el dociminio que voy a utilizar es "let.cdmapps.com" y el psth "/var/www/let.cdmapps.com" es un virtualhost donde tengo almacenado mi aplicativo de pruebas. La siguiente es la configuracion de mi virtualhost.

<VirtualHost *:80>
        ServerAdmin cristianmontoya90@.com
        ServerName let.cdmapps.com
        SetEnv APPLICATION_ENV production
        ServerAlias www.let.cdmapps.com
        DocumentRoot /var/www/let.cdmapps.com
        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
<VirtualHost *:443>
        ServerAdmin cristianmontoya90@.com
        ServerName let.cdmapps.com
        SetEnv APPLICATION_ENV production
        ServerAlias www.let.cdmapps.com
        SSLEngine on
        SSLCertificateFile /etc/letsencrypt/live/let.cdmapps.com/fullchain.pem
        SSLCertificateKeyFile /etc/letsencrypt/live/let.cdmapps.com/privkey.pem
        DocumentRoot /var/www/let.cdmapps.com
        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

Para finalizar se debe reiniciar el servidor.

Enlaces de referencias:
https://www.digitalocean.com/community/tutorials/como-configurar-virtual-hosts-de-apache-en-ubuntu-16-04-es
https://certbot.eff.org/lets-encrypt/ubuntubionic-apache

