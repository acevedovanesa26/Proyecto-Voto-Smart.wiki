## Emitir Voto

| Campo| Información|
| -----| ---- |
| Autor |@usuario - 12/09/2024|
| Nombre |Emitir voto|
| Descripción |Los votantes emiten su voto a través de hasta 10 computadores configurados previamente.|
| Datos salida|Confirmación de voto|
| Actor |Votante|
| Requerimiento  base  |RQ-06|
| Precondiciones  |El votante está registrado y tiene un código único. Los computadores están configurados y operativos|
| Postcondiciones |El voto del votante ha sido registrado|
| Mockup| |

## Flujo

| Actor | Sistema|
| -----| ---- |
|El Votante accede a uno de los computadores configurados|El sistema muestra la pantalla de votación|
|El Votante ingresa su código único |El sistema valida el código único|
|El Votante selecciona el candidato de su preferencia| El sistema registra el voto|
|El sistema confirma la emisión del voto|El sistema muestra una confirmación de voto|


## Excepciones

| Paso | Solución|
| -----| ---- |
|Código único inválido o ya utilizado|El sistema muestra un mensaje de error|
