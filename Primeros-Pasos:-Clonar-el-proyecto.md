# Clonado del proyecto

1. Se clona el proyecto.
```shell
git clone https://github.com/LucasAbella29/CicloviasV1.git
```

2. Nos metemos a la carpeta del proyecto clonado y actualizamos las dependencias:
```shell
composer update
```

3. Se cambia el permiso de la carpeta "storage"
```shell
sudo chmod -R 777 storage
```

4. Se cambia el permiso de la carpeta "bootstrap/cache".
```shell
sudo chmod -R 777 bootstrap/cache
```

5. Se debe crear el archivo .env que es ignorado por el git. Para eso hay que duplicar el archivo que se llama ".env.example" y renombrarlo como .env.
```shell
cp .env.example .env
```

6. Luego se ejecutan los comandos:
```php
php artisan key:generate
```
```php
php artisan config:clear
```

## Instalación de librerías webs.

Se utiliza Bower para la instalación de librerías web necesarias para el proyecto. El archivo bower.json define las versiones y para instalar las librerías hay que ejecutar el comando donde se encuentra el archivo bower.json 

```shell
cd public/js/assets/libs/ bower install
```
