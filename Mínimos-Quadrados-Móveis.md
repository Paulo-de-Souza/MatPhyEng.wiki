# Mínimos Quadrados Móveis

_Data: 04 de Maio de 2025_

_Resumo feito com ajuda do DeepSeek_

O **Método dos Mínimos Quadrados Móveis** (_Moving Least Squares_ - MLS) é uma técnica de aproximação usada para ajustar superfícies ou funções a um conjunto de pontos dispersos, sendo muito utilizada em computação gráfica, elementos finitos sem malha (meshfree methods) e reconstrução de superfícies.

## Princípio Básico

O MLS é uma extensão do método tradicional dos mínimos quadrados, mas com a diferença de que os pesos dos pontos variam de acordo com a posição de avaliação. Isso significa que a aproximação é local, ou seja, os pontos mais próximos da região de interesse têm maior influência no resultado.

## Funcionamento do MLS

### Definição da Função de Aproximação
Dado um conjunto de pontos { $x_i,y_i$ } $^n_{i=1}$, queremos aproximar uma função $f(x)$ na forma:

$$
f(x) \approx \hat{f}(x) = \sum_{j=1}^m p_j(x)a_j(x) = p^T(x)a(x)
$$

onde:

* $p(x)=[p_1(x),p_2(x),...,p_m(x)]^T$ é uma base de funções (geralmente polinômios).
* $a(x)=[a_1(x),a_2(x),...,a_m(x)]^T$ são coeficientes que variam com $x$.

### Minimização Ponderada Localmente

Para cada ponto de avaliação $x$, minimizamos o erro quadrático ponderado:

$$J(x) = \sum_{i=1}^n w_i(x) [\hat{f}(x_i)-y_i]^2$$

onde $w_i(x)$ é uma função de peso que decresce com a distância $|x - x_i|$ (ex: Gaussiana, spline cúbico).

### Solução para Coeficientes a(x)
Derivando $J(x)$ em relação a $a(x)$ e igualando a zero, obtemos:

$$a(x) = (P^TW(x)P)^{-1}P^TW(x)y$$

onde:

* $P$ é a matriz de base avaliada nos pontos $x_i$
* $W(x) = diag(w_1(x),w_2(x),...,w_n(x))$ 
* $y = [y_1,y_2,...,y_n]^T$

### Aproximação Final
Substituindo $a(x)$ na expressão de $\hat{f}(x)$, temos:

$$\hat{f}(x) = p^T(x)(P^TW(x)P)^{-1}P^TW(x)y$$

## Características Importantes
* **Suavidade:** A suavidade da aproximação depende da função de peso $wi(x)$ e da base $p(x)$.
* **Interpolação/Aproximação:** Se $w_i​(x) \rightarrow \infty$ quando $x  \infty x_i$, o MLS interpola os dados. Caso contrário, apenas aproxima.
* **Custo Computacional**: Como a matriz $P^T W(x)P$ deve ser invertida para cada $x$, o método pode ser computacionalmente intensivo.

## Aplicações
* Reconstrução de Superfícies: Usado em point cloud para gerar superfícies suaves.
* Métodos Sem Malha (Meshfree): Em simulações físicas onde malhas são difíceis de gerar.
* Computação Gráfica: Para deformação de objetos e animação.

## Resumo
O MLS é um método de aproximação local que usa ponderação por distância para ajustar funções a dados dispersos. Sua flexibilidade o torna útil em várias áreas, mas exige cuidado na escolha das funções de peso e base para garantir precisão e eficiência.



