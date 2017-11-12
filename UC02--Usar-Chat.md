| Data       | Versão | Descrição                                                                                                                | Autor            |
|------------|--------|-----------------------------|------------------|
|  06/11/2017    |  0.1  |  Descrição, Atores, Pré-Condições, Fluxo de Eventos, Regra de Negócio, Pós-Condição    | Taynara Carvalho |
---
### 1. Descrição

O caso de uso é destinado ao usuário que deseja usar o chat de um canal.

### 2. Atores

* Espectador

### 3. Pré-Condições

* Estar no site da Twitch, entrar em um canal e acesso à internet. 

### 4. Fluxo de Eventos Principal 
* Este caso de uso se inicia quando o usuário entra no site da Twitch.
1. O sistema apresenta a tela inicial;
2. O usuário pesquisa o canal que deseja assistir;
3. O sistema apresenta a transmissão ao vivo e o chat no canal;
5. O usuário consegue ler e enviar mensagens. **[FE01]**
4. O caso de uso é encerrado

### 5. Fluxos Alternativos

* Não se aplica.

### 6. Fluxo de Exceção

**[FE01] - Chat bloqueado**
1. No passo 5 do fluxo principal, o usuário deseja enviar mensagens.
2. O sistema apresenta uma mensagem dizendo que o chat está bloqueado.
3. O usuário vai para o passo 4 do fluxo principal.

### 7. Pós-Condição

* Não se aplica.
