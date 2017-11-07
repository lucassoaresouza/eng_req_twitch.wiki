| Data       | Versão | Descrição                                                                                                                | Autor            |
|------------|--------|-----------------------------|------------------|
|  07/11/2017    |  0.1  |  Criação do Cenário | Lucas S. Souza |

## C17 transmitir anúncio como apresentação

### Objetivo

Descrever como o anúnciante pode transmitir um [anúncio](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L03-anuncio), em forma de apresentação, durante a interação do [usuário](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L01-usuario) em um determinado [canal](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L05-canal) presente na TwitchTv.

### Contexto

**Local** -  TwitchTv.  
**Tempo** - Em algum momento durante a interação do [usuário](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L01-usuario) com o site.  
**Pré-condições** - O [usuário](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L01-usuario) estar interagindo com o site em um determinado [canal](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L05-canal).  

### Atores

[streamer](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L20-streamer)

### Recursos

[anúncio](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L03-anuncio), interface da TwitchTv, parceria do [anunciante](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L02-anunciante) com o [streamer](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L20-streamer).

### Exceção

O site perde a conexão com a internet.  
O anúncio é deletado.  

### Episódios

O [streamer](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L20-streamer) recebe a [propaganda](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L03-anuncio) do [anunciante](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L02-anunciante);  
O [streamer](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L20-streamer) adiciona a [propaganda](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L03-anuncio) no seu canal;  
O [streamer](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L20-streamer) define o momento em que a [propaganda](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L03-anuncio) será transmitida;  
A [propaganda](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L03-anuncio) é transmitida de acordo com o momento configurado.  