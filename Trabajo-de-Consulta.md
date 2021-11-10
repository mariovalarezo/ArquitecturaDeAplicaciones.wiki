## Que es un estilo arquitectónico
 Un "estilo" en arquitectura de software es un conjunto de decisiones de diseño que son aplicables a un contexto de desarrollo especifico, su función es establecer decisiones de diseño de un sistema a ese contexto y plantear como objetivo ciertas cualidades para el sistema resultante. 

Entre sus características están:
 
* Establecer un vocabulario común, aquí se especificarán los nombres de los componentes y conectores.
* Establecer un conjunto de reglas de comunicación.  
* Definir una semántica para las reglas de composición de elementos.
* Permitir analizar los sistemas construidos

## Estilo arquitectónico basado en componentes
Esta arquitectura se enfoca en la descomposición del diseño en componentes funcionales o lógicos que expongan interfaces de comunicación bien definidas. Esto provee un nivel de abstracción mayor que los principios de orientación por objetos y no se enfoca en asuntos específicos de los objetos como los protocolos de comunicación y la forma como se comparte el estado.

Entre sus características están:

• Es un estilo de diseño para aplicaciones compuestas de componentes individuales.

• Pone énfasis en la descomposición del sistema en componentes lógicos o funcionales que tienen interfaces bien definidas.

• Define una aproximación de diseño que usa componentes discretos, los que se comunican a través de interfaces que contienen métodos, eventos y propiedades.


## Estilo orientado a servicios 
La arquitectura orientada a servicios es un estilo arquitectónico para la construcción de aplicaciones en base a servicios disponibles. Esta permite unir los objetivos de negocio con la infraestructura IT, alineando así las capacidades IT con las metas de la organización. 

Entre sus características están:


* Su flexibilidad, debido a que permite la reutilización.
* Su versatilidad, debido a que permite que los servicios puedan ser consumidos por clientes en aplicaciones de negocio externas.
* Sus posibilidades, debido a que optimizan el trabajo con datos y su coordinación.  

## Microservicios 
Los microservicios son estilo arquitectónico donde el software esta compuesto por pequeños servicios independientes que se comunican a través de API bien definidas. Las arquitecturas de microservicios hacen que las aplicaciones sean más fáciles de escalar y más rápidas de desarrollar.

Entre sus características están:

* Autónomos: Cada servicio en una arquitectura de microservicios se puede desarrollar, implementar, operar y escalar sin afectar el funcionamiento de otros servicios. Cualquier comunicación entre componentes ocurrirá mediante las API.
* Especializados: Cada servicios estará diseñado par un con junto de capacidades y se enfocaran únicamente en resolver el problema especifico al cual fueron asignados. 