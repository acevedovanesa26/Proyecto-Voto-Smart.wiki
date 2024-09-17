## Editar Candidato

| Campo| Información|
| -----| ---- |
| Autor | @usuario - 12/09/2024|
| Nombre |Editar Candidato|
| Descripción |Modificar los detalles de un candidato antes de que inicie la elección|
| Datos salida|N/A|
| Actor |Administrador/a|
| Requerimiento  base  | < < Código de requerimiento asociado > >|
| Precondiciones  |La elección no debe haber comenzado|
| Postcondiciones |Los datos del candidato son actualizados en la base de datos|
| Mockup||

## Flujo

| Actor | Sistema|
| -----| ---- |
|Selecciona un candidato de la lista|Muestra los detalles actuales del candidato|
|Edita los detalles del candidato|Actualiza los datos del candidato en el sistema|
|Confirma los cambios realizados|Los cambios son guardados en la base de datos|


## Excepciones

| Paso | Solución|
| -----| ---- |
|Datos no válidos|Muestra un mensaje de error y solicita corrección|
|La elección ha comenzado|Muestra un mensaje de error y evita la edición|
