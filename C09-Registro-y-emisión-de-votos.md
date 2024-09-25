## Emitir Voto

| Campo| Información|
| -----| ---- |
| Autor |@usuario - 12/09/2024|
| Nombre | Emitir Voto|
| Descripción |Permitir que el votante emita su voto de manera segura y única en una elección|
| Datos salida|Confirmación de voto registrado|
| Actor |Votante|
| Requerimiento  base  |RNF-04|
| Precondiciones  |El votante debe estar registrado y tener el código aleatorio para la elección|
| Postcondiciones |El voto ha sido registrado de manera segura y no puede ser modificado|
| Mockup||

## Flujo

| Actor | Sistema|
| -----| ---- |
|1. Accede a la ventana de votación con su código de estudiante y código aleatorio|2. Muestra la ventana de votación|
|3. Selecciona la elección en la que desea votar|4. Muestra las opciones de votación disponibles|
|5. Selecciona el candidato de su preferencia|6. Registra el voto y confirma la emisión|
|7. El sistema confirma la emisión del voto|8. El voto es registrado y no puede ser modificado|


## Excepciones

| Paso | Solución|
| -----| ---- |
|1. Códigos no coinciden|2. Muestra un mensaje de error y evita el voto|
|3. Votante ya ha votado|4. Muestra un mensaje de error y evita un segundo voto|
|5. Elección no disponible|6. Muestra un mensaje de error|
