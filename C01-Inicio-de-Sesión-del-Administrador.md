### Votaciones Digitales
## Inicio de Sesión del Administrador

| Campo| Información|
| -----| ---- |
| Autor |@usuario - 12/09/2024|
| Nombre |Iniciar sesión del Administrador|
| Descripción |El Administrador debe iniciar sesión con un nombre de usuario y contraseña asignados (Crear contraseña de administrador), y gestionar las elecciones desde la interfaz de administración. Tiene permisos exclusivos para crear, configurar, visualizar resultados y exportar los datos de la votación. (Podrá cambiar la contraseña predeterminada en una pantalla donde pedirá la clave y confirmación de la misma)|
| Datos salida|N/A|
| Actor |Administrador|
| Requerimiento  base  |RQ-01|
| Precondiciones  |El Administrador tiene un nombre de usuario y una contraseña asignados|
| Postcondiciones |El Administrador accede a la interfaz de administración|
| Mockup| |

## Flujo

| Actor | Sistema|
| -----| ---- |
|Introduce nombre de usuario y contraseña| Valida las credenciales|
|Hace clic en "Iniciar sesión"| Accede a la interfaz de administración|


## Excepciones

| Paso | Solución|
| -----| ---- |
|Credenciales incorrectas |Mostrar mensaje de error "Nombre de usuario o contraseña incorrectos" |
