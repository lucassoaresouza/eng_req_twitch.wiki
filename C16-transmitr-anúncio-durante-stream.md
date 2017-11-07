| Data       | Versão | Descrição                                                                                                                | Autor            |
|------------|--------|-----------------------------|------------------|
|  27/10/2017    |  0.1  |  Migração do C & L | Lucas S. Souza |

## C16 - Trasnmitir Anúncio Durante Stream

### Objetivo

Descrever como a Twitch transmite uma [propaganda](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L03-anuncio) de um [anunciante](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L02-anunciante).

### Contexto

**Local** - Lugar com acesso à internet.
**Tempo** - Em algum momento durante a transmissão de uma [stream](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L19-stream).
**Pré-condição** - Estar transmitindo uma [stream](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L19-stream).

### Atores

[streamer](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L20-streamer)

### Recursos

[anúncio](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L03-anuncio), [streamer](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L20-streamer), internet, interface da twitch.

### Exceção

[streamer](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L20-streamer) perde a conexão com a internet;
[streamer](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L20-streamer) não permite anúncio;

### Episódios

[streamer](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L20-streamer) faz [Login na Twitch](https://github.com/lucassoaresouza/eng_req_twitch/wiki/C08-login-na-twitch);
[streamer](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L20-streamer) começa a [Transmitir Dados](https://github.com/lucassoaresouza/eng_req_twitch/wiki/C13-transmitir-dados);
[streamer](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L20-streamer) permite anúncio;
[streamer](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L20-streamer) seleciona o momento do anúncio;
o [anúncio](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L03-anuncio) é transmitidohttps://github.com/lucassoaresouza/eng_req_twitch/wiki/L03-anuncio.