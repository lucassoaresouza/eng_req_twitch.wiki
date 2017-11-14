Checklist de inspeção do Diagrama de Caso de Uso<br>
Autor: Taynara Carvalho <br>
Data: 04/11/2016

### Checklist dos itens de inspeção

- [x] [Nome do ator](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Checklist-Diagrama-de-Caso-de-Uso#1---nome-do-ator)
- [x] [Nome do caso de uso](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Checklist-Diagrama-de-Caso-de-Uso#2---nome-do-caso-de-uso)
- [x] [Relacionamento entre atores e casos de uso](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Checklist-Diagrama-de-Caso-de-Uso#3---relacionamento-entre-atores-e-casos-de-uso)
- [x] [Relacionamento entre casos de uso e casos de uso](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Checklist-Diagrama-de-Caso-de-Uso#4---relacionamento-entre-casos-de-uso-e-casos-de-uso-se-houver)
- [x] [Relacionamento entre casos de uso e atores](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Checklist-Diagrama-de-Caso-de-Uso#5---relacionamento-entre-casos-de-uso-e-atores)
- [x] [Relacionamento de inclusão](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Checklist-Diagrama-de-Caso-de-Uso#6---relacionamento-de-inclus%C3%A3o)
- [x] [Relacionamento de extensão](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Checklist-Diagrama-de-Caso-de-Uso#7---relacionamento-de-extens%C3%A3o)
- [x] [Relacionamento de generalização](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Checklist-Diagrama-de-Caso-de-Uso#8---relacionamento-de-generaliza%C3%A7%C3%A3o)
- [x] [Relacionamento entre atores e atores](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Checklist-Diagrama-de-Caso-de-Uso#9---relacionamento-entre-atores-e-atores)
- [x] [Breve descrição ](https://github.com/lucassoaresouza/eng_req_twitch/wiki/Checklist-Diagrama-de-Caso-de-Uso#10---breve-descri%C3%A7%C3%A3o)

### 1 - Nome do ator
| **Item de Inspeção** | Nome do ator|
|------------------|---|
|      **Questões**     | 1. O nome do ator reflete o seu papel no sistema, evitando títulos de cargos, nomes de áreas ou atividades relacionadas com a estrutura da organização?  |
| **Resposta**         | Sim  |
| **Modificações**     | Nenhuma  |

### 2 - Nome do caso de uso
| **Item de Inspeção** | Nome do caso de uso |
|------------------|---|
|      **Questões**     | 2. O nome do caso de uso utiliza verbo seguido de substantivo(s), podendo o substantivo ter adjetivo, e o verbo se encontra no modo infinitivo ou no modo indicativo em tempo presente, e utiliza a voz ativa ao invés da passiva? (Ex: “Imprimir atestado” ou “Imprime atestado” e não “Impressão de atestado” ou “Atestado impresso”).<br> <br> 3. O nome do caso de uso é de fácil compreensão e evita a utilização de verbos ou substantivos específicos de sistemas, de forma a tornar difícil a compreensão para o leitor, clientes e usuários?<br> <br> 4. O nome do caso de uso reflete funções de forma agrupada com um resultado de valor para o usuário, sem derivar-se em múltiplos casos de uso que poderiam ser agrupados? <br> <br> 5. Os casos de uso evitam a utilização de especificação de múltiplos relatórios ou CRUD (Create, Retrieve, Update, Delete ou Criar,Consultar com finalidade de cadastro,Atualizar, Deletar), havendo no máximo um caso de uso genérico para todos os cadastros? (Ex: “Gerenciar Cadastros”, “Visualizar Relatórios”). <br> |
| **Resposta**         | 2. Não <br> 3. Sim <br> 4. Não <br> 5. Sim  |
| **Modificações**     | Foi modificado o nome dos casos de uso e feito um caso de uso geral  |

### 3 - Relacionamento entre atores e casos de uso
| **Item de Inspeção** | Relacionamento entre atores e casos de uso |
|------------------|---|
|      **Questões**     | 6. Cada ator tem relacionamento com ao menos um caso de uso e é representado por uma linha sólida, podendo ou não ser seguida de uma flecha aberta indicando a direção da invocação inicial do relacionamento?|
| **Resposta**         | Sim  |
| **Modificações**     | Nenhuma  |

### 4 - Relacionamento entre casos de uso e casos de uso (se houver)
| **Item de Inspeção** | Relacionamento entre casos de uso e casos de uso (se houver) |
|------------------|---|
|      **Questões**     | 7. Se houver relacionamentos entre casos de uso e casos de uso, são um entre estes: <br> **Relacionamento de Inclusão**: Representado por uma linha hifenizada, seguida de flecha aberta apontando para o caso de uso incluído, sendo este o oposto do caso de uso base, com estereótipo que indique a inclusão << include >>? <br>  **Relacionamento de Extensão**: Representado por uma linha hifenizada, seguida de uma flecha aberta apontando para o caso de uso base, seguida de estereótipo que indique a extensão << extend >>? Relacionamento de Generalização: Representado por uma linha sólida, seguida de uma flecha fechada, sendo na origem o caso de uso especializado e no destino o caso de uso genérico? |
| **Resposta**         | Sim  |
| **Modificações**     | Nenhuma  |

### 5 - Relacionamento entre casos de uso e atores
| **Item de Inspeção** | Relacionamento entre casos de uso e atores |
|------------------|---|
|      **Questões**     | 9. Cada caso de uso tem relacionamento com ao menos um ator (excetuando-se casos de uso incluídos, de extensão de generalização) e é representado por uma linha sólida, podendo ou não ser seguida de uma flecha aberta indicando a direção da invocação inicial do relacionamento?  |
| **Resposta**         | Sim  |
| **Modificações**     | Nenhuma  |

### 6 - Relacionamento de inclusão 
| **Item de Inspeção** | Relacionamento de inclusão (se houver) |
|------------------|---|
|      **Questões**     | 10. Se houver caso de uso incluído, ele utilizado para dividir suas funcionalidades, portanto em relacionamento de inclusão com mais de um caso de uso?  |
| **Resposta**         | Sim  |
| **Modificações**     | Nenhuma  |

### 7 - Relacionamento de extensão
| **Item de Inspeção** | Relacionamento de extensão (se houver) |
|------------------|---|
|      **Questões**     | 11. Se houver caso de uso de extensão, ele é utilizado sob as seguintes situações: funcionalidades adicionadas a um produto existente, funcionalidades que podem ser compradas separadamente, descrições de exceções que são tão complexas que se tornam maiores do que o caso de uso de base, funcionalidades que serão introduzidas em versões posteriores?  |
| **Resposta**         | Sim  |
| **Modificações**     | Nenhuma  |

### 8 - Relacionamento de generalização
| **Item de Inspeção** | Relacionamento de generalização (se houver) |
|------------------|---|
|      **Questões**     | 12. Se houver caso de uso especializado, advindo de um relacionamento de generalização, ele é utilizado para representar o reuso de um caso de uso em famílias de sistemas com funcionalidades variáveis?  |
| **Resposta**         | Sim  |
| **Modificações**     | Nenhuma  |

### 9 - Relacionamento entre atores e atores
| **Item de Inspeção** | Relacionamento entre atores e atores (se houver) |
|------------------|---|
|      **Questões**     | 13. Se houver relacionamento entre atores e atores, ele é de generalização, representado por uma linha sólida seguida de uma flecha fechada, sendo na origem o ator especializado e no destino o ator generalizado? <br> <br> 14. Se houver relacionamento entre os atores e atores, ele é utilizado apenas para representar que o ator especializado tem características comuns ao ator generalizado, mas também acessa casos de uso adicionais, evitando representar hierarquias como as de permissão de segurança ou hierarquias funcionais na organização?  |
| **Resposta**         | Sim  |
| **Modificações**     | Nenhuma  |

### 10 - Breve descrição
| **Item de Inspeção** | Breve descrição |
|------------------|---|
|      **Questões**     | 15. Há presença de breve descrição de atores, que especifica de forma clara o que eles representam? <br> <br> 6. Há presença de breve descrição de casos de uso, que especifica de forma clara o seu propósito? |
| **Resposta**         | Sim|
| **Modificações**     | Nenhuma  |

