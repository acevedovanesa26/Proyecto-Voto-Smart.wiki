
## Registro de Votante

| Campo| Información|
| -----| ---- |
| Autor | @usuario - 12/09/2024 |
| Nombre |Registrar Votante|
| Descripción |Los votantes se registran proporcionando su código de estudiante y, al momento del registro, se les genera un código aleatorio único que será requerido para emitir su voto por cada elección deben hacer un registro. Este mecanismo garantiza que cada votante emita solo un voto, evitando duplicaciones o votos incorrectos.|
| Datos salida| Código aleatorio único|
| Actor |Votante|
| Requerimiento  base  |RQ-02|
| Precondiciones  |El votante tiene un código de estudiante|
| Postcondiciones |El votante recibe un código único para emitir su voto|
| Mockup| |

## Flujo

| Actor | Sistema|
| -----| ---- |
| Introduce el código de estudiante y nombre completo| Genera un código aleatorio único|
| Completa el registro| Proporciona el código único para votar|


## Excepciones

| Paso | Solución|
| -----| ---- |
| Código de estudiante inválido| Mostrar mensaje de error "Código de estudiante inválido"|