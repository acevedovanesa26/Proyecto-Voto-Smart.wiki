## Visualizar Resultados

| Campo| Información|
| -----| ---- |
| Autor |@usuario - 12/09/2024|
| Nombre |Visualizar resultados|
| Descripción |El Administrador puede acceder a los resultados en tiempo real, mientras que los votantes solo pueden ver los resultados finales después de la elección, con autorización del Administrador|
| Datos de salida| Resultados de la elección|
| Actor |Administrador, Votante|
| Requerimiento  base  |RQ-07|
| Precondiciones  |La elección ha concluido (para los votantes). El Administrador está autenticado (para resultados en tiempo real)|
| Postcondiciones |Los resultados son accesibles según el rol y el estado de la elección|
| Mockup| |

## Flujo

| Actor | Sistema|
| -----| ---- |
|El Administrador accede a la sección de resultados en tiempo real |El sistema muestra los resultados actualizados en tiempo real|
|El Votante accede a la página de resultados finales |El sistema muestra los resultados finales si el Administrador lo permite|


## Excepciones

| Paso | Solución|
| -----| ---- |
|Resultados no disponibles para el votante |El sistema muestra un mensaje de error o notificación|     
