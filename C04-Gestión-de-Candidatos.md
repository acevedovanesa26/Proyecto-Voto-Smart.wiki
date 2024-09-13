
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
