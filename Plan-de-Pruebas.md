# Plan de Pruebas Voto Smart

## 1. Iniciar Sesión
- **us**: administrador/a, **clave**: correcta → Acceso al panel de control.
- **us**: administrador/a, **clave**: incorrecta → Mensaje de error.
- **us**: incorrecto, **clave**: correcta → Mensaje de error.

## 2. Añadir Elección
- **campos**: todos llenos → Elección creada exitosamente.
- **campos**: algunos vacíos → Mensaje de error.
- **fecha inicio**: posterior a **fecha fin** → Mensaje de error.

## 3. Editar Elección
- **elección**: no comenzada → Detalles actualizados.
- **elección**: ya comenzada → Mensaje de error.
- **datos**: no válidos → Mensaje de error.

## 4. Eliminar Elección
- **elección**: no comenzada → Elección eliminada.
- **elección**: ya comenzada → Mensaje de error.
- **elección**: no existe → Mensaje de error.

## 5. Añadir Candidato
- **datos**: completos → Candidato añadido correctamente.
- **datos**: faltantes → Mensaje de error.
- **número de candidatos**: excede el límite → Mensaje de error.

## 6. Editar Candidato
- **elección**: no comenzada → Detalles actualizados.
- **elección**: ya comenzada → Mensaje de error.
- **datos**: no válidos → Mensaje de error.

## 7. Eliminar Candidato
- **candidato**: en elección no comenzada → Candidato eliminado.
- **elección**: ya comenzada → Mensaje de error.
- **candidato**: no existe → Mensaje de error.

## 8. Registrar Votante
- **código estudiante**: válido → Votante registrado.
- **código estudiante**: inválido o ya registrado → Mensaje de error.

## 9. Emitir Voto
- **códigos**: coinciden → Voto registrado.
- **votante**: ya ha votado → Mensaje de error.
- **elección**: no disponible → Mensaje de error.

## 10. Ver Resultados en Tiempo Real
- **elección**: en curso → Resultados actualizados.
- **datos**: no disponibles → Mensaje de error.

## 11. Exportar Resultados en PDF
- **elección**: finalizada → PDF generado y descargado.
- **error en PDF** → Mensaje de error.
