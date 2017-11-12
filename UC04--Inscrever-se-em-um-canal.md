| Data       | Versão | Descrição                                                                                                                | Autor            |
|------------|--------|-----------------------------|------------------|
|  20/09/2017    |  0.1  |  Descrição, Atores, Pré-Condições, Fluxo de Eventos, Regra de Negócio, Pós-Condição    | Lucas Soares |
---
## UC04 - Inscrever-se em um canal

### 1. Descrição

1. Descrição: Este caso de uso é destinado ao usuário. O objetivo é inscrever-se em um canal existente.

### 2. Atores

* Usuário

### 3. Pré-condições

* Ter acesso ao site da TwitchTv.

### 4. Fluxo de Eventos

#### 4.1 Fluxo Principal

*   Este caso de uso se inicia quando o usuario loga no sistema
1. O usuário acessa um canal.
2. O usuário clica no botão "Inscrever-se".
3. O sistema fornece um formulário.
4. O usuário preenche as opões de inscrição.
5. O usuário preeche as opções de assinatura.
6. O usuário confirma a inscrição. **[FE01]**
7. O caso de uso é encerrado. 

#### 4.2 Fluxos Alternativos

* Não se aplica.

#### 4.3 Fluxo de Exceção

**[FE01] - Usuário não confirma a inscrição**
1. Caso o usuário no confirme a inscrição no passo 6 do fluxo principal o sistema não salva as inscrições.

### 5. Regra de Negócio

* Não se aplica.

### 6. Pós-condição

1. O usuário é inscrito no canal.