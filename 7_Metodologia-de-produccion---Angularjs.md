# Tips y consideraciones a tener en cuenta

Para evitar la conglomeracion de varios problemas se debe tener en cuenta:
### En el caso de agregar un nuevo modulo:
  * Crear un script solo con la creacion de dicho modulo.
  * A la hora de crear controllers, service y demas componentes propias de ese modulo hacer que estos hagan referencia al modulo ya creado.
### En el caso de crear un componente en particular (controller, service, etc):
  * Antes de emplearlo en injection de dependencias, solo injectarlo, incorporar dicha dependencia pero no usar sus metodos o variables (para minimizar el rango de error en el caso de una falla) y desplegar la aplicacion para ver su funcionamiento.
  * Para la creacion de cualquier script que se emplee en la aplicacion se debe incluir dicho archivo en el index.html.
  * Al incluir los scripts en el index.html se debe tener en cuenta que puedan existir dependencias entre los modulos. Esto puede culminar en problemas a la hora del despliegue, de la injeccion de depencias de los modulos.
