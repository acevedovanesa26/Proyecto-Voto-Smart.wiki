# Plan de Pruebas Voto Smart

## 1. Iniciar Sesión
- **Objetivo**: Verificar el acceso del administrador/a.
- **Datos de Prueba**:
  - Usuario y contraseña correctos.
  - Usuario o contraseña incorrectos.
- **Resultados Esperados**:
  - Acceso al panel de control.
  - Mensaje de error si los datos son incorrectos.

## 2. Añadir Elección
- **Objetivo**: Permitir al administrador/a crear una nueva elección.
- **Datos de Prueba**:
  - Todos los campos requeridos llenos.
  - Campos faltantes.
  - Fecha de inicio posterior a la de fin.
- **Resultados Esperados**:
  - Elección creada exitosamente.
  - Mensaje de error para campos vacíos o fechas incorrectas.

## 3. Editar Elección
- **Objetivo**: Modificar detalles de una elección existente.
- **Datos de Prueba**:
  - Elección no comenzada.
  - Elección ya comenzada.
  - Datos no válidos.
- **Resultados Esperados**:
  - Detalles actualizados.
  - Mensaje de error si no se puede editar.

## 4. Eliminar Elección
- **Objetivo**: Eliminar una elección no comenzada.
- **Datos de Prueba**:
  - Elección no comenzada.
  - Elección ya comenzada.
  - Elección no existe.
- **Resultados Esperados**:
  - Elección eliminada.
  - Mensaje de error en caso de que no se pueda eliminar.

## 5. Añadir Candidato
- **Objetivo**: Agregar nuevos candidatos a una elección.
- **Datos de Prueba**:
  - Detalles completos del candidato.
  - Datos faltantes.
  - Exceso de candidatos.
- **Resultados Esperados**:
  - Candidato añadido correctamente.
  - Mensaje de error si hay datos faltantes o exceso.

## 6. Editar Candidato
- **Objetivo**: Modificar detalles de un candidato.
- **Datos de Prueba**:
  - Elección no comenzada.
  - Elección ya comenzada.
  - Datos no válidos.
- **Resultados Esperados**:
  - Detalles actualizados.
  - Mensaje de error en caso de edición prohibida.

## 7. Eliminar Candidato
- **Objetivo**: Eliminar un candidato de la lista.
- **Datos de Prueba**:
  - Candidato en elección no comenzada.
  - Elección ya comenzada.
  - Candidato no existe.
- **Resultados Esperados**:
  - Candidato eliminado.
  - Mensaje de error si no se puede eliminar.

## 8. Registrar Votante
- **Objetivo**: Permitir registro de votantes.
- **Datos de Prueba**:
  - Código de estudiante válido.
  - Código inválido o ya registrado.
- **Resultados Esperados**:
  - Votante registrado.
  - Mensaje de error si el código no es válido.

## 9. Emitir Voto
- **Objetivo**: Registrar el voto del votante.
- **Datos de Prueba**:
  - Códigos coinciden.
  - Votante ya ha votado.
  - Elección no disponible.
- **Resultados Esperados**:
  - Voto registrado.
  - Mensaje de error si hay problemas.

## 10. Ver Resultados en Tiempo Real
- **Objetivo**: Mostrar resultados en tiempo real.
- **Datos de Prueba**:
  - Elección en curso.
  - No hay datos disponibles.
- **Resultados Esperados**:
  - Resultados actualizados.
  - Mensaje si no hay datos.

## 11. Exportar Resultados en PDF
- **Objetivo**: Exportar resultados finales.
- **Datos de Prueba**:
  - Elección finalizada.
  - Error en la generación del PDF.
- **Resultados Esperados**:
  - PDF generado y descargado.
  - Mensaje de error si hay fallos en la generación.
