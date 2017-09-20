## UC01 - Editar Pefil

### 1. Descrição

1. Descrição: Este caso de uso é destinado ao usuário e através deste é permitido editar seu perfil.
### 2. Atores

* Usuário

### 3. Pré-condições

* Estar logado na conta da Twitch. 

### 4. Fluxo de Eventos

#### 4.1 Fluxo Principal

* Este caso de uso se inicia quando o administrador acessa as Configurações.
1. O sistema exibe a tela com os formulários de Editar Perfil. **[RN01]**
2. O usuário inseri no formulário a opção que deseja editar. **[FA01, FA02, FA03]**
3. O usuário clica em Salvar Alterações
4. O caso de uso é encerrado. 

#### 4.2 Fluxos Alternativos
**[FA01] - Inserir nome de usuário**
1. No passo 2 do fluxo principal, o usuário deseja mudar apenas o nome de usuário.
3. O usuário preenche o novo nome de usuário. **[FE01]**
4. O usuário vai para o passo 3 do fluxo principal.

**[FA02] - Inserir e-mail**
1. No passo 2 do fluxo principal, o usuário deseja mudar apenas o e-mail.
3. O usuário preenche o novo e-mail. **[FE01]**
4. O usuário vai para o passo 3 do fluxo principal.

**[FA03] - Inserir Biografia**
1. No passo 2 do fluxo principal, o usuário deseja mudar apenas a biografia.
3. O usuário preenche o nova biografia. **[FE01]**
4. O usuário vai para o passo 3 do fluxo principal. 

**[FA04] - Inserir todos os dados**
1. No passo 2 do fluxo principal, o usuário deseja mudar todos os dados do formulário.
3. O usuário preenche todos os dados. **[FE01]**
4. O usuário vai para o passo 3 do fluxo principal. 

#### 4.3 Fluxo de Exceção

**[FE01] - Dados Inválidos**
1. No passo 2 do fluxo principal, selecionando a opção **[FA01]** ou **[FA02]** se o sistema identificar algum dado inválido é exibida uma mensagem de erro e retorna para a página de cadastro ou edição. 
2. O sistema retorna para o passo 2 do fluxo principal.

### 5. Regra de Negócio

[RN01] - Dados de preenchimento

| Campo               | Formato                     | Obrigatoriedade | Valor               |
|---------------------|-----------------------------|-----------------|---------------------|
| Nome de Usuário     | String de até 20 caracteres | Não             | Exemplo: pedrinhohamer34        |
| Biografia           | String de até 300 caracteres | Não             |Exemplo: Oi eu sou o Goku                  |
| E-mail           | String de até 32 caracteres | Não            | Exemplo: gokupoderoso@gmail.com   |



### 6. Pós-condição

* Não se aplica.