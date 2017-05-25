# Visión del Proyecto

## Propósito
El propósito de este proyecto es la determinación y visualización de las alternativas más convenientes para la instalación de **ciclovías** en la ciudad de Puerto Madryn, considerando los lugares con mayor afluencia de personas (centralidades), las características de las calles y los recorridos con mayor tránsito ciclista.

## Alcance
El proyecto incluye la generación artificial de datos. En particular, aquellos referidos a recorridos realizados por ciclistas en la ciudad serán generados en forma sintética. Asimismo, el incluye diseño de las estrategias de elección y ponderación de los recorridos más convenientes para la instalación de ciclovías. Por otro lado, contempla la visualización de los recorridos más convenientes en un mapa y con una escala de ponderación clara.

## Restricciones
El proyecto no incluye la captura de datos de ningún tipo ni la formulación de las preguntas que se deben responder a través del sistema.

## Problema
### El problema de:
 determinar las calles para instalar ciclovías
### Afecta a:
 la Municipalidad de Puerto Madryn
### Cuyo impacto es:
un tránsito inseguro para ciclistas, peatones y automovilistas, así como un desaprovechamiento de un nuevo atractivo turístico para la ciudad
### Una solución satisfactoria sería
realizar un análisis automático inteligente basado en diferentes fuentes de información que permita determinar las calles más convenientes para instalar las ciclovías

## Glosario



* **Centralidad**: lugar dentro de una ciudad con gran afluencia de personas.
* **Ciclovía**:  vía o carril, dentro de una calle o avenida, especialmente dedicada para el tránsito ciclista.
* **Trayecto**: es un conjunto mínimo de calles continuadas. El trayecto mínimo por defecto sería de una calle.
* **Recorrido**: Conjunto de trayectos.
* **Ponderación**: factor númerico que afecta a un recorrido y/o trayecto, el cual depende de otros factores (i.e., frecuencia de uso, densidad de ciclistas que lo transitan, etc.)

## Participantes del Proyecto

* Promotor del uso de bicicletas (Director de Juventud, Gonzalo Peña)
* Experto en Urbanismo (Ing. Civil, Ricardo Scorolli)
* Tomador de Decisiones Políticas (Político, Demián Barry)

## Usuarios finales del sistema

* Experto en Urbanismo.
* Político.

## Entorno del sistema
El sistema estará basado en web y tendrá una fuerte componente de información georreferenciada (GIS), con visualización de mapas, capas y datos en los mismos.

## Descripción del producto
El producto a desarrollar consiste en un sistema informático que, en base a diferentes fuentes de información (recorridos, centralidades y calles) de una ciudad, realiza un análisis integrado de esas fuentes, para obtener un conocimiento mayor, que no se encuentra en las mismas. El objetivo principal del análisis es la determinación de las calles más convenientes para instalar ciclovías, lo cual implica responder a otra preguntas previamente como son los trayectos con mayor tránsito ciclista, los que tienen menor, etc.

## Características del sistema

1. Visualizar los recorridos cargados en el sistema en un mapa.
2. Filtrar los recorridos cargados en el sistema de acuerdo a diferentes criterios.
3. Determinar los recorridos más frecuentes.
4. Analizar los recorridos para responder preguntas preestablecidas.
5. Visualizar centralidades en un mapa.
6. Visualizar trayectos más beneficiosos para la instalación de ciclovías, ponderados de acuerdo a su conveniencia.
7. Determinar los trayectos más beneficiosos para la instalación de ciclovías.