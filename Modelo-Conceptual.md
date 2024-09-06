![Imagen1](https://github.com/user-attachments/assets/314eb9b2-d0fe-4224-b98f-715b34cbe2a5)

| CONCEPTO       | DESCRIPCIÓN                                                               | OBSERVACIONES                                |
|----------------|---------------------------------------------------------------------------|----------------------------------------------|
| Votante        | id: Integer, Nombre: String, DNI: Integer                                 | Registro para votar en la elección.         |
| RegistrarVoto  | id: Integer, votante: String, candidato: String, fecha: String             | Registra el voto del votante.                |
| Candidato      | cod: Integer, nombre: String, grado: Integer                              | Persona que se postula.                     |
| RecibirVoto    | -                                                                         | Método para recibir votos.                  |
| Elección       | id: Integer, nombre: String, fecha_inicio: String, fecha_fin: String, candidatos: String, votos: Integer | Proceso electoral con candidatos y votos.   |
| IniciarElección| -                                                                         | Método para comenzar la elección.           |
| FinalizarElección| -                                                                       | Método para terminar la elección.           |
| ContarVotos    | -                                                                         | Método para contar los votos.               |
| Administrador  | id: Integer, Nombre: String, Email: String                                | Usuario que gestiona la aplicación.         |
| CrearElección  | -                                                                         | Método para crear una nueva elección.       |
| AgregarCandidato | -                                                                       | Método para añadir candidatos.              |
| EliminarCandidato | -                                                                      | Método para eliminar candidatos.            |
