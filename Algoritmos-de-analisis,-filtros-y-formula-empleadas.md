# Algoritmo de recorridos mas frecuentes

Dado un conjunto de recorridos recibidos, ya sea obtenido desde la base de datos o de un conjunto preseleccionado, dicho algoritmo se encargara de realizar el analisis correspondientes para determinar los trayectos similares entre todo el conjunto y ponderar cada uno de los mismos, asignandole un peso mediante una fórmula determinada.

## Fórmula de ponderación

Para determinar el peso de cada trayecto, se tendrán en cuenta:
* Frecuencia de uso: la cantidad de veces que se realizó el trayecto
* Usuarios distintos: la cantidad de distintos usuarios que recorren ese trayecto

