| Data       | Versão | Descrição                                                                                                                | Autor            |
|------------|--------|-----------------------------|------------------|
|  20/09/2017    |  0.1  |  Descrição, Atores, Pré-Condições, Fluxo de Eventos, Pós-Condição    | Taynara Carvalho |
---
### 1. Descrição

1. Descrição: Este caso de uso é destinado ao usuário e através deste é permitido adicionar amigo.
### 2. Atores

* Usuário

### 3. Pré-condições

* Estar logado na conta da Twitch. 

### 4. Fluxo de Eventos

#### 4.1 Fluxo Principal

* Este caso de uso se inicia quando o usuário Pesquisa outro usuário.
1. O usuário digita o nome de usuário que deseja adicionar. 
2. O sistema exibe na tela o nome de usuário pesquisado ou nome de usuário parecido. **[FA01]**
3. O usuário clica no ícone de adiciona amigo
4. O caso de uso é encerrado. 

#### 4.2 Fluxo de Exceção

**[FE01] - Nome de usuário existente ou inválido**
1. No passo 1 do fluxo principal, quando o usuário inseri o nome de usuário na pesquisa se o sistema identificar que o usuário inseriu algum nome de usuário não existente é exibida uma mensagem de que o usuário não existe. 

### 6. Pós-condição

* Uma notificação de amizade é enviada para o usuário que foi adicionado.