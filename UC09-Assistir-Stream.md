| Data       | Versão | Descrição                                                                                                                | Autor            |
|------------|--------|-----------------------------|------------------|
|  20/09/2017    |  0.1  |  Descrição, Atores, Pré-Condições, Fluxo de Eventos, Pós-Condição    | Mateus Roriz |
---
### 1. Descrição

O caso de uso é destinado ao usuário que deseja assistir um canal da Twitch.

### 2. Atores

* Usuário

### 3. Pré-Condições

* Estar no site da Twitch, acesso à internet. 

### 4. Fluxo de Eventos 
#### 4.1 Fluxo Principal 
1. Usuário entra no site;
2. Pesquisa o canal que deseja assistir;
3. Seleciona o canal;
5. Usuário assiste  a stream. **[FE01]**
6. O caso de uso é encerrado

#### 4.2 Fluxos Alternativos
* Não se aplica.

#### 4.3 Fluxo de Exceção
**[FE01] - O player de vídeo encontra um erro.**
1. Usuário está assistindo o canal
2. O player desse canal encontra um erro.
3. O Usuário recarrega ou sai da página.
4. O usuário retorna para o passo 5 do fluxo principal.

### 5. Pós-Condição
* Não se aplica.

