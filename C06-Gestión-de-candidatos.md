## Editar Candidato

| Campo| Información|
| -----| ---- |
| Autor | @usuario - 12/09/2024|
| Nombre |Editar Candidato|
| Descripción |Modificar los detalles de un candidato antes de que inicie la elección|
| Datos salida|N/A|
| Actor |Administrador/a|
| Requerimiento  base  |RQ-03|
| Precondiciones  |La elección no debe haber comenzado|
| Postcondiciones |Los datos del candidato son actualizados en la base de datos|
| Mockup||

## Flujo

| Actor | Sistema|
| -----| ---- |
|1. Selecciona un candidato de la lista|2. Muestra los detalles actuales del candidato|
|3. Edita los detalles del candidato|4. Actualiza los datos del candidato en el sistema|
|5. Confirma los cambios realizados|6. Los cambios son guardados en la base de datos|


## Excepciones

| Paso | Solución|
| -----| ---- |
|1. Datos no válidos|2. Muestra un mensaje de error y solicita corrección|
|3. La elección ha comenzado|4. Muestra un mensaje de error y evita la edición|
