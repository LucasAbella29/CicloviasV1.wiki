# Definicion de abordaje del problema
Se utilizara una extension de Laravel creada en GitHub para el manejo de los puntos.}

# Extension a utilizar
La extension de llama [Laravel postgis extension](https://github.com/njbarrett/laravel-postgis)

# Requisitos
1. Se debe, dentro del proyecto instalar dicha extension mediante el composer
## composer require phaza/laravel-postgis

2. Se debe agregar una linea dentro de los providers de config/app.php
## 'Phaza\LaravelPostgis\DatabaseServiceProvider',

3. Se requiere la instalacion de la base de datos PostgreSQL y su extension para PHP.
## sudo apt-get install postgresql-9.4
## sudo apt-get install pgadmin3
## sudo apt-get install php7.0-pgsql