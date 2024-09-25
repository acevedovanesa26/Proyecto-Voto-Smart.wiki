## Editar Elección

| Campo| Información|
| -----| ---- |
| Autor | @usuario - 12/09/2024|
| Nombre | Editar Elección|
| Descripción |Modificar los detalles de una elección ya creada antes de que comience|
| Datos salida| N/A|
| Actor |Administrador/a|
| Requerimiento  base  |RQ-02|
| Precondiciones  | La elección no debe haber comenzado|
| Postcondiciones |Los detalles de la elección son actualizados en el sistema|
| Mockup||

## Flujo

| Actor | Sistema|
| -----| ---- |
|1. Selecciona una elección existente|2. Muestra los detalles actuales de la elección|
|3. Modifica los campos necesarios |4. Actualiza los detalles de la elección en el sistema|
|5. Confirma los cambios|5. Los cambios son guardados en el sistema|


## Excepciones

| Paso | Solución|
| -----| ---- |
|1. La elección ya ha comenzado|2. Muestra un mensaje de error y evita la edición|
|3. Datos no válidos (fechas incorrectas, campos vacíos)|4. Muestra un mensaje de error y solicita corrección|
