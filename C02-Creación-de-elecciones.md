## Añadir Elección

| Campo| Información|
| -----| ---- |
| Autor | @usuario - 12/09/2024|
| Nombre |Añadir Elección|
| Descripción | Permitir al Administrador/a crear una nueva elección para ser gestionada en la plataforma|
| Datos salida| N/A|
| Actor |Administrador/a|
| Requerimiento  base  | < < Código de requerimiento asociado > >|
| Precondiciones  |El Administrador/a debe estar autenticado|
| Postcondiciones | Se crea una nueva elección en el sistema, opción para añadir candidatos y gestionarla|
| Mockup||

## Flujo

| Actor | Sistema|
| -----| ---- |
|Accede al panel de elecciones|Muestra el formulario para añadir una nueva elección|
|Proporciona los detalles necesarios|Crea la elección con los detalles proporcionados|
|Confirma la creación de la elección|La elección es añadida al sistema|


## Excepciones

| Paso | Solución|
| -----| ---- |
|No se llenan todos los campos requeridos|Muestra un mensaje de error y evita la creación|
|La fecha de inicio es posterior a la de fin|Muestra un mensaje de error y solicita corrección|
