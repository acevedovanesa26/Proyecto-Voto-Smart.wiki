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

## Gestión de Candidatos

| Campo| Información|
| -----| ---- |
| Autor |@usuario - 12/09/2024|
| Nombre |Gestionar Candidatos|
| Descripción |El Administrador puede añadir, editar o eliminar candidatos antes del inicio de la elección|
| Datos salida| Detalles actualizados de los candidatos. Los candidatos pueden ser editados (Descripción, Nombre, Imagen) estos datos los puede obtener presencial con cada candidato o que estos mismos envien esa información al correo del administrador para que pueda revisar y crearlos o eliminados hasta el momento en que comienza la elección, después del cual no se permite realizar modificaciones|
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
| Descripción |El Administrador tiene acceso a los resultados en tiempo real, pero los votantes solo pueden visualizar los resultados finales (Visualizar votos por cada candidato, nombre de candidato, después de que la elección haya concluido, siempre y cuando el Administrador lo permita. Esto asegura que los resultados sean confidenciales hasta que se autorice su visualización pública.|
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
| Descripción |Al terminar la elección, el Administrador puede exportar los resultados en un archivo PDF que incluye el nombre de la elección, los nombres de los candidatos, el número total de votos recibidos por cada uno y la fecha y hora de la votación.  |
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
| Descripción |La aplicación cuenta con una interfaz gráfica diseñada para ser intuitiva y fácil de usar. Tanto el Administrador como los votantes interactúan con la plataforma mediante interfaces separadas, optimizadas para sus roles, y con flujos simples que guían a los usuarios a través del proceso de votación sin complicaciones.|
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
