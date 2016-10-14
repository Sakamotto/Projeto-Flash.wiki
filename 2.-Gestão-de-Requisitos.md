# Introdução
O  propósito  do  processo  Gerência  de  Requisitos  é  gerenciar  os  requisitos  do produto e dos componentes do produto do projeto e identificar inconsistências entre os requisitos, os planos do projeto e os produtos 
de trabalho do projeto. (MPS.BR, 2012)

# Motivação
Como já mencionado, o coordenador do curso BSI tem um grande problema na hora de distribuir a carga horária dos professores de uma determinada disciplina em um determinado espaço (laboratório/sala de aula), e precisa analisar diversos fatores internos e externos que impactam nesse processo.

O processo utilizado atualmente não é 100% eficaz e possui falhas. Quando essas falhas ocorrem, ele precisa alterar manualmente as alocações de horários, o que torna o processo ainda mais difícil. Sendo assim, nos parece viável construir uma solução que contemple a maior parte possível das restrições de forma que minimize ao máximo ou não necessite de intervenção manual.

# Minimundo

O coordenador de curso de Bacharelado em Sistemas de Informação do Ifes Campus Serra enfrenta problemas para elaborar o horário de cada semestre para os três cursos (técnico e graduação), pois é uma tarefa muito complexa, na qual tem de ser levado em conta diferentes regras e restrições. Além disso, envolve a disponibilidade de professores, salas, laboratórios, alunos (restrições e questões), e mais cessões de docentes para (e da) Automação e Cefor. Atualmente existe um software que o apoia. Porém, o atual software não ajuda muito, pois não atende algumas restrições.

Para alocar uma disciplina, o professor deve ter disponibilidade para atendê-la. A carga horária de cada professor não pode exceder um total de quarenta horas semanais. Cada professor precisa ter um intervalo mínimo de onze horas entre um determinado dia e o dia seguinte. Os professores também não devem ter um intervalo de mais de três horas em um dia. É desejável que os professores que moram mais perto do Campus, sejam alocados para os primeiros horários de aula do dia. É desejável que professores que moram longe, não estejam alocados a partir das 15 horas.

É desejável que as disciplinas e suas respectivas disciplinas que são pré-requisitos, estejam definidas no mesmo horário. Por exemplo, Cálculo 1 e Cálculo 2. As aulas da graduação devem terminar no máximo às 13:20.

Os setores administrativos precisam de horários para cuidar dos espaços, incluindo as salas e laboratórios. Tem que ser disponibilizado um laboratório para os alunos estudarem e um laboratório exclusivo para TCC e Projeto Integrador. É necessário que haja horários vagos para que um professor possa usar sempre que preciso (conforme dito em um recado no facebook).

#Modelo Estrutural

O modelo conceitual estrutural visa capturar e descrever as informações (classes, associações e atributos) que o sistema deve representar para prover as funcionalidades do sistema. A seguir, são apresentados os diagramas de classes de cada um dos subsistemas identificados no contexto deste projeto.

#### Diagrama de Classes: Controle de Curso
![Controle de Curso](https://github.com/Sakamotto/Projeto-Flash/blob/master/01.Analise/02.Modelo%20Conceitual/Diagrama_Classes_Analise/ControleCurso.png?raw=true)


#### Diagrama de Classes: Controle de Alocação
![Controle de Locação](https://github.com/Sakamotto/Projeto-Flash/blob/master/01.Analise/02.Modelo%20Conceitual/Diagrama_Classes_Analise/ControleAlocacao.png?raw=true)


#Especificação de Requisitos

Os requisitos abaixo foram obtidos a partir de uma entrevista com os interessados no sistema conforme especifica a SOFTEX em [MPS.BR](http://www.softex.br/wp-content/uploads/2013/07/MPS.BR_Guia_Geral_Software_2012-c-ISBN-1.pdf) (2012, p.29)  **GRE 1** do modelo de referência 

A equipe avaliou e entendeu os requisitos de forma objetiva, comprometendo-se com a implementação dos mesmos. Conforme especifica o item **GRE 2** do [MPS.BR](http://www.softex.br/wp-content/uploads/2013/07/MPS.BR_Guia_Geral_Software_2012-c-ISBN-1.pdf).


###Requisitos Funcionais
![Requisitos Funcionais](http://i.imgur.com/FZI2dds.jpg)

###Regras de Negócio
![Regras de Negócio](http://i.imgur.com/ZNYkUil.jpg)

#Rastreabilidade de Requisitos
A imagem abaixo mostra um grafo de dependencias de requisitos. O nó de origem é a dependência do nó de destino.


![Grafo de Dependências de Requisitos](http://i.imgur.com/JDww1Bq.png)

#Dicionário de Dados


