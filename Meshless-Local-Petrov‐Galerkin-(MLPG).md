# Meshless Local Petrov-Galerkin (MLPG)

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

## Vantagens do MLPG
> Totalmente meshless → Ideal para problemas com grandes deformações ou trincas.  
> Flexibilidade nas funções de teste → Pode melhorar estabilidade numérica.  
> Adaptabilidade fácil → Refinamento só requer adicionar mais nós.  
> Trata descontinuidades naturalmente → Não precisa de remalhagem.  

## Desafios e Aplicações
**Desafios**

✖ Custo computacional → Integração em subdomínios locais pode ser mais cara que MEF tradicional.  
✖ Dificuldade na imposição de condições de contorno → Funções MLS não interpolam nós exatamente.  
✖ Seleção de parâmetros → Tamanho do subdomínio e função de teste afetam resultados.  

**Aplicações**

Mecânica da Fratura (propagação de trincas sem remalhagem).  
Problemas com grandes deformações (ex: metalurgia, biomecânica).  
Dinâmica de fluidos complexos (interação fluido-estrutura).  
Problemas com domínios irregulares (geotecnia, materiais compósitos).  

## Comparação com outros métodos Meshless
Método | Base de Aproximação | Integração | Petrov-Galerkin?
--- | --- | --- | ---
MLPG | MLS / RPIM | Local | Sim
EFG | MLS | Global | Não (Galerkin)
RPIM | Funções Radiais | Global | Não (Galerkin)
SPH | Kernel smoothing | Partículas | Não (colocação)

## Implementação Prática do MLPG
1. Discretização: Distribuir nós no domínio.
2. Aproximação: Usar MLS/RPIM para criar funções de forma.
3. Integração local: Definir subdomínios $\Omega_s$​ e integrar.
4. Impor condições de contorno: Técnicas como penalização ou Lagrangeanos.
5. Resolver o sistema linear resultante.





