### Votaciones Digitales
## Iniciar Sesión

| Campo| Información|
| -----| ---- |
| Autor |@usuario - 12/09/2024|
| Nombre |Iniciar Sesión|
| Descripción |Permitir que el administrador/a acceda al sistema para gestionar las elecciones.|
| Datos salida|N/A|
| Actor |Administrador/a|
| Requerimiento  base  |RQ-01|
| Precondiciones  |El administrador/a debe estar registrado con un nombre de usuario y una contraseña predeterminada que se le envió al correo.|
| Postcondiciones |El administrador/a ha iniciado sesión y tiene acceso a las funciones del sistema.|
| Mockup|N/A|

## Flujo

| Actor | Sistema|
| -----| ---- |
|Accede a la pantalla de inicio de sesión| Muestra la pantalla de inicio de sesión|
|Ingresa su nombre de usuario y contraseña| Valida el nombre de usuario y la contraseña|
||Si son correctas, redirige al administrador/a al panel de control|


## Excepciones

| Paso | Solución|
| -----| ---- |
|Nombre de usuario o contraseña incorrectos| Muestra un mensaje de error|
