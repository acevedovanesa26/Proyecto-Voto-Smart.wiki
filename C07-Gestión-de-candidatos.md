## Eliminar Candidato

| Campo| Información|
| -----| ---- |
| Autor |@usuario - 12/09/2024|
| Nombre |Eliminar Candidato|
| Descripción |Eliminar a un candidato de la lista antes de que inicie la elección|
| Datos salida|N/A|
| Actor |Administrador/a|
| Requerimiento  base  |RQ-03|
| Precondiciones  |La elección no debe haber comenzado|
| Postcondiciones |El candidato es eliminado de la lista de la elección|
| Mockup| |

## Flujo

| Actor | Sistema|
| -----| ---- |
|1. Selecciona un candidato de la lista|2. Muestra la opción para eliminar al candidato|
|3. Elimina al candidato seleccionado|4. Elimina el candidato de la base de datos|
|5. Confirma la acción de eliminación|6. La eliminación es confirmada|


## Excepciones

| Paso | Solución|
| -----| ---- |
|1. La elección ha comenzado|2. Muestra un mensaje de error y evita la eliminación|
|3. El candidato no existe|4. Muestra un mensaje de error|