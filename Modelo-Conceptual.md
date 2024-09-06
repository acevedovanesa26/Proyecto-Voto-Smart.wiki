![Imagen1](https://github.com/user-attachments/assets/314eb9b2-d0fe-4224-b98f-715b34cbe2a5)



| CONCEPTO             | DESCRIPCIÓN                                                                 | OBSERVACIONES                                             |
|----------------------|-----------------------------------------------------------------------------|-----------------------------------------------------------|
| Votante              | Representa a una persona que emite un voto. Incluye id, nombre y DNI.        | Relacionado con el registro y la emisión de votos.         |
| RegistrarVoto        | Método para registrar un voto con id, votante, candidato y fecha.            | Se registra cuando el votante emite su voto.               |
| Candidato            | Representa a los candidatos. Incluye código, nombre y grado.                 | Relacionado con la recepción de votos en las elecciones.   |
| RecibirVoto          | Método que permite al candidato recibir votos.                               | Actualiza la cantidad de votos que un candidato tiene.     |
| Elección             | Entidad que representa una elección. Incluye id, nombre, fecha de inicio y fin, candidatos, y votos. | Gestiona las votaciones y el conteo de votos.              |
| IniciarElección      | Método para iniciar la elección.                                             | Cambia el estado de la elección a "Activa".                |
| FinalizarElección    | Método para finalizar la elección.                                           | Cambia el estado de la elección a "Finalizada".            |
| ContarVotos          | Método que permite contar los votos emitidos para cada candidato.            | Se ejecuta al finalizar la elección para obtener los resultados. |
| Administrador        | Persona encargada de gestionar la elección. Incluye id, nombre y email.      | Puede crear elecciones y gestionar candidatos.             |
| CrearElección        | Método para que el administrador cree una nueva elección.                    | Se establecen los datos básicos de la elección.            |
| AgregarCandidato     | Método para que el administrador añada candidatos a una elección.            | Relacionado con la gestión de candidatos.                  |
| EliminarCandidato    | Método para que el administrador elimine candidatos de una elección.         | Solo se puede hacer antes de que la elección comience.      |
