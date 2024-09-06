![Imagen1](https://github.com/user-attachments/assets/314eb9b2-d0fe-4224-b98f-715b34cbe2a5)

| CONCEPTO         | DESCRIPCIÓN                                                                                                     | OBSERVACIONES                                 |
|------------------|-----------------------------------------------------------------------------------------------------------------|-----------------------------------------------|
| Votante          | **id**: Identificador único, **Nombre**: Nombre del votante                                                       | Información básica para registro y votación. |
| RegistrarVoto    | **id**: Identificador del voto, **votante**: Identificador del votante, **candidato**: Identificador del candidato, **fecha**: Fecha del voto  | Registra el voto de un votante en una elección. |
| Candidato        | **cod**: Código del candidato, **nombre**: Nombre completo, **grado**: Grado o nivel en la elección                 | Información sobre los candidatos.            |
| RecibirVoto      | Permite al candidato recibir votos                                                                           | Método para actualizar los votos del candidato. |
| Elección         | **id**: Identificador único, **nombre**: Nombre de la elección, **fecha_inicio**: Fecha y hora de inicio, **fecha_fin**: Fecha y hora de finalización, **candidatos**: Lista de candidatos, **votos**: Número total de votos  | Define y gestiona una elección.              |
| IniciarElección  | Comienza la elección                                                                                             | Cambia el estado de la elección a activa.    |
| FinalizarElección| Termina la elección                                                                                            | Cambia el estado de la elección a finalizada. |
| ContarVotos      | Cuenta los votos emitidos                                                                                         | Método para calcular los resultados.         |
| Administrador    | **id**: Identificador único, **Nombre**: Nombre completo, **Email**: Correo electrónico                          | Usuario que gestiona todas las elecciones.   |
| CrearElección    | Permite al Administrador crear una nueva elección                                                                | Incluye definir nombre, fechas y candidatos. |
| AgregarCandidato | Permite al Administrador añadir un nuevo candidato a una elección                                                | Se realiza antes del inicio de la votación.  |
| EliminarCandidato| Permite al Administrador eliminar un candidato de una elección                                                   | Solo posible antes del inicio de la votación.|
