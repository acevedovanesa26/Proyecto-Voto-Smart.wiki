## Emitir Voto

| Campo| Información|
| -----| ---- |
| Autor |@usuario - 12/09/2024|
| Nombre | Emitir Voto|
| Descripción |Permitir que el votante emita su voto de manera segura y única en una elección|
| Datos salida|Confirmación de voto registrado|
| Actor |Votante|
| Requerimiento  base  | < < Código de requerimiento asociado > >|
| Precondiciones  |El votante debe estar registrado y tener el código aleatorio para la elección|
| Postcondiciones |El voto ha sido registrado de manera segura y no puede ser modificado|
| Mockup||

## Flujo

| Actor | Sistema|
| -----| ---- |
|Accede a la ventana de votación con su código de estudiante y código aleatorio|Muestra la ventana de votación|
|Selecciona la elección en la que desea votar|Muestra las opciones de votación disponibles|
|Selecciona el candidato de su preferencia|Registra el voto y confirma la emisión|
|El sistema confirma la emisión del voto|El voto es registrado y no puede ser modificado|


## Excepciones

| Paso | Solución|
| -----| ---- |
|Códigos no coinciden|Muestra un mensaje de error y evita el voto|
|Votante ya ha votado|Muestra un mensaje de error y evita un segundo voto|
|Elección no disponible|Muestra un mensaje de error|
