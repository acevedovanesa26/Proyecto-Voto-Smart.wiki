## Añadir Candidato

| Campo| Información|
| -----| ---- |
| Autor | @usuario - 12/09/2024|
| Nombre |Añadir Candidato|
| Descripción |Permitir al Administrador/a agregar nuevos candidatos ingresando el nombre, una breve descripción y opcionalmente una imagen del candidato a una elección antes de su inicio.|
| Datos salida|N/A|
| Actor |Administrador/a|
| Requerimiento  base  | RQ-03|
| Precondiciones  |La elección debe estar creada y no haber comenzado|
| Postcondiciones |El candidato es añadido a la lista de la elección|
| Mockup||

## Flujo

| Actor | Sistema|
| -----| ---- |
|1. Selecciona la opción de añadir candidato|2. Muestra el formulario para añadir un nuevo candidato|
|3. Proporciona los detalles requeridos del candidato|4. Añade el candidato a la base de datos|
|5. Confirma la acción|6. El candidato es agregado a la lista de la elección|


## Excepciones

| Paso | Solución|
| -----| ---- |
|1. Datos requeridos no ingresados|2. Muestra un mensaje de error y solicita ingreso de datos|
|3. Número de candidatos excede el límite|4. Muestra un mensaje de error y evita añadir más candidatos|
