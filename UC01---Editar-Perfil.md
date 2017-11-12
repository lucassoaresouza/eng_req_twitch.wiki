| Data       | Versão | Descrição                                                                                                                | Autor            |
|------------|--------|-----------------------------|------------------|
|  20/09/2017    |  0.1  |  Descrição, Atores, Pré-Condições, Fluxo de Eventos, Regra de Negócio, Pós-Condição    | Taynara Carvalho |
---
## UC01 - Editar Pefil

### 1. Descrição

1. Descrição: Este caso de uso é destinado ao usuário e através deste é permitido editar seu perfil.
### 2. Atores

* Usuário

### 3. Pré-condições

* Estar logado na conta da Twitch.

### 4. Fluxo de Eventos

#### 4.1 Fluxo Principal

* Este caso de uso se inicia quando o usuário acessa as Configurações.
1. O sistema exibe a tela com os formulários de Editar Perfil. **[RN01]**
2. O usuário inseri no formulário a opção que deseja editar. **[FA01, FA02, FA03, FA04]**
3. O usuário clica em Salvar Alterações
4. O caso de uso é encerrado.

#### 4.2 Fluxos Alternativos
**[FA01] - Inserir nome de usuário**
1. No passo 2 do fluxo principal, o usuário deseja mudar apenas o nome de usuário.
3. O usuário preenche o novo nome de usuário. **[FE01]**
4. O usuário vai para o passo 3 do fluxo principal.

**[FA02] - Inserir e-mail**
1. No passo 2 do fluxo principal, o usuário deseja mudar apenas o e-mail.
3. O usuário preenche o novo e-mail. **[FE02]**
4. O usuário vai para o passo 3 do fluxo principal.

**[FA03] - Inserir Biografia**
1. No passo 2 do fluxo principal, o usuário deseja mudar apenas a biografia.
3. O usuário preenche o nova biografia. **[FE03]**
4. O usuário vai para o passo 3 do fluxo principal.

**[FA04] - Inserir todos os dados**
1. No passo 2 do fluxo principal, o usuário deseja mudar todos os dados do formulário.
3. O usuário preenche todos os dados. **[FE01, FE02, FE03]**
4. O usuário vai para o passo 3 do fluxo principal.

#### 4.3 Fluxo de Exceção

**[FE01] - Nome de usuário existente ou inválido**
1. No passo 2 do fluxo principal, inserindo a opção **[FA01]** ou **[FA04]** se o sistema identificar que o usuário inseriu algum nome de usuário já existente ou que ultrapasse o máximo de caracteres permitido é exibida uma mensagem de erro alertando o que deve ser modificado.

**[FE02] - E-mail existente ou inválido**
1. No passo 2 do fluxo principal, inserindo a opção **[FA02]** ou **[FA04]** se o sistema identificar que o usuário inseriu um e-mail já existente ou que ultrapasse o máximo de caracteres permitido é exibida uma mensagem de erro alertando o que deve ser modificado.

**[FE03] - Biografia inválida**
1. No passo 2 do fluxo principal, inserindo a opção **[FA03]** ou **[FA04]** se o sistema identificar que o usuário inseriu uma biografia que ultrapasse o máximo de caracteres permitido é exibida uma mensagem de erro alertando o que deve ser modificado.

### 5. Regra de Negócio

[RN01] - Dados de preenchimento

| Campo               | Formato                     | Obrigatoriedade | Valor               |
|---------------------|-----------------------------|-----------------|---------------------|
| Nome de Usuário     | String de até 20 caracteres | Não             | Exemplo: pedrinhohamer34        |
| Biografia           | String de até 300 caracteres | Não             |Exemplo: Oi eu sou o Goku                  |
| E-mail           | String de até 32 caracteres | Não            | Exemplo: gokupoderoso@gmail.com   |

### 6. Pós-condição

* O perfil será atualizado.