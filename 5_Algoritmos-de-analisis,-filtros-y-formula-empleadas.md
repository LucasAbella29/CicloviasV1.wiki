# Algoritmo de recorridos mas frecuentes

Dado un conjunto de recorridos recibidos, ya sea obtenido desde la base de datos o de un conjunto preseleccionado, dicho algoritmo se encargara de realizar el análisis correspondientes para determinar los trayectos similares entre todo el conjunto y ponderar cada uno de los mismos, asignándole un peso mediante una fórmula determinada.

## Fórmula de ponderación

Para determinar el peso de cada trayecto, se tendrán en cuenta:
* Frecuencia de uso: la cantidad de veces que se realizó el trayecto
* Usuarios distintos: la cantidad de distintos usuarios que recorren ese trayecto

A partir de estos datos se determinan otros 2 factores que influyen en el peso del trayecto (Pt), como lo son:

**_1 - El factor de frecuencia del trayecto (Ff)_**

Que se calcula teniendo en cuenta:
* La frecuencia actual (fa): la cantidad de veces que se realizó el trayecto
* La frecuencia mínima (fmin): la frecuencia mínima del conjunto de recorridos analizado
* La frecuencia máxima (fmax): la frecuencia máxima del conjunto de recorridos analizado
* El rango: que seria la diferencia entre la frecuencia máxima y mínima (fmax - fmin)

**Ff = (fa - fmin)/ rango**

Donde (fa - fmin) > 0 , dado que los trayectos analizados son realizados por lo menos una vez.

**_2 - El factor de usuarios distintos del trayecto (Fu)_**

Que se obtiene a partir de:
* La cantidad de usuarios distintos del trayecto (#u): número de usuarios distintos que realizan el trayecto
* La cantidad de usuarios distintos totales (Ut): cantidad de usuarios distintos del conjunto de recorridos analizado

**Fu = #u / Ut**     

Donde #u > 0 , dado que un trayecto pertenece como mínimo a un usuario.

_**3 -**_ Sin embargo contar con estos 2 factores no es suficiente, puesto que no influyen de igual modo a la hora de ponderar el trayecto, no tienen la misma importancia. Para esto también se establece una importancia para ambos factores (If y Iu).

Donde: If + Iu = 100

Con los datos ya establecidos podemos pasar a la descripción de la fórmula final de ponderación:

**Pt = (If x Ff) + (Iu x Fu)**

Con 10 =< Pt <= 100.

Donde If = 70 e Iu = 30, puesto que consideramos que Ff es más determinante que Fu.

## Función en el Backend

La funcion se encuentra en el archivo "RankingTrips.php" ubicada en "app/Service", y se denomina **_getTramosRanking(idTrips)_**, donde idTrips es un array con los id del conjunto de recorridos.
Esta funcion da como resultado una lista con los tramos interseccion del conjunto.

Cada tramo cuenta con:
* id: identificador del tramo
* geom: geom del tramo
* ranking: representa la ponderacioon del tramo obtenida
* frequency: frecuencia del tramo, cantidad de veces que se realizo el recorrido
* density: densidad del tramo, cantidad de usuarios distintos que pasan por el tramo