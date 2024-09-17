## Eliminar Elección

| Campo| Información|
| -----| ---- |
| Autor | @usuario - 12/09/2024|
| Nombre |Eliminar Elección|
| Descripción |Permitir al Administrador/a eliminar una elección si esta aún no ha comenzado|
| Datos salida|N/A|
| Actor | Administrador/a|
| Requerimiento  base  | < < Código de requerimiento asociado > >|
| Precondiciones  |La elección no debe haber comenzado|
| Postcondiciones |La elección es eliminada permanentemente del sistema|
| Mockup| |

## Flujo

| Actor | Sistema|
| -----| ---- |
|Selecciona una elección| Muestra la opción para eliminar la elección|
|Confirma la acción de eliminación|Elimina la elección del sistema|
|La elección es eliminada del sistema|La eliminación es confirmada|


## Excepciones

| Paso | Solución|
| -----| ---- |
|La elección ya ha comenzado|Muestra un mensaje de error y evita la eliminación|
|La elección no existe|Muestra un mensaje de error|
