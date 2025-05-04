# Mínimos Quadrados Móveis

_Data: 04 de Maio de 2025_

_Resumo feito com ajuda do DeepSeek_

O **Método dos Mínimos Quadrados Móveis** (_Moving Least Squares_ - MLS) é uma técnica de aproximação usada para ajustar superfícies ou funções a um conjunto de pontos dispersos, sendo muito utilizada em computação gráfica, elementos finitos sem malha (meshfree methods) e reconstrução de superfícies.

## Princípio Básico

O MLS é uma extensão do método tradicional dos mínimos quadrados, mas com a diferença de que os pesos dos pontos variam de acordo com a posição de avaliação. Isso significa que a aproximação é local, ou seja, os pontos mais próximos da região de interesse têm maior influência no resultado.

## Funcionamento do MLS
Dado um conjunto de pontos { $x_i,y_i$ } $^n_{i=1}$, queremos aproximar uma função $f(x)$ na forma:

$$f(x) \approx \hat{f}(x) = \sum_{j=1}^m p_j(x)a_j(x) = \mathbf{p}^T(x)\mathbf{a}(x)$$

