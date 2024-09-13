

# **1. Enunciado**

La aplicación de votaciones digitales **Voto Smart** está diseñada para la gestión de procesos electorales en entornos educativos, tales como la elección de representantes estudiantiles o cualquier otra votación dentro de una institución. El objetivo es proporcionar una herramienta eficiente, segura y transparente que facilite al Administrador la organización y control de todas las etapas del proceso electoral.

El Administrador puede crear elecciones con fecha y hora específicas, personalizar los candidatos, y gestionar la participación de los votantes de manera flexible. Las elecciones están disponibles solo en las fechas programadas y los votantes pueden emitir sus votos desde hasta 10 computadores previamente autorizados para garantizar la fluidez del proceso. Al finalizar, el Administrador tiene la opción de exportar los resultados en un archivo PDF detallado.

Entre las funcionalidades principales, destacan la creación de usuarios para el Administrador con contraseñas predeterminadas, la autenticación de votantes mediante código único y la generación de códigos aleatorios para validar la emisión del voto. Todo el proceso electoral está supervisado en tiempo real y se asegura la confidencialidad de los resultados hasta que el Administrador los haga públicos.

# **2. Características**

1. **Creación de Votaciones Personalizadas**: El Administrador puede configurar el nombre de la elección, definir la fecha y horas de apertura y cierre, y gestionar hasta cinco candidatos por elección (número configurable).

2. **Gestión de Candidatos**: Cada candidato debe registrarse con su nombre completo, una descripción opcional y una imagen opcional. Estos datos pueden ser ingresados por el Administrador o enviados por correo electrónico para que sean registrados manualmente.

3. **Registro y Autenticación de Votantes**: Los votantes se registran proporcionando un código educativo único. Después de este paso, se les genera un código aleatorio que deben ingresar para confirmar su registro y poder emitir su voto.

4. **Monitoreo en Tiempo Real**: El Administrador puede visualizar en tiempo real el conteo de votos por candidato durante el periodo de votación, garantizando el control constante del proceso electoral.

5. **Exportación de Resultados**: Al finalizar las elecciones, el Administrador puede generar un reporte en PDF con los resultados, incluyendo el nombre de los candidatos, la cantidad de votos obtenidos, y la descripción e imagen del candidato.

6. **Interfaz Intuitiva y Segura**: Tanto el Administrador como los votantes tienen acceso a una interfaz separada, diseñada para guiar de manera clara y sencilla cada etapa del proceso electoral. El acceso a funciones críticas, como la creación y gestión de elecciones, está limitado exclusivamente al Administrador.

# **3. Tecnologías Utilizadas**

- **Lenguaje de Programación**: Java
- **Framework**: Spring Boot
- **Base de Datos**: SQLite o PostgreSQL

# **4. Instalación y Configuración**

### Requisitos Previos:

- **Java JDK 11 o superior**: Para la ejecución de la aplicación.
- **Maven**: Para la gestión de dependencias y construcción del proyecto.
- **Base de Datos**: Compatible con SQLite o PostgreSQL, que debe estar configurada adecuadamente para almacenar los datos del sistema.

