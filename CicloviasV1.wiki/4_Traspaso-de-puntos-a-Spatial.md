# Definicion de abordaje del problema
Se utilizara una extension de Laravel creada en GitHub para el manejo de los puntos.

# Extension a utilizar
La extension de llama [Laravel postgis extension](https://github.com/njbarrett/laravel-postgis)

# Requisitos
1. Se debe, dentro del proyecto instalar dicha extension mediante el composer
```shell
composer require phaza/laravel-postgis # Se instala la extension dentro del proyecto.
```

2. Se debe agregar una linea dentro de los providers de config/app.php
```php
'Phaza\LaravelPostgis\DatabaseServiceProvider', // Se agrega como parte del array "providers".
```

3. Se requiere la instalacion de la base de datos PostgreSQL y su extension para PHP.
```shell
sudo apt-get install postgresql-9.4 #Se instala postgre.
sudo apt-get install pgadmin3 # Se intala la interfaz grafica de postgre.
sudo apt-get install php7.0-pgsql # Se instala la extension de PHP correspondiente.
```

4. Se debe configurar el usuario dentro de la base de datos.
```shell
sudo -u postgres -i # Esto hace que el usuario cambie a postgre dentro del terminal.
psql # Se abre la linea de comandos de la base de datos.
```
```plsql
CREATE USER admin WITH PASSWORD 'admin'; --Se crea el usuario admin.
ALTER USER admin WITH SUPERUSER; --Se establecen permisos de superusuario para admin.
```

5. Se configura la interfaz grafica de PostgreSQL.
- Se debe ir a nueva conexion.
- Dentro del cuadro emergente, se le pone un nombre cualquiera (por ejemplo: "Conexion1", se especifica el host (localhost), se deja el puerto por defecto (5432), se especifica el nombre de usuario (admin) y la contraseña (admin).

6. Se crea una nueva base de datos para utilizar (interfaz grafica).

7. Se configura laravel para utilizar postgre (archivo .env).
```shell
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=<nombre_base_datos>
DB_USERNAME=admin
DB_PASSWORD=admin
```

8. Se activa postgis dentro de la base de datos.
```plsql
CREATE EXTENSION postgis;
```
NOTA: si al ejecutar la query salta el siguiente error: 'could not open extension control file "/usr/share/postgresql/9.3/extension/postgis.control" ', instalar los siguientes paquetes: 'postgis postgresql-9.3-postgis-2.1'.

NOTA2: Si laravel devuelve al revez las coordenadas en algún geometry

```plsql
ALTER TABLE trips
  ALTER COLUMN geom TYPE geography(LineString,4326)
  USING ST_FlipCoordinates(
    geom::geometry)::geography(LineString,4326);
```

# Crear un modelo y una migracion utilizando el geo-punto.
1. Primero se necesita cambiar el Blueprint incluido por defecto, por el que incluye la extension.
```php
use Phaza\LaravelPostgis\Schema\Blueprint;
```
