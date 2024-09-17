## Editar Elección

| Campo| Información|
| -----| ---- |
| Autor | @usuario - 12/09/2024|
| Nombre | Editar Elección|
| Descripción |Modificar los detalles de una elección ya creada antes de que comience|
| Datos salida| N/A|
| Actor |Administrador/a|
| Requerimiento  base  | < < Código de requerimiento asociado > >|
| Precondiciones  | La elección no debe haber comenzado|
| Postcondiciones |Los detalles de la elección son actualizados en el sistema|
| Mockup||

## Flujo

| Actor | Sistema|
| -----| ---- |
|Selecciona una elección existente|Muestra los detalles actuales de la elección|
|Modifica los campos necesarios |Actualiza los detalles de la elección en el sistema|
|Confirma los cambios|Los cambios son guardados en el sistema|


## Excepciones

| Paso | Solución|
| -----| ---- |
|La elección ya ha comenzado|Muestra un mensaje de error y evita la edición|
|Datos no válidos (fechas incorrectas, campos vacíos)|Muestra un mensaje de error y solicita corrección|
