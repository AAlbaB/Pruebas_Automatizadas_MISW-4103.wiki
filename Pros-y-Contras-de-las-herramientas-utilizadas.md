# Pruebas E2E con Cypress

### PROS
* Fácil de instalar y empezar a automatizar. 
* Registro de todas las acciones realizadas para facilitar el debugging de las pruebas.
* Toma de screenshots y video de las pruebas.
* Utilización del dashboard que brinda ventajas para  realizar reportes de las pruebas. 
* Buena cantidad de documentación.
* Posee espera automática.

### CONTRAS
* El dashboard tiene ciertas restricciones
* No es recomendable usar el patrón Page Object Model
* Únicamente es soportado en JavaScript.
* No soporta ejecución remota.

# Pruebas E2E con Kraken

### PROS
* Permite reproducir al tiempo varios escenarios de prueba, permitiendo así simular interacción entre varios usuarios.
* Permite enviar y recibir señales.
* Permite inducir aleatoriedad sobre los eventos. De esta manera se evita el sesgo en las pruebas
* Permite especificar datos relevantes para la prueba, como por ejemplo credenciales
* Permite la interacción con varias 
* Registro en el log de todas las acciones realizadas para facilitar el debugging de las pruebas.
* Registro de snapshoots de las pruebas
* Utilización de cucumber para estructurar las pruebas
* Utilización del patrón given-when-then para estructurar las pruebas
* Es gratuito


### CONTRAS
* Las funcionalidades se limitan a lo que los usuarios pueden hacer en la aplicación, pues opera con modalidad de caja negra
* No graba video de las pruebas realizadas
* Al realizar varios escenarios de prueba, se dificulta estructurar cada uno en un archivo
* Si el escenario de pruebas es muy largo, puede producir un error de timeout

