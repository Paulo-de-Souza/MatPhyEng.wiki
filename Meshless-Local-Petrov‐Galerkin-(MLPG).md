# Meshless Local Petrov-Galerkin (MLPG)

O MLPG (Meshless Local Petrov-Galerkin) é um método numérico que elimina completamente a necessidade de uma malha (não usa elementos finitos tradicionais). Utiliza nuvens de pontos para representar o domínio. Aplica o Petrov-Galerkin localmente, permitindo funções de teste diferentes das funções de forma. Foi proposto por Atluri e Zhu (1998) como uma alternativa aos métodos baseados em malha, sendo útil para problemas com:

* Grandes deformações
* Propagação de Trincas
* Problemas com domínios complexos

## Princípios Fundamentais do MLPG
### Formulação Básica
O MLPG é baseado na forma fracionada local da EDP. Dada uma equação:

