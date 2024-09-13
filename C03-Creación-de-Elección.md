
## Creación de Elección

| Campo| Información|
| -----| ---- |
| Autor | @usuario - 12/09/2024|
| Nombre | Crear Elección|
| Descripción | El Administrador puede crear elecciones nuevas especificando un nombre, una fecha y hora de inicio, una fecha y hora de finalización, y un máximo de cinco candidatos. Cada uno de estos parámetros es obligatorio, y se puede configurar individualmente para cada nueva elección.|
| Datos salida| Detalles de la elección, incluyendo nombre, fechas y candidatos|
| Actor | Administrador|
| Requerimiento  base  |RQ-03|
| Precondiciones  |El Administrador está autenticado|
| Postcondiciones |La nueva elección está configurada en el sistema|
| Mockup| |

## Flujo

| Actor | Sistema|
| -----| ---- |
|Introduce el nombre de la elección| Guarda el nombre de la elección|
|Define las fechas y horas de inicio y fin| Guarda las fechas y horas|
|Añade hasta cinco candidatos| Guarda los detalles de los candidatos|
|Confirma la creación de la elección| Registra la nueva elección en el sistema|

## Excepciones

| Paso | Solución|
| -----| ---- |
|Fechas inválidas| Mostrar mensaje de error "Fechas o horas inválidas"|
