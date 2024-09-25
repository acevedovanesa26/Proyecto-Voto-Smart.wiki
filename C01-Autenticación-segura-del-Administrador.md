### Votaciones
## Iniciar Sesión

| Campo| Información|
| -----| ---- |
| Autor | @usuario - 12/09/2024|
| Nombre |Iniciar Sesión|
| Descripción |Permitir que el administrador/a acceda al sistema para gestionar las elecciones|
| Datos salida|N/A|
| Actor | Administrador/a|
| Requerimiento  base  | RQ-01|
| Precondiciones  |El administrador/a debe estar registrado con un nombre de usuario y una contraseña predeterminada que se le envió al correo|
| Postcondiciones |El administrador/a ha iniciado sesión y tiene acceso a las funciones del sistema|
| Mockup||

## Flujo

| Actor | Sistema|
| -----| ---- |
|1. Accede a la pantalla de inicio de sesión.|2. Muestra la pantalla de inicio de sesión|
|3. Ingresa su nombre de usuario y contraseña|4. Valida el nombre de usuario y la contraseña|
||5. Si son correctas, redirige al administrador/a al panel de control|


## Excepciones

| Paso | Solución|
| -----| ---- |
|1. Nombre de usuario o contraseña incorrectos|2. Muestra un mensaje de error|
