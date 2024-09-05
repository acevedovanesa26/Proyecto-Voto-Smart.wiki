# Requerimientos Funcionales de Voto Smart

## 1. Creación y Configuración de Elecciones
- El Administrador debe poder crear elecciones, asignando un **nombre**, **fecha de inicio** y **fecha de finalización**.
- El Administrador puede configurar un **límite máximo de cinco candidatos** por elección.

## 2. Gestión de Candidatos
- El Administrador puede agregar candidatos a las elecciones, proporcionando:
  - **Nombre**
  - **Breve descripción**
  - **Imagen opcional**.
- Los candidatos pueden ser eliminados o editados antes de iniciar la votación.

## 3. Registro de Estudiantes (Votantes)
- Los estudiantes deben registrarse en la plataforma utilizando únicamente su:
  - **Código de estudiante**
  - **Nombre**.
- Una vez registrados, los estudiantes tendrán acceso para votar en las elecciones activas.
- Cada votante puede emitir un voto por elección.

## 4. Proceso de Votación
- La votación solo podrá realizarse en el **computador del Administrador**, bajo su supervisión.
- Los votantes seleccionan un único candidato por elección.
- Una vez emitido el voto, no se podrá modificar ni volver a votar.

## 5. Autenticación y Seguridad
- El Administrador tiene acceso exclusivo para crear y gestionar las elecciones.
- La autenticación se basa en:
  - **Código de estudiante** para los votantes.
  - **Credenciales específicas** para el Administrador.
- Los datos deben estar **encriptados** para garantizar la seguridad del proceso.

## 6. Resultados en Tiempo Real
- Durante la votación, el Administrador debe poder visualizar los resultados **actualizados en tiempo real**.
- Los votantes solo podrán ver los resultados cuando la elección haya finalizado.

## 7. Exportación de Resultados
- Al finalizar la elección, el Administrador puede **exportar los resultados en formato PDF** para su distribución.

## 8. Interfaz de Usuario Intuitiva
- La aplicación debe ofrecer una **interfaz clara y fácil de usar** para la creación y gestión de elecciones por el Administrador.
- Los estudiantes deben poder registrarse y votar de manera sencilla.

## 9. Acceso Exclusivo en el Computador del Administrador
- La aplicación solo estará disponible en el **computador del Administrador**, eliminando la necesidad de acceso desde dispositivos móviles o múltiples dispositivos.

