# Clonado del proyecto

1. Se clona el proyecto.
```shell
$ git clone https://github.com/LucasAbella29/CicloviasV1.git
```

2. Nos metemos a la carpeta del proyecto clonado y actualizamos las dependencias:
```shell
$ composer update
```

3. Se cambia el permiso de la carpeta "storage"
```shell
$ sudo chmod -R 777 storage
```

4. Se cambia el permiso de la carpeta "bootstrap/cache".
```shell
$ sudo chmod -R 777 bootstrap/cache
```

5. Se debe crear el archivo .env que es ignorado por el git. Para eso hay que duplicar el archivo que se llama ".env.example" y renombrarlo como .env.
```shell
$ cp .env.example .env
```

6. Luego se ejecutan los comandos:
```shell
$ php artisan key:generate
```
```shell
$ php artisan config:clear
```

## Instalación de librerías web's.

1. Se debe incialmente instalar el paquete **npm** de [**Node.JS**](http://nodejs.org/) desde la consola:

```shell
$ sudo apt-get update
```
```shell
$ sudo apt-get install nodejs
```
```shell
$ sudo apt-get install npm
```

2. Se debe realizar la instalacion de [**Bower**](https://bower.io/) para poder realizar la instalacion de las librerias web necesarias dentro del proyecto:

```shell
$ npm install -g bower
```

3. Se realiza dentro de la carpeta de librerias, la instalacion de las librerias web necesarias:

```shell
$ cd public/js/assets/libs/
```
```shell
$ bower install
```
