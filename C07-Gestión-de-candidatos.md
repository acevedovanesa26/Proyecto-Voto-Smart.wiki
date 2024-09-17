## Eliminar Candidato

| Campo| Información|
| -----| ---- |
| Autor |@usuario - 12/09/2024|
| Nombre |Eliminar Candidato|
| Descripción |Eliminar a un candidato de la lista antes de que inicie la elección|
| Datos salida|N/A|
| Actor |Administrador/a|
| Requerimiento  base  | < < Código de requerimiento asociado > >|
| Precondiciones  |La elección no debe haber comenzado|
| Postcondiciones |El candidato es eliminado de la lista de la elección|
| Mockup| |

## Flujo

| Actor | Sistema|
| -----| ---- |
|Selecciona un candidato de la lista|Muestra la opción para eliminar al candidato|
|Elimina al candidato seleccionado|Elimina el candidato de la base de datos|
|Confirma la acción de eliminación|La eliminación es confirmada|


## Excepciones

| Paso | Solución|
| -----| ---- |
|La elección ha comenzado|Muestra un mensaje de error y evita la eliminación|
|El candidato no existe|Muestra un mensaje de error|