## Eliminar Elección

| Campo| Información|
| -----| ---- |
| Autor | @usuario - 12/09/2024|
| Nombre |Eliminar Elección|
| Descripción |Permitir al Administrador/a eliminar una elección si esta aún no ha comenzado|
| Datos salida|N/A|
| Actor | Administrador/a|
| Requerimiento  base  |RQ-02|
| Precondiciones  |La elección no debe haber comenzado|
| Postcondiciones |La elección es eliminada permanentemente del sistema|
| Mockup| |

## Flujo

| Actor | Sistema|
| -----| ---- |
|1. Selecciona una elección|2. Muestra la opción para eliminar la elección|
|3. Confirma la acción de eliminación|4. Elimina la elección del sistema|
|5. La elección es eliminada del sistema|6. La eliminación es confirmada|


## Excepciones

| Paso | Solución|
| -----| ---- |
|1. La elección ya ha comenzado|2. Muestra un mensaje de error y evita la eliminación|
|3. La elección no existe|4. Muestra un mensaje de error|
