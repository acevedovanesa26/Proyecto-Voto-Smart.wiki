## Registrar Votante

| Campo| Información|
| -----| ---- |
| Autor |@usuario - 12/09/2024|
| Nombre |Registrar Votante|
| Descripción |Permitir que el votante se registre en la plataforma para participar en la elección|
| Datos salida|Código aleatorio para la votación|
| Actor |Votante|
| Requerimiento  base  |RQ-04|
| Precondiciones  |El votante debe tener un código de estudiante válido proporcionado por la institución|
| Postcondiciones |El votante está registrado en el sistema con un código de estudiante y un código aleatorio asignado|
| Mockup| |

## Flujo

| Actor | Sistema|
| -----| ---- |
|1. Accede a la página de registro|2. Muestra el formulario de registro|
|3. Introduce su código de estudiante|4. Verifica el código y genera un código aleatorio|
|5. El sistema muestra el código aleatorio al votante|6. El registro es completado|


## Excepciones

| Paso | Solución|
| -----| ---- |
|1. Código de estudiante inválido o ya registrado|2. Muestra un mensaje de error|
|3. Error en la generación del código aleatorio|4. Muestra un mensaje de error|
