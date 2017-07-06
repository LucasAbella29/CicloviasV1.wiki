# Instalación del entorno de despliegue

1. Se realiza la instalación del servidor apache2.
```shell
$ sudo apt-get update
$ sudo apt-get install apache2
```

2. Se realiza la instalación de MySQL.
```shell
$ sudo apt-get install mysql-server libapache2-mod-auth-mysql
$ sudo mysql_install_db
$ sudo /usr/bin/mysql_secure_installation
```

3. Se realiza la instalación de PHP version 7.0.
```shell
$ sudo apt-get install software-properties-common
$ sudo apt-get install python-software-properties
$ sudo apt-get install -y language-pack-en-base
$ sudo LC_ALL=en_US.UTF-8 add-apt-repository ppa:ondrej/php
$ sudo apt-get update
$ sudo apt-get install php7.0
```

3. Se realiza la instalación de la librería de enlace entre MySQL y PHP.
```shell
$ sudo apt-get install php7.0-mysql
```

4. Se realiza una prueba rápida para comprobar que la instalación fue correcta, se debe crear un archivo de código PHP dentro de apache para comprobar que PHP quedo correctamente instalado.
```shell
$ sudo nano /var/www/html/info.php
```
Se le inserta el siguiente codigo:
```php
<?php
    phpinfo();
?>
```
Por ultimo se ejecuta de la siguiente manera:
```shell
http://localhost/info.php
```

5. Se realiza la instalacion de phpmyadmin para la administración rápida de la base de datos mediante una interfaz web.
```shell
$ sudo LC_ALL=en_US.UTF-8 add-apt-repository ppa:nijel/phpmyadmin
$ sudo apt-get update
$ sudo apt-get install phpmyadmin
$ sudo ln -s /usr/share/phpmyadmin /var/www/html/phpmyadmin
```

6. Se agrega PostgreSQL a los repositorios del sistema (ejemplo para Ubuntu).
```shell
$ sudo nano /etc/apt/sources.list.d/pgdg.list
$ deb http://apt.postgresql.org/pub/repos/apt/ trusty-pgdg main
$ sudo apt-get update
```

7. Se realiza la instalacion de la base de datos PostgreSQL y su extensión para PHP.
```shell
$ sudo apt-get install postgresql-9.4 #Se instala postgre.
$ sudo apt-get install php7.0-pgsql # Se instala la extension de PHP correspondiente.
```

8. Se debe configurar el usuario dentro de la base de datos.
```shell
$ sudo -u postgres -i # Esto hace que el usuario cambie a postgre dentro del terminal.
$ psql # Se abre la linea de comandos de la base de datos.
```
```plsql
CREATE USER admin WITH PASSWORD 'admin'; --Se crea el usuario admin.
ALTER USER admin WITH SUPERUSER; --Se establecen permisos de superusuario para admin.
```

9. Se realiza la instalacion del composer.
```shell
$ sudo apt-get install curl php7.0-cli git
$ curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer
$ sudo chown -R $USER $HOME/.composer
```

10. Se instalan extensiones PHP necesarias.
```shell
$ sudo apt-get install php7.0-dom php7.0-mbstring
$ sudo apt-get install php7.0-zip
$ sudo apt-get install php7.0-mcrypt
```

11. Se realiza la instalacion de nodejs y su gestor npm.
```shell
$ sudo apt-get install nodejs-legacy
$ sudo apt-get install npm
```

12. Se realiza la instalacion de el gestor de librerías web bower.
```shell
$ npm install -g bower
```

13. Se realiza la instalacion de la extensión PostGis.
```shell
$ sudo apt-get install -y postgis postgresql-9.3-postgis-2.1
$ apt-get install postgis
```

# Clonado del proyecto

1. Se clona el proyecto.
```shell
$ git clone https://github.com/LucasAbella29/CicloviasV1.git
```

2. Nos metemos a la carpeta del proyecto clonado y actualizamos las dependencias:
```shell
$ composer update
```

3. Se cambian los permisos de la carpeta "storage" y "bootstrap/cache".
```shell
$ sudo chgrp -R www-data storage bootstrap/cache
$ sudo chmod -R ug+rwx storage bootstrap/cache
```

4. Se cambian los permisos de la carpeta "public".
```shell
$ sudo chmod -R +r public
```

5. Se debe crear el archivo .env que es ignorado por el git. Para eso hay que duplicar el archivo que se llama ".env~" y renombrarlo como ".env".
```shell
$ cp .env~ .env
```

6. Luego se ejecutan los comandos:
```shell
$ php artisan key:generate
$ php artisan config:clear
```

7. Se realiza dentro de la carpeta de librerías, la instalacion de las librerías web necesarias:
```shell
$ cd public/js/assets/libs/
$ bower install
```
