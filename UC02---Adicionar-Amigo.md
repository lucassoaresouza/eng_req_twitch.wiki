## UC02 - Adicionar amigo

### 1. Descrição

1. Descrição: Este caso de uso é destinado ao usuário e através deste é permitido adicionar amigo.
### 2. Atores

* Usuário

### 3. Pré-condições

* Estar logado na conta da Twitch. 

### 4. Fluxo de Eventos

#### 4.1 Fluxo Principal

* Este caso de uso se inicia quando o administrador acessa as Configurações.
1. O sistema exibe a tela com os formulários de Editar Perfil. **[RN01]**
2. O usuário inseri no formulário a opção que deseja editar. **[FA01, FA02, FA03, FA04]**
3. O usuário clica em Salvar Alterações
4. O caso de uso é encerrado. 

#### 4.2 Fluxos Alternativos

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

* Não se aplica.