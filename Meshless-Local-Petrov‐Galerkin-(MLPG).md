# Meshless Local Petrov-Galerkin (MLPG)

_Data: 03 de Maio de 2025_ 

_Resumo feito com o DeepSeek_

O MLPG (Meshless Local Petrov-Galerkin) é um método numérico que elimina completamente a necessidade de uma malha (não usa elementos finitos tradicionais). Utiliza nuvens de pontos para representar o domínio. Aplica o Petrov-Galerkin localmente, permitindo funções de teste diferentes das funções de forma. Foi proposto por Atluri e Zhu (1998) como uma alternativa aos métodos baseados em malha, sendo útil para problemas com:

* Grandes deformações
* Propagação de Trincas
* Problemas com domínios complexos

## Princípios Fundamentais do MLPG
### Formulação Básica
O MLPG é baseado na forma fracionada local da EDP. Dada uma equação:

$$\Lambda(u) = f \hspace{1cm} \text{em um domínio} \ \Omega$$

a forma fracionada em um subdomínio local $\Omega_s$ (ao redor de um nó) é:

$$\int_{\Omega_s} v \cdot (\Lambda(u) - f)d \Omega = 0$$

onde:
* $v$ é a função de teste (escolhida livremente, diferente da função de forma).
* $u$ é aproximado usando funções de base (ex: MLS, RPIM)

### Funções de Forma (Aproximação Meshless)
Como não há malha, o MLPG usa aproximações como:
* Moving Least Squares (MLS) → Suavidade alta, mas não interpola nós exatamente.
* Radial Point Interpolation (RPIM) → Interpola exatamente nos nós, mas pode ter custo maior.

### Domínios Locais de Integração
* Cada nó tem um subdomínio de integração (círculo/esfera em 2D/3D).
* A integração é feita apenas nesses subdomínios, sem necessidade de conectividade global.

### Vantagens do MLPG
> Totalmente meshless → Ideal para problemas com grandes deformações ou trincas.  
> Flexibilidade nas funções de teste → Pode melhorar estabilidade numérica.  
> Adaptabilidade fácil → Refinamento só requer adicionar mais nós.  
> Trata descontinuidades naturalmente → Não precisa de remalhagem.  

### Desafios e Aplicações
**Desafios**

✖ Custo computacional → Integração em subdomínios locais pode ser mais cara que MEF tradicional.  
✖ Dificuldade na imposição de condições de contorno → Funções MLS não interpolam nós exatamente.  
✖ Seleção de parâmetros → Tamanho do subdomínio e função de teste afetam resultados.  

**Aplicações**

Mecânica da Fratura (propagação de trincas sem remalhagem).  
Problemas com grandes deformações (ex: metalurgia, biomecânica).  
Dinâmica de fluidos complexos (interação fluido-estrutura).  
Problemas com domínios irregulares (geotecnia, materiais compósitos).  

### Comparação com outros métodos Meshless
Método | Base de Aproximação | Integração | Petrov-Galerkin?
--- | --- | --- | ---
MLPG | MLS / RPIM | Local | Sim
EFG | MLS | Global | Não (Galerkin)
RPIM | Funções Radiais | Global | Não (Galerkin)
SPH | Kernel smoothing | Partículas | Não (colocação)

### Implementação Prática do MLPG
1. Discretização: Distribuir nós no domínio.
2. Aproximação: Usar MLS/RPIM para criar funções de forma.
3. Integração local: Definir subdomínios $\Omega_s$​ e integrar.
4. Impor condições de contorno: Técnicas como penalização ou Lagrangeanos.
5. Resolver o sistema linear resultante.

### Tópicos-Chave para Estudo
Para se aprofundar no MLPG, é importante priorizar o entendimento sobre os seguintes tópicos:

1. **Formulação fracionada local** (como a integração em subdomínios $\Omega_s$ funciona).
2. **Escolha das funções de teste** $v$ (Petrov-Galerkin vs Galerkin)
3. **Integração nodal e estabilização** (como evitar hourglass modes).
4. **Aplicações em não-linearidades** (plasticidade, contato).

Alguns desses serão debatidos ainda nessa página, outros são/serão destrinchados separadamente, quando disponíveis os links estarão abaixo: 
* [Integração Nodal](https://hackmd.io/@xCTYMD0cSH6tPqcQwui0Sw/ryXnC-nygl)

---

## Funções de Teste $v$
A função de teste $v$ é uma ferramenta matemática que ajuda a "projetar" a equação diferencial em um espaço de funções mais simples. Algumas propriedades da função de teste incluem:

1. Escolha Livre (Petrov-Galerkin)
* No método clássico de Galerkin, $v$ é escolhida igual à função de forma (base $\phi_j$).
* No MLPG, $v$ pode ser diferente, o que oferece maior flexibilidade. Exemplos comuns: Funções constantes por partes, Funções de Dirac (para métodos de colocação), Funções suaves (ex.: polinômios).

2. Suporte Local
* $v$ é não-nula apenas no subdomínio $\Omega_s$ associado a um nó
* Fora de $\Omega_s$, $v=0$

3. Interpretação Física
* $v$ age como um "peso" que mede o resíduo $(\Lambda(u) - f)$ dentro de $\Omega_s$
* A equação fracionada impõe que o resíduo seja "ortogonal" a $v$.

**Comparação com Galerkin Tradicional**

Aspecto | MLPG (Petrov-Galerkin) | MEF Clássico (Galerkin)
--- | --- | ---
Função de teste | $v \neq \phi_j$​ (livre escolha) | $v = \phi_j$​ ​ (igual à base)
Integração | Local ($\Omega_s$​) | Global (elementos da malha)
Aplicações | Problemas com descontinuidades | Domínios bem comportados

**Apontamentos**
1. Como escolher $v$?
* Em problemas de elasticidade, $v$ pode ser uma função constante ou linear.
* Para equações de convecção-difusão, $v$ pode incluir termos upwind.

Tipo de $v$| Vantagem | Exemplo
--- | --- | --- 
Constante | Simplicidade | $v=1$ em ($\Omega_s$​)
Linear    | Melhor precisão | $v=x$
Função de Dirac |​ Reduz as colocações pontuais | $v = \delta(x - x_i)$

2. A integração local é precisa?
* Depende da quadratura usada em $\Omega_s$. Pontos de Gauss são comuns.
* Subdomínios muito pequenos podem levar a erros.

3. Isso torna o MLPG mais lento que o MEF?
* Pode ser, devido à integração em múltiplos subdomínios. Otimizações (como seleção adaptativa de $\Omega_s$) ajudam.









