![Alt text](ciclovias)

El diagrama de la Base de Datos muestra las siguientes Entidades:

* Centralities (Centralidades): muestra los datos referidos a Centralidades, que son puntos de interés para los ciclistas. En ellos se destacan establecimientos educativos, farmacias, etc. 
Los datos que representan, son el nombre, dirección, ubicación geográfica.

* Zones (Zonas): muestra los datos referidos a las Zonas que esta delimitada la ciudad de Puerto Madryn. 
Los datos que representan, son el nombre, dirección, puntos que delimitan la extensión de una zona.

* Roads (Calles): muestra los datos referidos a las calles de la ciudad de Puerto Madryn. 
Los datos que representan, son el nombre y los puntos de todas las esquinas referidas a esa calle.

* Trips (Recorridos): muestra los datos referidos a los Recorridos realizados por los ciclistas en la ciudad de Puerto Madryn. 
Los datos que representan, son el nombre, descripción, usuario, tiempo del recorrido, distancia, el recorrido que realiza (Linestring), y una referencia al datalog.

* Journeys (Trayectos): representación de los trayectos en linea recta que unidos forman un Recorrido.
Los datos que representan, son el nombre, descripción, usuario, ponderación, la linea del trayecto realizado (Linestring).

* Names: representación de ciclistas ficticios que realizan Recorrido generados en la ciudad.
Representa el nombre.

**Nota:** Las siguientes tablas no forman parte de la aplicación sino que forman parte del entorno de la misma:
- Users.
- Spatial_ref_sys.
- Migrations.
- Password_resets.
