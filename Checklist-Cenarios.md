- Checklist de Inspeção dos Cenários
- Inspetor: Lucas S. Souza
- Data: 06/11/017

### Checklist dos itens de inspeção

- [x] [Estrutura Padrão](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Checklist-Cenarios#1---estrutura-padr%C3%A3o)
- [x] [Título](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Checklist-Cenarios#2---t%C3%ADtulo)
- [x] [Objetivo](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Checklist-Cenarios#3---objetivo)
- [x] [Contexto](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Checklist-Cenarios#4---contexto)
- [x] [Atores](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Checklist-Cenarios#5---atores)
- [x] [Recursos](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Checklist-Cenarios#6---recursos)
- [x] [Exceção](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Checklist-Cenarios#7---exce%C3%A7%C3%A3o)
- [x] [Episódios](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Checklist-Cenarios#8---epis%C3%B3dios)

### 1 - Estrutura Padrão

| **Item de Inspeção** | **Estrutura Padrão** |
|-------------------------------------------------|----------------------------------------------------|
| **Questões** | 1. Os cenários descritos no projeto estão com a estrutura padrão? Todos possuem **Título, Objetivo, Contexto, Atores, Recursos e Episódios**? <br> 2. Os cenários que necessitam de exceção possuem tal item? <br> |
| **Resposta** | 1. Sim <br> 2. Sim |
| **Modificação** | Nenhuma |

### 2 - Título

| **Item de Inspeção** | **Título** |
|-------------------------------------------------|----------------------------------------------------|
| **Questões** | 1. Os títulos possuem verbo no infinitivo? <br> 2. Os títulos realmente referenciam ao cenário descrito?  |
| **Resposta** | 1. Não <br> 2. Sim |
| **Modificação** | O cenário que se refere ao ato de se cadastrar na Twitch não possui verbo no infinitivo no título. Recomenda-se alterar tal item para "Cadastrar-se na Twitch" |

### 3 - Objetivo

| **Item de Inspeção** | **Objetivo** |
|-------------------------------------------------|----------------------------------------------------|
| **Questões** | 1. O objetivo de cada cenário está coerente? |
| **Resposta** | 1. Sim |
| **Modificação** | Nenhuma |

### 4 - Contexto

| **Item de Inspeção** | **Contexto** |
|-------------------------------------------------|----------------------------------------------------|
| **Questões** | 1. Os contextos dos cenários possuem o padrão (estabelecido pelo time) **local, tempo e pré-condição"? <br> 2. As informações forencidas permitem a real contextualização do cenário? |
| **Resposta** | 1. Sim <br> 2. Sim|
| **Modificação** | Nenhuma |

### 5 - Atores

| **Item de Inspeção** | **Atores** |
|-------------------------------------------------|----------------------------------------------------|
| **Questões** | 1. Os atores são realmente agentes do cenário? <br> 2. Cada cenário informa todos os seus atores? |
| **Resposta** | 1. Sim <br> 2. Sim |
| **Modificação** | Nenhuma |

### 6 - Recursos

| **Item de Inspeção** | **Recursos** |
|-------------------------------------------------|----------------------------------------------------|
| **Questões** | 1. Cada cenário descreve seus recursos coerentemente? <br> 2. Os recursos são realmente utilizados durante a execução do cenário? <br> 3. Os recursos descritos são suficientes para a execução do cenário? |
| **Resposta** | 1.  Sim <br> 2. Sim <br> 3. Não |
| **Modificação** | Foram identificados recursos necessários não especificados em alguns cenários. Recomenda-se uma revisão dos recursos dos cenários [C02], [C03], [C06], [C07], [C08]  |

### 7 - Exceção

| **Item de Inspeção** | **Exceção** |
|-------------------------------------------------|----------------------------------------------------|
| **Questões** | 1. Os caminhos de exceção existentes nos cenários estão claros? <br> 2. Os caminhos de exceção existentes em cada cenário estão coerentes com o próprio? |
| **Resposta** | 1. Sim <br> 2. Sim |
| **Modificação** | Nenhuma |

### 8 - Episódios

| **Item de Inspeção** | **Episódios** |
|-------------------------------------------------|----------------------------------------------------|
| **Questões** | 1. Os episódios estão claros? <br> 2. Os episódios possuem continuidade? <br> 3. Os episódios possuem ligação com outros cenários? |
| **Resposta** | 1. Sim <br> 2. Sim <br> 3. Sim  |
| **Modificação** | Nenhuma |