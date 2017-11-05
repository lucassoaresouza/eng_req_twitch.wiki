| Data       | Versão | Descrição                                                                                                                | Autor            |
|------------|--------|-----------------------------|------------------|
|  24/09/2017    |  0.1  |  Início do documento, tópico Introdução    | Stéfane Souza |
|  25/09/2017    |  0.2  |  Requisitos de Desempenho e Suportabilidade | Taynara Carvalho |
|  26/09/2017    |  0.3  |  Adição das descrições dos casos de uso e criação do indice | Taynara Carvalho |
|  27/09/2017    |  0.4  |  Adição de Requisitos de Confiabilidade e Usabilidade  | Vinícius Oliveira |
|  05/11/2017    |  0.5  |  Adição de Mais Acrônimos e Abreviações  e Verificação do documento| Mateus Vieira |


----
## Índice

[1. Introdução](#1-introdução)      
&nbsp;&nbsp;[1.1. Finalidade](#11-finalidade)     
&nbsp;&nbsp;[1.2. Escopo](#12-escopo)    
&nbsp;&nbsp;[1.3. Definições, Acrônimos e Abreviações](#13-definições-acrônimos-e-abreviações)        
&nbsp;&nbsp;[1.4. Referências](#11-referências)       
[2. Funcionalidade](#2-funcionalidade)    
&nbsp;&nbsp;[2.1. Requisitos Funcionais](#21-requisitos-funcionais)    
[3. Usabilidade](#3-usabilidade)      
&nbsp;&nbsp;[3.1. Requisitos de Usabilidade](#31-requisitos-de-usabilidade)   
[4. Confiabilidade](#4-confiabilidade)     
&nbsp;&nbsp;[4.1. Requisitos de Confiabilidade](#41-requisitos-de-confiabilidade)   
[5. Desempenho](#5-desempenho)      
&nbsp;&nbsp;[5.1. Requisitos de Desempenho](#51-requisitos-de-desempenho)    
[6. Suportabilidade](#6-suportabilidade)      
&nbsp;&nbsp;[6.1. Requisitos de Suportabilidade](#61-requisitos-de-suportabilidade)       
   
----

## 1. Introdução

### 1.1 Finalidade
<p align ="justify"> Este documento tem como objetivo a identificação de requisitos da plataforma Twitch (uma plataforma de streaming como o foco em transmissão de jogos e também competições de e-sports) que não são capturados diretamente pela especificação dos casos de uso. Entre eles requisitos não funcionais, requisitos legais e reguladores além de atributos de qualidade (usabilidade, confiabilidade, desempenho e suportabilidade).

### 1.2 Escopo
<p align ="justify"> As especificações presentes no documento estão associadas ao site Twitch. Este projeto consiste na pesquisa, identificação e levantamento de requisitos da plataforma escolhida para a matéria de Requisitos de Software da UnB campus Gama (FGA).

### 1.3 Definições, Acrônimos e Abreviações

|        | Definição |
|------------|--------|
| Twitch | Uma plataforma de streaming como o foco em transmissão de jogos e também competições de e-sports |
| UnB | Universidade de Brasília |
| FGA | Faculdade do Gama |
| UC | Casos de Uso |
| RU | Requisitos de Usabilidade |
| RC | Requisitos de Confiabilidade |
| RD | Requisitos de Desempenho |
| RS | Requisitos de Suportabilidade |

### 1.4 Referências
* [Twitch.tv](https://go.twitch.tv/)
* [Help.Twitch](https://help.twitch.tv/customer/pt_br/portal/articles)

## 2. Funcionalidade

### 2.1 Requisitos Funcionais

| Requisito Funcionais | Descrição | Requisito Não Funcionais |
|-----------|--------------------------------------------------| ------------------- |
| [UC01 - Editar Perfil](https://github.com/lucassoaresouza/eng_req_twitch/wiki/UC01---Editar-Perfil)  | O sistema deverá permitir que  o usuário edite os seus dados em seu perfil como nome, email e senha |
| [UC03 - Transmitir Dados](https://github.com/lucassoaresouza/eng_req_twitch/wiki/UC03-Transmitir-Dados)  | O sistema transmitirá os dados da stream do streamer a partir do software OBS |
| [UC05 - Fazer Login na TwitchTv](https://github.com/lucassoaresouza/eng_req_twitch/wiki/UC05--Login-na-TwitchTv) | O sistema deverá permitir que o usuário acesse o sistema a partir de um login com email e senha ou acesso pelo facebook | [RC01](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Especifica%C3%A7%C3%A3o-Suplementar#4-confiabilidade)|
| [UC06 - Cadastrar na Twitch](https://github.com/lucassoaresouza/eng_req_twitch/wiki/UCx---Cadastrar-na-Twitch)    | O sistema deverá permitir que o usuário se cadastre respondendo o formulário de cadastro | [RC01](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Especifica%C3%A7%C3%A3o-Suplementar#4-confiabilidade)|
| [UC07 - Seguir canal](https://github.com/lucassoaresouza/eng_req_twitch/wiki/UCx---Seguir-Canal) | O sistema deverá permitir que um usuário cadastrado siga um canal |[RD06](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Especifica%C3%A7%C3%A3o-Suplementar#51-requisitos-de-desempenho) |
| [UC08 - Adicionar amigo](https://github.com/lucassoaresouza/eng_req_twitch/wiki/UC02---Adicionar-Amigo)  | O sistema deverá permitir que um usuário faça uma conexão de amizade com um outro usuário cadastrado | [RD07](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Especifica%C3%A7%C3%A3o-Suplementar#51-requisitos-de-desempenho) | O sistema deve permitir que um usuário adicione no máximo 500 amigos.|
| [UC09 - Assistir canal](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Assistir-Canal)  | O sistema deverá permitir que um usuário (cadastrado ou não) possa assisitr a transmição de stream |[RD05](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Especifica%C3%A7%C3%A3o-Suplementar#51-requisitos-de-desempenho)|
| [UC10 - Mudar nome da stream](https://github.com/lucassoaresouza/eng_req_twitch/wiki/UC10--Mudar-nome-da-stream)  | O sistema deverá permitir que o streamer edite o nome da sua stream |

## 3. Usabilidade

### 3.1 Requisitos de Usabilidade

| Requisito | Descrição |
|-----------|--------------------------------------------------|
| [RU01](https://help.twitch.tv/customer/pt_br/portal/articles/659095-comandos-de-modera%C3%A7%C3%A3o-de-chat) | O sistema deve possuir atalhos. |

## 4. Confiabilidade

### 4.1 Requisitos de Confiabilidade

| Requisito | Descrição |
|-----------|--------------------------------------------------|
| [RC01](https://www.twitch.tv/p/legal/privacy-policy/) | O sistema deve assegurar a privacidade dos dados dos usuários. |

## 5. Desempenho

### 5.1 Requisitos de Desempenho

| Requisito | Descrição |
|-----------|--------------------------------------------------|
| [RD01]() | O sistema deve permitir que o chat consiga ser usado pelo maior número de pessoas simultaneamente. |
| [RD02](https://www.reddit.com/r/Twitch/comments/2xa024/what_is_the_record_for_most_concurrent_views_on/) | O sistema deve permitir que a stream consiga ser visualizada pelo maior número de pessoas simultaneamente.|
| [RD03](https://discuss.dev.twitch.tv/t/max-messages-per-user-channel-ip/6321) | O sistema deve permitir no máximo 20 mensagens/comandos a cada 30 segundos por um usuário no chat.|
| [RD04](https://discuss.dev.twitch.tv/t/max-messages-per-user-channel-ip/6321) | O sistema deve permitir no máximo 100 mensagens/comandos a cada 30 segundos por moderadores no chat.|
| [RD05](https://help.twitch.tv/customer/portal/articles/1262922-open-broadcaster-software#GeneralSettings) | O sistema deve permitir que a resolução da stream seja de 240p, 360p, 480p, 720p ou 1080p.|
| [RD06](https://blog.twitch.tv/on-channel-following-limits-33997332dd34) | O sistema deve permitir que um usuário siga no máximo 2000 canais.|
| [RD07](https://blog.twitch.tv/on-channel-following-limits-33997332dd34) | O sistema deve permitir que um usuário adicione no máximo 500 amigos.|

## 6. Suportabilidade
### 6.1 Requisitos de Suportabilidade

| Requisito | Descrição |
|-----------|--------------------------------------------------|
| [RS01](https://help.twitch.tv/customer/portal/articles/2489984-supported-browser-versions) | O sistema deverá operar nos navegadores Google Chrome, Mozilla Firefox,  Apple Safari,  Microsoft Edge e Internet Explorer 11, atualizados na última versão lançada. |
| [RS02](https://help.twitch.tv/customer/en/portal/topics/301855-twitch-mobile-applications/articles) | O sistema deverá operar em iOS (a partir da versão 9.0) e Android por meio de um aplicativo ou em navegadores mobile. |