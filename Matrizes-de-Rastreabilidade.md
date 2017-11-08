## Matriz backward-from

| ID  | Requisito           | Documento Fonte | Stakeholders          | Técnica de Elicitação                |
|-----|---------------------|-----------------|-----------------------|--------------------------------------|
| RQ1 | Habilidade de se cadastrar na Twitch | UC06 e US02      | Streamer e Espectador | [Entrevista](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Entrevista), [Questionário](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Question%C3%A1rio), [Etnografia](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Etnografia) |
| RQ2 | Habilidade de editar um perfil       | UC01 e US05           | Streamer e Espectador | [Questionário](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Question%C3%A1rio), [Observação](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Observa%C3%A7%C3%A3o-Anunciantes) e [Etnografia](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Etnografia)  |
| RQ3 | Habilidade de inscrever-se em um canal | UC04  e US10     | Espectador |[Questionário](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Question%C3%A1rio), [Observação](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Observa%C3%A7%C3%A3o-Anunciantes) e [Etnografia](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Etnografia)                           |
| RQ4 | Habilidade de fazer login | UC05 e US06            | Streamer e Espectador |[Questionário](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Question%C3%A1rio), [Observação](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Observa%C3%A7%C3%A3o-Anunciantes) e [Etnografia](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Etnografia)                                   |
| RQ5 | Habilidade de adicionar um amigo | UC08  e US07            | Streamer e Espectador |[Questionário](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Question%C3%A1rio), [Observação](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Observa%C3%A7%C3%A3o-Anunciantes) e [Etnografia](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Etnografia)                       |
| RQ6 | Habilidade de seguir um canal | UC07  e US11            | Espectador |        [Questionário](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Question%C3%A1rio)                     |
| RQ7 | Habilidade de assistir uma stream | UC09  e US20            | Espectador |     [Questionário](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Question%C3%A1rio)                    |
| RQ8 | Habilidade de mudar nome da Stream | UC10  e US17            | Streamer |      [Entrevista](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Entrevista) e  [Observação](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Observa%C3%A7%C3%A3o-Anunciantes)    |
| RQ9 | Habilidade de transmitir Stream | UC03  e US15            | Streamer |       [Entrevista](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Entrevista) e [Observação](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Observa%C3%A7%C3%A3o-Anunciantes)       |
| RQ10 | Habilidade de passar anúncios | UC11 e US18 | Streamer e Anunciante | [Questionário](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Question%C3%A1rio) e [Observação](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Observa%C3%A7%C3%A3o-Anunciantes) e [Introspecção](https://github.com/lucassoaresouza/eng_req_twitch/wiki/introspeccao-1_0) |
| RQ11 | Habilidade de obter Streamkey | UC12 e US12 | Streamer | [Entrevista](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Entrevista) e [Observação](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Observa%C3%A7%C3%A3o-Anunciantes) |
| RQ12 | Habilidade de usar chat | UC02 e US21 e US24 | Streamer | [Entrevista](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Entrevista) e [Observação](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Observa%C3%A7%C3%A3o-Anunciantes) |



## Matriz forward-from

| ID | Requisito | Cenário | Caso de Uso | História de Usuário | i* | NFR | Interface Gráfica |
|----|-----------|---------|-------------|---------------------|----|-----|-----------------|
|RQ1 | Habilidade de se cadastrar na Twitch |  C03 | UC06  |   US02             | Hardgoal   |   -  | [IG01](https://github.com/lucassoaresouza/eng_req_twitch/wiki/IG01-Cadastro) |
|RQ2  | Habilidade de editar um perfil  |     C04    |     UC01       |     US05             |  Hardgoal  |     | [IG02](https://github.com/lucassoaresouza/eng_req_twitch/wiki/IG02-Editar-Perfil) |
|RQ3  |  Habilidade de inscrever-se em um canal   |    C05     |     UC04        |       US10     |  Hardgoal  |  -   | [IG03](https://github.com/lucassoaresouza/eng_req_twitch/wiki/IG03-Inscrever-se-em-um-Canal) |
|RQ4  |  Habilidade de fazer Login   |    C04     |     UC05       |       US05     |  Hardgoal  |  Operacionalização   | [IG04](https://github.com/lucassoaresouza/eng_req_twitch/wiki/IG04-Login) |
|RQ5  |  Habilidade de adicionar amigo |    C01     |     UC08       |       US07     |  Hardgoal  |  Operacionalização | [IG05](https://github.com/lucassoaresouza/eng_req_twitch/wiki/IG05-Add-amigo) |
|RQ6  |  Habilidade de seguir um canal   |    C12     |     UC07       |       US11     |  Hardgoal  |  Operacionalização   | [IG06](https://github.com/lucassoaresouza/eng_req_twitch/wiki/IG06-Seguir-Canal) |
|RQ7  |  Habilidade de assistir uma stream   |    C02     |     UC09       |       US20     |  Hardgoal  |  -   | [IG07](https://github.com/lucassoaresouza/eng_req_twitch/wiki/IG07-Assistir-Stream) |
|RQ8  |  Habilidade de mudar nome da Stream   |    C10     |     UC10      |       US17     |  Hardgoal  |  -   | [IG08]() |
|RQ9  |  Habilidade de transmitir Stream   |    C13     |     UC03      |       US15     |  Hardgoal  |  -   | [IG09]() |
|RQ10  |  Habilidade de passar anúncios   |    C16     |     UC11      |     US18     |  Hardgoal  |  Operacionalização  | [IG10]() |
|RQ11  |   Habilidade de obter Streamkey   |    C11     |     UC12      |       US12     |  Task  |  -   | [IG11]() |
|RQ12  |  Habilidade de usar chat  |    C14     |     UC02     |      US21 e US24     |  Hardgoal  |  Operacionalização  | [IG12](https://github.com/lucassoaresouza/eng_req_twitch/wiki/IG12-Usar-Chat) |





