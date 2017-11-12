| Data       | Versão | Descrição                                                                                                                | Autor            |
|------------|--------|-----------------------------|------------------|
|  20/09/2017    |  0.1  |  Descrição, Atores, Pré-Condições, Fluxo de Eventos, Regra de Negócio, Pós-Condição    | Lucas Soares |
|  27/09/2017    |  0.2  |  Correção de Erros    | Lucas Soares |
---
## UC01 - Fazer Login na TwitchTv

### 1. Descrição

1. Descrição: Este caso de uso é destinado ao usuário. O objetivo é que o usuário que possui uma conta no sistema possa logar no próprio.
### 2. Atores

* Usuário

### 3. Pré-condições

* Ter acessado o site da TwitchTv

### 4. Fluxo de Eventos

#### 4.1 Fluxo Principal

* Este caso de uso se inicia quando o usuário acessa a página inicial do site TwitchTv.
1. O sistema exibe a pagina inicial do sistema.
2. O usuário clica em "Fazer Login".
3. O sistema apresenta o formulário de login.
4. O usuário preenche o formulário com usuário e senha. **[FA01]**
5. O usuário clica no captcha "eu não sou um robô".
6. O usuário clica em "Login".
7. O sistema verifica a requisição de login.
8. O sistema responde positivamente a requisição de login. **[FE01]**


#### 4.2 Fluxos Alternativos

**[FA01] - Logar com o Facebook**
1. No passo 4 do fluxo principal, o usuário pode acessar com o login do Facebook.
3. O usuário preenche o formulário com os dados do Facebook.
4. O sistema faz a requisição da confirmação dos dados ao Facebook.
5. O Facebook responde positivamente a requisição.  **[FE02]**

#### 4.3 Fluxo de Exceção

**[FE01] - Usuário ou senha inválidos**
1. No passo 8 do fluxo principal caso o sistema não encontre os dados do usuário ou se a senha que o usuário informa estiver incorreta o sistema
apresenta a mensagem de erro "Usuário ou senha inválidos" e o usuário não é logado no sistema.

**[FE02] - Usuário ou senha inválidos - Facebook**
1. No passo 5 do fluxo alternativo 1 caso o Facebook não encontre os dados do usuário em seu sistema ou se a senha que o usuário informa estiver incorreta o sistema
apresenta a mensagem de erro "Usuário ou senha inválidos" e o usuário não é logado no sistema.


### 5. Regra de Negócio

[RN01] - Dados de preenchimento

| Campo               | Formato                     | Obrigatoriedade | Valor               |
|---------------------|-----------------------------|-----------------|---------------------|
| Nome de Usuário     | String de até 20 caracteres | Sim             | Exemplo: supermastergamer        |
| Senha           | String de até 20 caracteres | SIm             |Exemplo: minecraft123                  |
| E-mail - Facebook           | String de até 32 caracteres | Não            | Exemplo: saintseiya@gmail.com   |
| Senha - Facebook           | String de até 20 caracteres | Não            | Exemplo: Xablau_de_Pegaso  |


### 6. Pós-condição

1. O usuário é logado no sistema.
