## Exportar Resultados en PDF

| Campo| Información|
| -----| ---- |
| Autor |@usuario - 12/09/2024|
| Nombre |Exportar Resultados en PDF|
| Descripción |Permitir que el administrador/a exporte los resultados finales de una elección en formato PDF|
| Datos salida|Archivo PDF con los resultados finales|
| Actor |Administrador/a|
| Requerimiento  base  | < < Código de requerimiento asociado > >|
| Precondiciones  |La elección debe haber finalizado|
| Postcondiciones |Los resultados han sido exportados y descargados en formato PDF correctamente|
| Mockup| |

## Flujo

| Actor | Sistema|
| -----| ---- |
|Accede a la pantalla de resultados|Muestra la opción para exportar los resultados|
|Selecciona la opción para exportar en PDF|Genera el archivo PDF con los resultados finales|
|El sistema descarga el archivo PDF con los resultados finales|El archivo PDF es descargado correctamente|

## Excepciones

| Paso | Solución|
| -----| ---- |
|Error en la generación del PDF|Muestra un mensaje de error|
