| Data       | Versão | Descrição                                                                                                                | Autor            |
|------------|--------|-----------------------------|------------------|
|  20/09/2017    |  0.1  |  Descrição, Atores, Pré-Condições, Fluxo de Eventos, Regra de Negócio, Pós-Condição    | Stéfane Souza |
---
### 1. Descrição

O caso de uso é destinado ao usuário para efetuar o cadastro na Twitch.

### 2. Atores

* Usuário.

### 3. Pré-Condições

* Acesso à internet.

### 4. Fluxo de Eventos 
#### 4.1 Fluxo Principal
* Este caso de uso se inicia quando o usuário acessa o site.

1. O usuário entra no site da Twitch.
2. O usuário clica na opção "Cadastrar-se" no canto superior do site. **[FA01]**
3. O usuário preenche os dados de usuário, email, senha, nascimento. **[FE01]**
4. O usuário clica no captcha "Não sou um robô".
5. O usuário confirma o seu email.
6. O usuário está cadastrado. 
7. O caso de uso é encerrado.

#### 4.2 Fluxos Alternativos
**[FA01] - Conectar com Facebook**
1. No passo 2 do fluxo principal, o usuário escolhe por Conectar com Facebook para o cadastro.
2. Uma aba do facebook é apresentada;
3. Usuário clica em "Continuar com o Facebook".
4. O aba apresentada é encerrada.
5. Na Twitch, o usuário preenche os dados de usuário, senha. [FE01]
6. O usuário clica no captcha "Não sou um robô".
7. O usuário clica em "Cadastrar".
8. Volta para o passo 6 do fluxo principal.

#### 4.3 Fluxo de Exceção
**[FE01] - Dados duplicados**
1. O usuário informa um dado solicitado no cadastro.
2. O sistema retorna com a mensagem que já existe um usuário com o mesmo nome ou email já cadastrado.
3. Volta para o passo 3 do fluxo principal.

### 5. Regra de Negócio
| Campo               | Obrigatoriedade | Valor               |
|---------------------|-----------------|---------------------|
| Email           | Sim             | Exemplo: exemplo@email.com        |
| Senha               | Sim             | Exemplo: abc123                   |
| Usuário            | Sim             | Exemplo: nomeGames   |
| Nascimento | Sim             | Exemplo: 04/10/1996                   |

### 6. Pós-Condição
* O usuário está cadastrado na Twitch.
