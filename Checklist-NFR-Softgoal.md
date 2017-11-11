Checklist de inspeção do NFR Softgoal<br>
Inspetor: Vinícius Oliveira <br>
Data: 06/11/2016

### Checklist dos itens de inspeção

- [x] [NFR softgoal](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Checklist-NFR-Softgoal#1---nfr-softgoal)
- [x] [Operacionalização](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Checklist-NFR-Softgoal#2---nome-da-operacionaliza%C3%A7%C3%A3o)
- [x] [Claim Softgoal](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Checklist-NFR-Softgoal#3---claim-softgoal)
- [x] [Contribuições](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Checklist-NFR-Softgoal#4---contribui%C3%A7%C3%B5es)
- [x] [Labels](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Checklist-NFR-Softgoal#5---labels)
- [x] [Propagação de impactos](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Checklist-NFR-Softgoal#6---propaga%C3%A7%C3%A3o-de-impacto)

### 1 - NFR Softgoal
| **Item de Inspeção** | NFR softgoal|
|------------------|---|
|      **Questões**     | 1. O nome do NFR Softgoal reflete uma característica abstrata dos sistema, do qual se pretende ponderar  se será ou não implementada? <br><br> 2. Os softgoals estão localizados acima de suas operacionalizões ou de seus softgoals decompostos?|
| **Resposta**         | 1. Não <br> 2. Sim |
| **Modificações**     | Nenhuma  |

### 2 - Operacionalização
| **Item de Inspeção** | operacionalização|
|------------------|---|
|      **Questões**     | 3. O nome da operacionalização devem ser escritas no infinitivo e refletem uma forma exequível de realizar ou não as características abstratas, demonstrando uma ação, execução ou funcionalidade ?<br><br> 4. Em uma decomposição de operacionalização a operação pai está localizada acima das operacionalização filhas? |
| **Resposta**         | 3. Não<br> 4. Sim  |
| **Modificações**     | Nenhuma  |

### 3 - Claim Softgoal
| **Item de Inspeção** | Claim Softgoal|
|------------------|---|
|      **Questões**     | 5. O claim softgoal é um registro que expõem e esclarece algum ponto particular do modelo?<br><br>6. Foi usado linguagem natural na descrição do claim softgoal ?|
| **Resposta**         | 5. Sim<br>6. Sim  |
| **Modificações**     | Nenhuma  |

### 4 - Contribuições
| **Item de Inspeção** | Contribuições|
|------------------|---|
|      **Questões**     | 7. As contribuições são relações entre softgoals, entre operacionalizações ou entre softgoal e operacionalizações?<br><br>8. Se houver contribuições são um entre estes:<br>**Make**: FILHO com contribuição tão positiva a ponto de satisfazer o PAI sob a perspectiva dos envolvidos.<br>**Símbolo**: ++.<br>**Help**: FILHO com contribuição positiva parcial, que sozinho não chega a satisfazer o PAI sob a perspectiva dos envolvidos.<br>**Símbolo**:+.<br>**Unknown**: FILHO não afeta o PAI.<br>**Símbolo**:?.<br>**Hurt**: FILHO com contribuição negativa parcial, que sozinho não chega a negar o PAI sob a perspectiva dos envolvidos.<br>**Símbolo**:-.<br>**Break**: FILHO com contribuição tão negativa a ponto de negar o PAI sob a perspectiva dos envolvidos.<br>**Símbolo**:--.<br>**Some +**:FILHO com contribuição positiva, cuja intensidade não se pode determinar.<br>**Símbolo**: Some +.<br>**Some -**: FILHO com contribuição negativa, cuja intensidade não se pode determinar.<br>**Símbolo**: Some -.<br>**And**: “Pai” é satisfeito se_somente_se todos os “filhos” forem satisfeitos sob a perspectiva dos envolvidos.<br>**Símbolo**:AND.<br>**Or**: “Pai” é satisfeito se_somente_se um dos “filhos” é satisfeito sob a perspectiva dos envolvidos.<br>**Símbolo**:OR.<br>**Equal**: Ambos compartilham o mesmo label.<br>**Símbolo**:=.     |
| **Resposta**         | 7. Sim<br>8. Sim  |
| **Modificações**     | Nenhuma  |

### 5 - Labels
| **Item de Inspeção** | Labels|
|------------------|---|
|      **Questões**     | 9. Todas as operacionalizações e softgoals estão indicadas a sua respectiva satisfação.<br><br>10.  As labels são utilizadas para indicar o cumprimento de um softgoal e é representada em um entre esses:<br>**Satisficed**: Softgoal pode ser cumprido segundo a análise, portanto, escolhido para ser implementado.<br>**Representação**: Um símbolo de checado ✔.<br>**Weakly Satisficed**: Existem indicadores positivos para o cumprimento do softgoal.<br>**Representação**: A letra dáblio com um sinal de mais sobrescrito <strong>W+</strong><br>**Undecided**: Realização do softgoal nem pode ser confirmada nem negada.<br>**Representação**: A letra <strong>U</strong><br>**Weakly Denied**: Existem indicadores contras para o pleno cumprimento do softgoal.<br>**Representação**: A letra dáblio com um sinal de menos sobrescrito <strong>W-</strong><br>**Denied**: Softgoal não pode ser cumprido segundo a análise, portanto, não escolhido para ser implementado.**Representação**: A letra <strong>X</strong><br>**Conflict**: Existem conflitos de interesse para o cumprimento do softgoal; alguns indicadores positivos outros negativos.<br>**Representação**: Um símbolo de um raio |
| **Resposta**         | 9. Não<br>10. Sim  |
| **Modificações**     | Nenhuma  |

### 6 - Propagação de impacto

| **Item de Inspeção** | Impacto|
|------------------|---|
|      **Questões**     | 11. Caso exista decomposição de uma operacionalização, a avaliação de impacto ocorreu da operacionalização filha a operacionalização decomposta?<br><br> 12. Caso exista decomposição de um softgoal, a avaliação de impacto ocorreu do softgoal filho ao softgoal decomposto?<br><br>  |
| **Resposta**         | 11. Não <br>12. Sim  |
| **Modificações**     | Nenhuma  |
