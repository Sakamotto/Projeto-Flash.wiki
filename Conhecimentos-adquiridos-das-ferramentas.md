# Drools


# OptaPlanner

**Erro sutil**

Durante a implementação do trabalho, desenvolvemos algumas rules em Drools. As regras contidas no arquivo DRL estavam sintaticamente corretas. Porém, os resultados não eram consistentes. Tentamos de todas as formas encontrar a solução para esse problema. A solução foi encontrada ao lermos a documentação do OptaPlanner em que dizia:

> A problem fact is any JavaBean (POJO) with getters that does not change during planning. Implementing the interface Serializable is recommended (but not required). ([OPTAPLANNER DOCS](https://docs.optaplanner.org/6.4.0.Final/optaplanner-docs/html_single/index.html#plannerConfiguration), cap. 4.3.2. Problem Fact)

que é recomendável que os Problem Facts implementem a interface Serializable.