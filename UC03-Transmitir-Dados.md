| Data       | Versão | Descrição                                                                                                                | Autor            |
|------------|--------|-----------------------------|------------------|
|  20/09/2017    |  0.1  |  Descrição, Atores, Pré-Condições, Fluxo de Eventos, Regra de Negócio, Pós-Condição    | Vinicius Carvalho |
|  11/11/2017    |  0.2  |  Correção de erros em Fluxo de Eventos e Pós-Condição   | Stéfane Souza |
---
## UC03 - Transmitir Dados

### 1. Descrição

1. Descrição: Este caso de uso descreve a transmissão de vídeos.

### 2. Atores

* Streamer
* Telespectador

### 3. Pré-condições

* O usuário deve estar logado no site da Twitch. 

### 4. Fluxo de Eventos 
#### 4.1 Fluxo Principal
* Este caso de uso se inicia quando o usuário está logado na Twitch.

1. O usuário abre o OBS (Open Broadcaster Software). **[FA01]**
2. O usuário configura a transmissão de vídeo.
3. O sistema sincroniza a streamkey.
4. O usuário inicia a stream.
5. O caso de uso é encerrado. 

#### 4.2 Fluxos Alternativos
**[FA01] - Transmissão de Dados**
1. No passo 1 do fluxo principal, o usuário escolhe outro tipo de software para transmissão.
2. O usuário vai para o passo 2 do fluxo principal.

### 5. Fluxo de Exceção
**[FE01] - Erro na sincronização da Streamkey**
1. No passo 3 do fluxo principal se a streamkey for incorreta ou  inexistente é exibida uma mensagem de erro.

### 6. Pós-condição
* Os dados são transmitidos corretamente e a stream é iniciada.