## Añadir Elección

| Campo| Información|
| -----| ---- |
| Autor | @usuario - 12/09/2024|
| Nombre |Añadir Elección|
| Descripción | Permitir al Administrador/a crear una nueva elección para ser gestionada en la plataforma|
| Datos salida| N/A|
| Actor |Administrador/a|
| Requerimiento  base  |RQ-02|
| Precondiciones  |El Administrador/a debe estar autenticado|
| Postcondiciones | Se crea una nueva elección en el sistema, opción para añadir candidatos y gestionarla|
| Mockup||

## Flujo

| Actor | Sistema|
| -----| ---- |
|1. Accede al panel de elecciones|2. Muestra el formulario para añadir una nueva elección|
|3. Proporciona los detalles necesarios|4. Crea la elección con los detalles proporcionados|
|5. Confirma la creación de la elección|6. La elección es añadida al sistema|


## Excepciones

| Paso | Solución|
| -----| ---- |
|1. No se llenan todos los campos requeridos|2. Muestra un mensaje de error y evita la creación|
|3. La fecha de inicio es posterior a la de fin|4. Muestra un mensaje de error y solicita corrección|
