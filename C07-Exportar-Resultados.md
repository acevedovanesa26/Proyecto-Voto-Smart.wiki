## Exportar Resultados

| Campo| Información|
| -----| ---- |
| Autor |@usuario - 12/09/2024|
| Nombre |Exportar resultados|
| Descripción |El Administrador puede exportar los resultados de la elección en un archivo PDF que incluye el nombre de la elección, nombres de los candidatos, número total de votos y la fecha y hora de la votación|
| Datos de salida |Archivo PDF con resultados de la elección|
| Actor |Administrador|
| Requerimiento  base  |RQ-08|
| Precondiciones  |La elección ha concluido|
| Postcondiciones |El Administrador tiene un archivo PDF con los resultados de la elección|
| Mockup| |

## Flujo

| Actor | Sistema|
| -----| ---- |
|El Administrador accede a la opción de exportar resultados |El sistema muestra la opción de exportar resultados|     
|El Administrador elige la elección para exportar|El sistema genera un archivo PDF con los resultados|
|El Administrador descarga el archivo PDF| El sistema confirma la descarga del archivo PDF|

## Excepciones

| Paso | Solución|
| -----| ---- |
|Error al generar el archivo |El sistema muestra un mensaje de error|
