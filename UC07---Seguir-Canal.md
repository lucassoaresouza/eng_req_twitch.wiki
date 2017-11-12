| Data       | Versão | Descrição                                                                                                                | Autor            |
|------------|--------|-----------------------------|------------------|
|  20/09/2017    |  0.1  |  Descrição, Atores, Pré-Condições, Fluxo de Eventos, Regra de Negócio, Pós-Condição    | Stéfane Souza |
---
### 1. Descrição

O caso de uso é destinado ao usuário que deseja seguir um canal da Twitch.

### 2. Atores

* Usuário

### 3. Pré-Condições

* Ter cadastro e estar logado no site da Twitch, acesso à internet. 

### 4. Fluxo de Eventos 
#### 4.1 Fluxo Principal
* Este caso de uso se inicia quando o usuário acessa o site.

1. Usuário faz login no site
2. Pesquisa o canal que deseja seguir;
3. Seleciona o canal;
4. Clica no botão "Seguir" na parte superior do perfil do canal;
5. Usuário é um seguidor do canal.
6. O caso de uso é encerrado.

### 5. Fluxos Alternativos

* Não se aplica.

### 6. Fluxo de Exceção

**[FE01] - Usuário não deseja mais seguir o perfil**
1. Pesquisa o canal que deseja seguir;
2. Clica no botão "Não seguir" na parte superior do perfil do canal;
3. Usuário deixa de ser um seguidor do canal.

### 7. Pós-Condição
* O usuário passa a ser um seguidor do canal de sua preferência.
