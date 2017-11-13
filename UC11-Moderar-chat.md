| Data       | Versão | Descrição                                                                                                                | Autor            |
|------------|--------|-----------------------------|------------------|
|  13/11/2017    |  0.1  |  Descrição, Atores, Pré-Condições, Fluxo de Eventos, Pós-Condição    | Emanoel Belchior |
---
### 1. Descrição

O caso de uso é destinado aos moderadores, atores responsáveis pelas restrições do chat.

### 2. Atores

* Streamer
* Moderador

### 3. Pré-Condições

* Estar logado  no site da Twitch, estar em um canal e ter privilegio de moderador, acesso à internet. 

### 4. Fluxo de Eventos 
#### 4.1 Fluxo Principal
1. Streamer loga no site;
2. Streamer abre um canal;
3. Streamer clica na engrenagem do chat;
4. Streamer modera o chat.

#### 4.2 Fluxos Alternativos

**[FA01] - Banir usuário**

1. Após passo 3, selecionar telespectador.
2. Banir telespectador

**[FA02] - Eleger moderador**
1. Após passo 3, selecionar telespectador.
2. Definir como moderador

**[FA03] - Definir tempo de envio de mensagem**
1. Após passo 3, selecionar opção modo devagar


#### 4.3 Fluxo de Exceção
**[FE01] - O moderador não encontra o telespectador**
1. Moderador está em uma [FA1] ou [FA2].
2. Moderador não encontra o usuário.
3. O moderador fecha as configurações.

### 7. Pós-Condição
* O chat foi moderado.
* Um telespectador se encontra impossibilitado de ler o chat
* Um telespectador também é moderador
