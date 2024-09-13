
## Visualización de Resultados

| Campo| Información|
| -----| ---- |
| Autor |@usuario - 12/09/2024|
| Nombre |Visualizar Resultados|
| Descripción |El Administrador tiene acceso a los resultados en tiempo real, pero los votantes solo pueden visualizar los resultados finales (Visualizar votos por cada candidato, nombre de candidato, después de que la elección haya concluido, siempre y cuando el Administrador lo permita. Esto asegura que los resultados sean confidenciales hasta que se autorice su visualización pública.|
| Actor |Administrador / Votante|
| Requerimiento  base  |RQ-07|
| Precondiciones  |La elección ha terminado y se ha autorizado la visualización|
| Postcondiciones |Resultados visualizados según los permisos establecidos|
| Mockup| |

## Flujo

| Actor | Sistema|
| -----| ---- |
|Accede a la sección de resultados |Muestra resultados en tiempo real o finales|


## Excepciones

| Paso | Solución|
| -----| ---- |
|No hay resultados disponibles |Mostrar mensaje de error "No hay resultados disponibles"|

