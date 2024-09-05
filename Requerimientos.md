# Requerimientos Funcionales de Voto Smart

## 1. Inicio de Sesión y Autenticación
- **Administrador**: El Administrador debe iniciar sesión con un **nombre de usuario** y **contraseña** asignados. Solo el Administrador tiene permisos para crear, gestionar elecciones y visualizar resultados.
- **Estudiantes (Votantes)**: Los estudiantes se autentican usando únicamente su **código de estudiante** al momento de registrarse para votar.

## 2. Creación y Configuración de Elecciones
- El Administrador debe poder crear nuevas elecciones definiendo los siguientes parámetros:
  - **Nombre de la elección** (campo obligatorio).
  - **Fecha y hora de inicio** y **fecha y hora de finalización** (campos obligatorios).
  - **Máximo de cinco candidatos por elección** (configurable).
- Cada elección debe tener un **estado**:
  - **Pendiente**: Hasta que se alcanza la fecha de inicio.
  - **Activa**: Mientras se permite la votación.
  - **Finalizada**: Una vez concluida la fecha de fin.

## 3. Gestión de Candidatos
- El Administrador puede agregar candidatos a una elección proporcionando la siguiente información:
  - **Nombre completo** del candidato (campo obligatorio).
  - **Breve descripción** del candidato (campo opcional).
  - **Imagen** del candidato (opcional).
- Los candidatos pueden ser **editados** o **eliminados** hasta que la elección comience. No se permiten modificaciones después del inicio de la votación.

## 4. Registro de Estudiantes (Votantes)
- Los estudiantes deben registrarse proporcionando solo:
  - **Código de estudiante** (campo obligatorio).
  - **Nombre completo** (campo obligatorio).
- El registro les permite acceder al sistema y participar en elecciones activas.
- Un estudiante solo puede emitir un voto por elección.

## 5. Proceso de Votación
- La votación se llevará a cabo exclusivamente en el **computador del Administrador**, bajo su supervisión directa.
- Cada votante selecciona un único candidato por elección.
- Una vez emitido el voto, este **no puede ser modificado** ni se permite volver a votar.

## 6. Autenticación y Seguridad
- **Administrador**: El Administrador inicia sesión con credenciales seguras (nombre de usuario y contraseña).
- **Estudiantes**: Los estudiantes se identifican solo con su **código de estudiante**.
- Todos los datos deben estar **encriptados** para garantizar la seguridad y privacidad del proceso.

## 7. Resultados en Tiempo Real
- El Administrador puede visualizar los resultados **en tiempo real** durante la votación.
- Los votantes solo podrán ver los resultados una vez que la elección haya concluido y el Administrador lo haya autorizado.

## 8. Exportación de Resultados
- Al finalizar la elección, el Administrador puede **exportar los resultados en formato PDF** con los siguientes detalles:
  - **Nombre de la elección**.
  - **Candidatos** y **número total de votos recibidos por cada uno**.
  - **Fecha y hora de la elección**.

## 9. Interfaz de Usuario Intuitiva
- La aplicación debe proporcionar una **interfaz gráfica clara y fácil de usar** tanto para el Administrador como para los votantes.
- La interfaz para la votación debe ser simple, permitiendo a los estudiantes registrarse y votar sin complicaciones.

## 10. Acceso Exclusivo en el Computador del Administrador
- La aplicación debe estar **disponible solo en el computador del Administrador**, eliminando el acceso desde otros dispositivos como móviles o tablets, garantizando así el control total del proceso de votación.

# Requerimientos No Funcionales de Voto Smart

## 1. Seguridad
- Los datos sensibles deben estar **encriptados**.
- Solo el **Administrador** tiene acceso a la gestión de elecciones y resultados.

## 2. Rendimiento
- Soporta al menos **500 votantes** sin afectar el rendimiento.
- Operaciones rápidas, con tiempos de respuesta menores a **2 segundos**.

## 3. Escalabilidad
- La aplicación debe poder **adaptarse** fácilmente a otras instituciones y manejar varias elecciones.

## 4. Usabilidad
- Interfaz **fácil de usar** y mensajes de error claros para los usuarios.
