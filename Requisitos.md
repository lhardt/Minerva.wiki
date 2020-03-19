# Documento de Requisitos 

## Histórico de alterações

| Data     | Versão | Descrição                 | Autor     | 
| :------: | :----: | :-----------------------: | :-------: | 
| 29/02/20 | 0.1    | Inicializando documento   | Léo Hardt |
| 07/03/20 | 0.2    | Adicionando Requisitos    | Léo Hardt |
| 08/03/20 | 0.3    | Mais um                   | Léo Hardt |
| 12/03/20 | 0.4    | Salas e Edições Pequenas  | Léo Hardt |
| 14/03/20 | 0.5    | Adicionando mais um       | Léo Hardt |
| 18/03/20 | 0.6    | Pressuposições            | Léo Hardt |

## Requisitos do Horário

**Pressuposições** ou *Assumptions*

- AS01: O cronograma abrange um Ciclo, que é dividido em Dias e Períodos;
- AS02: Há um número fixo de dias em um ciclo;
- AS03: Há um número fixo de períodos em um dia, que é o mesmo para qualquer outro dia;
- AS04: Todos os períodos tem igual tamanho;
- AS05: O currículo de uma turma para cada disciplina é um número exato de períodos por ciclo;

**Requisitos Obrigatórios** ou *Hard Constraints*:
- HC01: Nenhum professor pode ministrar duas aulas ao mesmo tempo;
- HC02: Nenhuma turma pode ter duas aulas ao mesmo tempo;
- HC03: O número de períodos utilizados para uma disciplina por uma turma em um ciclo deve ser o especificado no currículo escolar;
- HC04: Um único grupo de professores é responsável por ministrar todas as aulas de uma disciplina de uma turma;
- HC05: Uma sala pode ser ocupada, no máximo, por uma aula em qualquer dado período;
- HC06: Nenhuma sala será ocupada acima de sua capacidade;
- HC07: Nenhuma aula será dada em uma sala que não tenha as características necessárias;
- HC08: Uma aula só será ministrada por um professor (ou grupo de professores) que está capacitado para tal.

**Requisitos Opcionais** ou *Optional Constraints*:
- OC01: O professor deverá ou não ter um conjunto de períodos para a elaboração de suas aulas;
- OC02: Algumas aulas poderão ser previamente fixadas em alguns horários;
- OC03: Algumas professores poderão ser previamente fixados para ministrar aulas de algumas turmas;
- OC04: Algumas salas poderão ser previamente fixadas para abrigar algumas aulas;
- OC05: Algumas turmas podem ter um número máximo de aulas por dia por grupos de disciplina;
- OC06: Alguns professores podem ter um número máximo de aulas por dia por grupos de turmas;
- OC07: Pode haver, para cada turma, um horário fixo de entrada e de saída da instituição;
- OC08: Pode haver, para cada turma, a possibilidade de períodos vagos entre aulas;
- OC09: Uma sala pode ter disponibilidade limitada durante a um ciclo;

**Requisitos Ideais** ou *Soft Constraints*:
- SC01: As preferências de aula de cada turma, considerando o período em que a aula é dada;
- SC02: As preferências de aula de cada professor, considerando o período em que a aula é dada;
- SC03: Algumas disciplinas têm preferência quanto ao número de aulas geminadas;
- SC04: Podem ser definidas ordens de preferência por cada professor para o uso de salas para cada característica; 


## Requisitos Funcionais

- RF01: O usuário poderá criar bases de dados sobre escolas; 
- RF02: O usuário poderá gerenciar todas as informações a respeito de uma Escola;
- RF03: O usuário poderá fazer backup dos dados relativos a uma Escola a qualquer momento;
- RF04: O usuário poderá importar um backup a qualquer momento;
- RF05: O usuário poderá desfazer e refazer suas últimas 10 ações, de forma que nada será perdido por acidente;
- RF06: O usuário poderá criar relatórios relativos aos dados de uma Escola a qualquer momento.

## Requisitos Não Funcionais

**Usabilidade**

- RN01: O sistema possuirá, em todas as telas, uma seção de ajuda, que explique o que o usuário pode fazer no momento.
- RN02: O sistema possuirá, no mínimo, suporte total para a língua Português Brasileiro.

**Licença**

- RN03: O software será distribuído com uma licença livre, que atenda as demandas do Software Público Brasileiro.

**Navegação e Layout**

- RN04: O sistema contará com uma interface coerente, sempre no mesmo estilo.
- RN05: O sistema deverá ser compatível com as resoluções 800x600, 1024x768 e 1420x768.

**Documentação do Sistema**

- RN06: Deve haver uma página de documentação para caso de uso do sistema;
- RN07: Deve haver videoaulas cobrindo casos de uso básicos.
