# Análisis de estrategia de pruebas planteada

## Limitaciones de estrategia

Los límites establecidos para la estrategia de pruebas se centraron en su presupuesto:

* El talento humano dispuesto. En este caso, 4 Ingenieros Automatizadores Senior, no se piensa ni se desea contratar más personal, esto toma un tiempo no trivial y el cliente ya expresó que no cubriría costos adicionales por servicios externos.
* El tiempo de ejecución. 8 semanas, donde cada Ingeniero invierte 8 horas de trabajo semanal, para un total de 64 horas/hombre, según indicación del cliente.
* El presupuesto para alquilar una instancia de servidor remoto en AWS, para 720 horas de ejecución de código de pruebas de reconocimiento. Total: $218 USD. Si el cliente siente satisfacción con pruebas de reconocimiento al final del proceso, se podría sugerir que comienze a invertir en esta opción.

## Costos adicionales al proyecto

* Nuestra organización cubrirá los 218 USD necesarios para correr la instancia AWS.

## Ventajas y desventajas del proceso de pruebas propuesto

### Ventajas de estrategia

* Es clara y concisa con los objetivos planteados
* Cubre una diversidad de tipos y técnicas de automatización de pruebas por demanda del cliente
* Se ejecuta a lo largo de 2 meses calendario dando oportunidades de mejoras y ajustes según lo vean necesarios los desarrolladores o el mismo cliente

### Desventajas de estrategia

* La franja de tiempo propuesta es demasiado amplia, para la cantidad de esfuerzo dispuesto (8 horas/hombre, con 4 automatizadores dispuestos). Sería bueno considerar o encoger el cronograma, o incrementar las horas de dedicación de los ingenieros automatizadores
* Se depende aun en gran medida de pruebas exploratorias para obtener una documentación de "acercamiento" a la operación actual de Ghost.
* No hubo comunicación con el equipo que desarrolló esta versión de Ghost. Siguiendo principios ágiles esto en el mejor caso hace que se pierdan oportunidades de generación de valor, y en el peor caso se podría estar generando oráculos que no son consistentes con la especificación que siguieron los desarrolladores para la aplicación bajo pruebas