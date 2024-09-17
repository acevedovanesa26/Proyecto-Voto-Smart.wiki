## Registrar Votante

| Campo| Información|
| -----| ---- |
| Autor |@usuario - 12/09/2024|
| Nombre |Registrar Votante|
| Descripción |Permitir que el votante se registre en la plataforma para participar en la elección|
| Datos salida|Código aleatorio para la votación|
| Actor |Votante|
| Requerimiento  base  | < < Código de requerimiento asociado > >|
| Precondiciones  |El votante debe tener un código de estudiante válido proporcionado por la institución|
| Postcondiciones |El votante está registrado en el sistema con un código de estudiante y un código aleatorio asignado|
| Mockup| |

## Flujo

| Actor | Sistema|
| -----| ---- |
|Accede a la página de registro|Muestra el formulario de registro|
|Introduce su código de estudiante|Verifica el código y genera un código aleatorio|
|El sistema muestra el código aleatorio al votante|El registro es completado|


## Excepciones

| Paso | Solución|
| -----| ---- |
|Código de estudiante inválido o ya registrado|Muestra un mensaje de error|
|Error en la generación del código aleatorio|Muestra un mensaje de error|
