| Data       | Versão | Descrição                                                                                                                | Autor            |
|------------|--------|-----------------------------|------------------|
|  20/09/2017    |  0.1  |  Descrição, Atores, Pré-Condições, Fluxo de Eventos, Pós-Condição    | Mateus Roriz |
---
### 1. Descrição

O caso de uso é destinado ao streamer que deseja mudar o nome da stream que está fazendo Twitch.

### 2. Atores

* Streamer

### 3. Pré-Condições

* Estar logado  no site da Twitch, estar fazendo uma stream, acesso à internet. 

### 4. Fluxo de Eventos 
#### 4.1 Fluxo Principal
1. Streamer loga no site;
2. Streamer inicia uma stream;
3. Streamer seleciona mudar o nome da stream;
5. Streamer salva o novo nome da stream.

#### 4.2 Fluxos Alternativos

* Não se aplica.

#### 4.3 Fluxo de Exceção
**[FE01] - O Streamer decidir não mudar o nome da stream**
1. Streamer está mudando o nome da stream.
2. O streamer decide não mudar mais o nome da stream.
3. O streamer cancela a mudança de nome.

### 7. Pós-Condição
* O nome da stream foi alterado.
