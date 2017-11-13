| Data       | Versão | Descrição                                                                                                                | Autor            |
|------------|--------|-----------------------------|------------------|
|  13/11/2017    |  0.1  |  Descrição, Atores, Pré-Condições, Fluxo de Eventos, Regra de Negócio, Pós-Condição    | Emanoel Belchior |

---
## UC12 - Obter [streamkey](https://github.com/lucassoaresouza/eng_req_twitch/wiki/L22-streamkey)

### 1. Descrição

1. Descrição: Este caso de uso descreve como obter a stream key

### 2. Atores

* Streamer

### 3. Pré-condições

* O usuário deve estar logado no site da Twitch. 

### 4. Fluxo de Eventos 
#### 4.1 Fluxo Principal
* Este caso de uso se inicia quando o usuário está logado na Twitch.

1. O streamer abre o site da twitch
2. Abre o painel de controle
3. Seleciona configuração e clica em chave de transmissão
4. Clica em mostrar chat
5. Validação com o streamer de confidencialidade
6. O caso de uso é encerrado. 

#### 4.2 Fluxos Alternativos


### 5. Fluxo de Exceção
**[FE01] - O usuário não entende **
1. No passo 5 do fluxo principal o usuário não entende a confidencialidade.

### 6. Pós-condição
* A streamkey é obtida.