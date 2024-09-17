## Añadir Candidato

| Campo| Información|
| -----| ---- |
| Autor | @usuario - 12/09/2024|
| Nombre |Añadir Candidato|
| Descripción |Permitir al Administrador/a agregar nuevos candidatos a una elección antes de su inicio|
| Datos salida|N/A|
| Actor |Administrador/a|
| Requerimiento  base  | < < Código de requerimiento asociado > >|
| Precondiciones  |La elección debe estar creada y no haber comenzado|
| Postcondiciones |El candidato es añadido a la lista de la elección|
| Mockup||

## Flujo

| Actor | Sistema|
| -----| ---- |
|Selecciona la opción de añadir candidato|Muestra el formulario para añadir un nuevo candidato|
|Proporciona los detalles requeridos del candidato|Añade el candidato a la base de datos|
|Confirma la acción|El candidato es agregado a la lista de la elección|


## Excepciones

| Paso | Solución|
| -----| ---- |
|Datos requeridos no ingresados|Muestra un mensaje de error y solicita ingreso de datos|
|Número de candidatos excede el límite|Muestra un mensaje de error y evita añadir más candidatos|
