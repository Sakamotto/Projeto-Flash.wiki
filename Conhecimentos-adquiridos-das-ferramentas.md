# Drools


# OptaPlanner

**Erro sutil**

Durante a implementação do trabalho, desenvolvemos algumas rules em Drools. As regras contidas no arquivo DRL estavam sintaticamente corretas. Porém, os resultados não eram consistentes. Tentamos de todas as formas encontrar a solução para esse problema. A solução foi encontrada ao lermos a documentação do OptaPlanner em que dizia que é recomendável que os Problem Facts implementem a interface Serializable.