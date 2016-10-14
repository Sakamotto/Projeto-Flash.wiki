## Introdução à Gestão de Qualidade

> [A qualidade de software é uma área de conhecimento da engenharia de software que objetiva garantir a qualidade do software através da definição e normatização de processos de desenvolvimento. Apesar dos modelos aplicados na garantia da qualidade de software atuarem principalmente no processo, o principal objetivo é garantir um produto final que satisfaça às expectativas do cliente, dentro daquilo que foi acordado inicialmente.](https://pt.wikipedia.org/wiki/Qualidade_de_software)

Como já vimos anteriormente, a MPS.BR fornece várias métricas para o processo de melhoria de Software. Dentro da gestão de qualidade, as seguinte medidas de nível F e os seguintes resultados são desejados:

* **GQA 1**: A aderência dos produtos de trabalho aos padrões, procedimentos e requisitos aplicáveis é avaliada objetivamente, antes dos produtos serem entregues e em marcos predefinidos ao longo do ciclo de vida do projeto;
* **GQA 2**: A aderência dos processos executados às descrições de processo, padrões e procedimentos é avaliada objetivamente;
* **GQA 3**: Os problemas e as não-conformidades são identificados, registrados e comunicados;
* **GQA 4**: Ações corretivas para as não-conformidades são estabelecidas e acompanhadas até as suas efetivas conclusões. Quando necessário,o escalamento das ações corretivas para níveis superiores é realizado, de forma a garantir sua solução;


## Test Drive Development (TDD)

Desenvolvimento Orientado a Teste é o que a sigla TDD significa.
Segundo o DevMedia:
>[Basicamente o TDD se baseia em pequenos ciclos de repetições, onde para cada funcionalidade do sistema um teste é criado antes. Este novo teste criado inicialmente falha, já que ainda não temos a implementação da funcionalidade em questão e, em seguida, implementamos a funcionalidade para fazer o teste passar! Simples assim!](http://www.devmedia.com.br/test-driven-development-tdd-simples-e-pratico/18533)

Basicamente, o ciclo de desenvolvimento de testes de software é como no diagrama abaixo:

* Escrever um teste que não passa
* Adicionar a funcionalidade ao sistema
* Fazer o teste passar
* Refatorar o código
* Criar um novo teste

![Ciclo de Desenvolvimento de Software](http://i.imgur.com/vkcwyRB.png)

É isso mesmo! Você testa o código antes de criar o código :smile: !

## Behaviour Driven Development (BDD)

O Desenvolvimento Orientado a Comportamento é uma forma auto nível de representar os testes de seu sistemas. É como se fosse um caso de uso, que até mesmo o cliente consegue entender. O BDD facilita a colaboração entre

