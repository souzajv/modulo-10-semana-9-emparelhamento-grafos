# Módulo 10 — Teoria de Grafos: emparelhamento

---

## Enunciado

### 1. Emparelhamento máximo

Informe, justificando, o tamanho do emparelhamento máximo nos seguintes grafos:

a) Grafo completo $K_6$

b) Grafo completo $K_7$

c) Grafo bipartido completo $K_{20,21}$

d) Grafo bipartido completo $K_{25,25}$

e) Grafo em caminho $P_9$

f) Grafo em ciclo $C_5$

**Observações:**

- Na notação $P_m$, $m$ é o número de **arestas**, não de vértices.
- $B_{20,21}$ e $K_{20,21}$ denotam o mesmo grafo bipartido completo.

### 2. Emparelhamento perfeito

Quais dos emparelhamentos máximos da questão anterior são **perfeitos**? Justifique em cada caso.

---

## Conceitos que usei

Um **emparelhamento** é um conjunto de arestas sem vértices em comum. O **tamanho** $|M|$ é o número de arestas. Denoto por $\nu(G)$ o tamanho de um emparelhamento **máximo**.

Um emparelhamento é **perfeito** quando todo vértice pertence a alguma aresta de $M$. Isso só pode ocorrer se $|V|$ for par e $\nu(G) = |V|/2$.

Sempre vale a cota $|M| \leq \lfloor |V|/2 \rfloor$, pois cada aresta cobre dois vértices distintos.

---

## 1) Tamanho do emparelhamento máximo

### a) $K_6$

O grafo completo com 6 vértices tem $|V| = 6$. Como toda aresta entre pares distintos existe, basta particionar os vértices em 3 pares.

**Cota superior:** $\nu(K_6) \leq \lfloor 6/2 \rfloor = 3$.

**Exemplo:** $M = \{v_1v_2,\ v_3v_4,\ v_5v_6\}$.

$$
\boxed{\nu(K_6) = 3}
$$

### b) $K_7$

Com 7 vértices, no máximo 3 pares podem ser formados e sobra 1 vértice sem par.

**Cota superior:** $\nu(K_7) \leq \lfloor 7/2 \rfloor = 3$.

**Exemplo:** $M = \{v_1v_2,\ v_3v_4,\ v_5v_6\}$.

$$
\boxed{\nu(K_7) = 3}
$$

### c) $K_{20,21}$

Partições $A$ ($|A| = 20$) e $B$ ($|B| = 21$); toda aresta entre $A$ e $B$ existe.

Cada aresta do emparelhamento consome um vértice de $A$ e um de $B$. Como $|A| = 20$, não dá para ter mais de 20 arestas disjuntas.

Emparelho cada $a_i \in A$ com um $b_i \in B$ distinto ($i = 1,\ldots,20$).

$$
\boxed{\nu(K_{20,21}) = \min(20, 21) = 20}
$$

### d) $K_{25,25}$

As duas partições têm 25 vértices. Uma bijeção entre elas gera 25 arestas disjuntas.

$$
\boxed{\nu(K_{25,25}) = 25}
$$

### e) $P_9$

Pela notação do enunciado, $P_9$ tem **9 arestas**, logo

$$
|V| = 9 + 1 = 10 \text{ vértices}.
$$

O caminho é $v_1\text{—}v_2\text{—}\cdots\text{—}v_{10}$.

**Cota superior:** $\nu \leq \lfloor 10/2 \rfloor = 5$.

**Construção:** $M = \{v_1v_2,\ v_3v_4,\ v_5v_6,\ v_7v_8,\ v_9v_{10}\}$.

![Emparelhamento máximo em P_9](assets/01-P9-emparelhamento.png)

$$
\boxed{\nu(P_9) = 5}
$$

### f) $C_5$

Ciclo com 5 vértices: $v_1v_2v_3v_4v_5v_1$.

**Cota superior:** $\nu \leq \lfloor 5/2 \rfloor = 2$.

Três arestas disjuntas usariam 6 incidências de vértice, mas só existem 5 — impossível.

**Exemplo:** $M = \{v_1v_2,\ v_4v_5\}$; o vértice $v_3$ fica sem par.

![Emparelhamento máximo em C_5](assets/02-C5-emparelhamento.png)

$$
\boxed{\nu(C_5) = 2}
$$

---

## 2) Quais emparelhamentos máximos são perfeitos?

| Grafo | Vértices | ν(G) | Perfeito? |
|-------|----------|------|-----------|
| a) K₆ | 6 | 3 | **Sim** |
| b) K₇ | 7 | 3 | **Não** |
| c) K₂₀,₂₁ | 41 | 20 | **Não** |
| d) K₂₅,₂₅ | 50 | 25 | **Sim** |
| e) P₉ | 10 | 5 | **Sim** |
| f) C₅ | 5 | 2 | **Não** |

### Justificativas

**a) $K_6$ — Sim.** $|V| = 6$ é par e $\nu = 3 = |V|/2$. Todo emparelhamento máximo usa os 6 vértices.

**b) $K_7$ — Não.** $|V| = 7$ é ímpar; em qualquer emparelhamento, pelo menos 1 vértice fica sem aresta.

**c) $K_{20,21}$ — Não.** $|V| = 41$ é ímpar. O emparelhamento máximo casa os 20 vértices de $A$, mas 1 vértice de $B$ permanece isolado.

**d) $K_{25,25}$ — Sim.** $|V| = 50$ e $\nu = 25$. Uma permutação entre as partições satura todos os vértices.

**e) $P_9$ — Sim.** $|V| = 10$ e o emparelhamento $(v_1,v_2), (v_3,v_4), \ldots, (v_9,v_{10})$ tem tamanho 5 e cobre todos os vértices.

**f) $C_5$ — Não.** $|V| = 5$ é ímpar e $\nu = 2 < |V|/2$. Todo emparelhamento máximo deixa exatamente 1 vértice sem par.

---

## Resumo

| Item | Grafo | ν(G) | Perfeito? |
|------|-------|------|-----------|
| a | K₆ | 3 | Sim |
| b | K₇ | 3 | Não |
| c | K₂₀,₂₁ | 20 | Não |
| d | K₂₅,₂₅ | 25 | Sim |
| e | P₉ | 5 | Sim |
| f | C₅ | 2 | Não |

---

## Conferência

Confirmei os valores de $\nu(G)$ para $K_6$, $K_7$, $P_9$ e $C_5$ por enumeração; para $K_{20,21}$ e $K_{25,25}$ usei $\nu(K_{m,n}) = \min(m,n)$. A condição de perfeição ($|V|$ par e $\nu = |V|/2$) bate com todos os casos.
