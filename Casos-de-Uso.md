### Votaciones Digitales
## Inicio de Sesión del Administrador

| Campo| Información|
| -----| ---- |
| Autor |@usuario - 12/09/2024|
| Nombre |Iniciar sesión del Administrador|
| Descripción |El Administrador debe iniciar sesión con un nombre de usuario y una contraseña asignados, gestionar elecciones desde la interfaz de administración y cambiar la contraseña predeterminada.|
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
|  |

## Registro de Votante

| Campo| Información|
| -----| ---- |
| Autor | @usuario - 12/09/2024 |
| Nombre |Registrar Votante|
| Descripción |Los votantes se registran proporcionando su código de estudiante y nombre completo. Se genera un código aleatorio único para cada votante para emitir su voto|
| Datos salida| Código aleatorio único|
| Actor |Votante|
| Requerimiento  base  |RQ-02|
| Precondiciones  |El votante tiene un código de estudiante|
| Postcondiciones |El votante recibe un código único para emitir su voto|
| Mockup| < < Imagen de referencia > > |

## Flujo

| Actor | Sistema|
| -----| ---- |
| Introduce el código de estudiante y nombre completo| Genera un código aleatorio único|
| Completa el registro| Proporciona el código único para votar|


## Excepciones

| Paso | Solución|
| -----| ---- |
| Código de estudiante inválido| Mostrar mensaje de error "Código de estudiante inválido"|


