# Puntos a favor y en contra de herramientas de automatización de pruebas

## Puntos a favor

### Kraken

* Es una herramienta que permite ejecutar pruebas, tener un buen resultado de cada uno de los escenarios configurados.
* Permite configurar escenarios de manera independiente, sus pasos y resultados.
* El reporte en HTML da información relacionada al flujo de ejecución, en donde se pueden observar screenshots.
* En el reporte permite ver configuración del navegador y detalle en tiempos de ejecución de la prueba.
* Permite manejar Given When Then y objectPage, de esta manera se pueden aislar los componentes de ejecucion y las instrucciones en las pruebas.
* Se pueden generalizar pasos para ser usados en diferentes escenarios.
* Requiere de conocimientos basicos en JavaScript y Cucumber.

### Playwright

* Fácil instalación, ya que solo requiere de declarar las dependencias e instalarlas mediante línea de comando.
* Posee herramienta de debug, que te permite tener en tiempo real el paso a paso del script y analizar los valores del estado.
* Integración nativa con javascript, lo que permite utilizar javascript vanilla o typescript en caso se requiera utilizar programación orientada a objetos.
* Permite ejecución de pruebas en modo headless browser.
* Ejecución nativa rápida.

## Puntos en contra

### Kraken

* La información de instalación en el sitio no es muy clara.
* El tamaño de pantalla en donde se ejecuta la prueba puede afectar el resultado esperado.
* Las ejecuciones de los escenarios configurados (file.feature) no se pueden ordenar.
* En ocasiones los errores al ejecutar pruebas no son del todo claros. EJ: Al tener error de sintaxis en .feature
* Los errores en ejecución de escenarios son bloqueantes para todo el flujo de escenarios creados.

### Playwright

* Requiere configuración de browser para que los errores de tamaño de pantalla no sean un bloqueante.
* No graba video del flujo realizado.
* Su integración con otros frameworks de pruebas como Jest pueden hacer lentas las ejecuciones.

