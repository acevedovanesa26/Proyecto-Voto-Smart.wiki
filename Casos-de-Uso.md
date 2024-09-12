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

## Registro de Votante

| Campo| Información|
| -----| ---- |
| Autor | @usuario - 12/09/2024 |
| Nombre |Registrar Votante|
| Descripción |Los votantes se registran proporcionando su código de estudiante y, al momento del registro, se les genera un código aleatorio único que será requerido para emitir su voto por cada elección deben hacer un registro. Este mecanismo garantiza que cada votante emita solo un voto, evitando duplicaciones o votos incorrectos.|
| Datos salida| Código aleatorio único|
| Actor |Votante|
| Requerimiento  base  |RQ-02|
| Precondiciones  |El votante tiene un código de estudiante|
| Postcondiciones |El votante recibe un código único para emitir su voto|
| Mockup| |

## Flujo

| Actor | Sistema|
| -----| ---- |
| Introduce el código de estudiante y nombre completo| Genera un código aleatorio único|
| Completa el registro| Proporciona el código único para votar|


## Excepciones

| Paso | Solución|
| -----| ---- |
| Código de estudiante inválido| Mostrar mensaje de error "Código de estudiante inválido"|

## Creación de Elección

| Campo| Información|
| -----| ---- |
| Autor | @usuario - 12/09/2024|
| Nombre | Crear Elección|
| Descripción | El Administrador puede crear nuevas elecciones especificando nombre, fecha y hora de inicio y fin, y hasta cinco candidatos|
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

## Gestión de Candidatos

| Campo| Información|
| -----| ---- |
| Autor |@usuario - 12/09/2024|
| Nombre |Gestionar Candidatos|
| Descripción |El Administrador puede añadir, editar o eliminar candidatos antes del inicio de la elección|
| Datos salida| Detalles actualizados de los candidatos|
| Actor |Administrador|
| Requerimiento  base  |RQ-04|
| Precondiciones  |La elección está en estado editable|
| Postcondiciones |Los candidatos se han añadido, editado o eliminado correctamente|
| Mockup| |

## Flujo

| Actor | Sistema|
| -----| ---- |
|Añade o edita la información del candidato |Guarda los cambios en el sistema|
|Confirma los cambios |Actualiza la información de los candidatos|


## Excepciones

| Paso | Solución|
| -----| ---- |
|No se puede editar candidato después del inicio de la elección |Mostrar mensaje de error "No se pueden realizar cambios después del inicio de la elección"|

## Visualización de Resultados

| Campo| Información|
| -----| ---- |
| Autor |@usuario - 12/09/2024|
| Nombre |Visualizar Resultados|
| Descripción |El Administrador puede ver resultados en tiempo real, mientras que los votantes solo pueden ver los resultados finales después de la elección si el Administrador lo permite|
| Datos salida |Resultados de la elección en tiempo real y/o finales|
| Actor |Administrador / Votante|
| Requerimiento  base  |RQ-07|
| Precondiciones  |La elección ha terminado y se ha autorizado la visualización|
| Postcondiciones |Resultados visualizados según los permisos establecidos|
| Mockup| |

## Flujo

| Actor | Sistema|
| -----| ---- |
|Accede a la sección de resultados |Muestra resultados en tiempo real o finales|


## Excepciones

| Paso | Solución|
| -----| ---- |
|No hay resultados disponibles |Mostrar mensaje de error "No hay resultados disponibles"|

## Exportación de Resultados

| Campo| Información|
| -----| ---- |
| Autor |@usuario - 12/09/2024|
| Nombre |Exportar Resultados|
| Descripción |Al terminar la elección, el Administrador puede exportar los resultados en un archivo PDF que incluye detalles de la elección, candidatos y votos|
| Datos salida |Archivo PDF con resultados|
| Actor |Administrador|
| Requerimiento  base  |RQ-08|
| Precondiciones  |La elección ha terminado y los resultados están disponibles|
| Postcondiciones |Archivo PDF generado y descargado por el Administrador|
| Mockup| |

## Flujo

| Actor | Sistema|
| -----| ---- |
|Selecciona exportar resultados en formato PDF |Genera el archivo PDF con los resultados|
|Descarga el archivo PDF |Proporciona el archivo PDF para descarga|


## Excepciones

| Paso | Solución|
| -----| ---- |
|Error en la generación del archivo PDF |Mostrar mensaje de error "Error al generar el archivo PDF"|

## Interfaz Gráfica

| Campo| Información|
| -----| ---- |
| Autor |@usuario - 12/09/2024|
| Nombre |Interfaz Gráfica de Usuario|
| Descripción |La aplicación cuenta con una interfaz gráfica intuitiva y fácil de usar, optimizada para cada rol|
| Datos salida |Interfaz gráfica amigable|
| Actor |Administrador / Votante|
| Requerimiento  base  |RNF-09|
| Precondiciones  |La aplicación está en funcionamiento|
| Postcondiciones |Los usuarios interactúan con la aplicación de manera eficiente|
| Mockup| |

## Flujo

| Actor | Sistema|
| -----| ---- |
|Navega por la interfaz de usuario |Proporciona flujos guiados y mensajes de error claros|


## Excepciones

| Paso | Solución|
| -----| ---- |
|Problemas de navegación |Mostrar mensajes de error claros y sugerencias para la solución |
