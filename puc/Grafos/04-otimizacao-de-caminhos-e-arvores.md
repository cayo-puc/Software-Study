# Caminhos mínimos e árvores geradoras mínimas

> **Aulas identificadas no acervo:** AGM/Prim/Kruskal (12); Dijkstra (13); Bellman–Ford (14); Floyd–Warshall (15). Os exemplos numéricos e explicações aqui são complementações reproduzíveis, não transcrições dos slides.
>
> **Execução visual:** quadros selecionados dos slides mostram a notação e estados intermediários de Prim, Kruskal e Dijkstra. As tabelas com redes menores são exemplos didáticos completos para acompanhar cada atualização; não substituem nem fingem transcrever toda a animação dos slides.

## 1. Caminho mínimo

![Rede ponderada usada para ilustrar uma rota de menor custo.](imagens/rede-ponderada.svg)

**Figura 1.** Na rede não direcionada mostrada, o caminho S–A–C–T custa 4+2+1=7; S–B–S não é um caminho simples até T, e S–B–C–T custa 1+5+1=7. Pesos indicam custo e não distância visual. O exemplo serve para acompanhar relaxamentos de Dijkstra.

Em grafo ponderado, o custo de um caminho é a soma dos pesos das arestas. Caminho mínimo entre s e t tem menor custo entre os caminhos válidos. A escolha do algoritmo depende de direção, sinal dos pesos e se queremos uma origem ou todos os pares.

Formalmente, para caminho $P=(v_0=s,v_1,\ldots,v_k=t)$, seu custo é $w(P)=\sum_{i=0}^{k-1}w(v_i,v_{i+1})$. Distância $\delta(s,t)$ é o mínimo desses custos; se não existe caminho, vale $+\infty$. Com ciclos negativos alcançáveis que também levam ao destino, não há mínimo finito: é possível reduzir o custo repetindo o ciclo.

| Algoritmo | Cenário | Tempo típico com representação indicada | Peso negativo? |
|---|---|---:|---|
| Dijkstra | uma origem, pesos não negativos | $O((V+E)\log V)$, heap e listas | não |
| Bellman–Ford | uma origem | $O(VE)$ | sim; detecta ciclo negativo alcançável |
| Floyd–Warshall | todos os pares | $O(V^3)$, espaço $O(V^2)$ | sim, se não houver ciclo negativo relevante |

## 2. Dijkstra

![Exemplo de execução de Dijkstra nos slides: grafo direcionado, conjunto já processado e rótulos de distância/predecessor.](imagens/dijkstra-exemplo-slide-30.png)

**Figura 1. Fonte: slide 30 do PDF [“13-Caminho Mínimo - Dijkstra”](<Slides/13-Caminho Mínimo - Dijkstra.pdf>).** O slide acompanha uma execução: o conjunto $S$ contém vértices já escolhidos, e a tabela registra a melhor distância conhecida e o predecessor que permite reconstruir o caminho. Uma distância ainda infinita significa “nenhum caminho conhecido até agora”, não que o vértice não exista. Os valores mudam a cada relaxamento.

Mantém estimativas de distância. Em cada rodada, escolhe o vértice ainda não confirmado com a menor estimativa e examina suas arestas. **Relaxar** uma aresta u→v é perguntar: “chegar a v passando por u fica mais barato do que a melhor opção que eu já conheço?”. Em símbolos, compare $d[u]+w(u,v)$ com $d[v]$; se o primeiro valor for menor, atualize a distância de v e anote u como seu predecessor. Pesos não negativos são essenciais para que uma distância confirmada não melhore depois.

```text
dist[s] = 0; demais dist = infinito
fila de prioridade contém (0,s)
enquanto fila não vazia:
    (du,u) = extrair_mínimo
    se du != dist[u]: continue  # entrada obsoleta
    para cada arco u->v de peso w:
        se dist[u]+w < dist[v]:
            dist[v] = dist[u]+w; pai[v]=u
            inserir (dist[v],v)
```

Com heap binário e lista de adjacência: $O((V+E)\log V)$; memória $O(V+E)$. Não use em presença de aresta negativa: pode finalizar uma distância cedo demais.

**Invariante de correção:** quando o algoritmo extrai u com menor rótulo provisório, esse rótulo é a distância verdadeira. Suponha que exista caminho mais barato até u. Considere nesse caminho o primeiro vértice x ainda não fixado e seu predecessor y, que já foi fixado. Ao processar y, o algoritmo relaxou y–x; como todos os pesos são não negativos, o prefixo até x não custa mais que o caminho completo até u. Isso contradiz u ser o rótulo mínimo extraído. A hipótese de pesos não negativos entra exatamente nesse argumento.

### Exemplo passo a passo

Arestas não direcionadas: S–A(4), S–B(1), B–A(2), A–T(1), B–T(5). Inicialize S=0; os demais ∞.

1. Fixe S: A=4, B=1.
2. Fixe B (1): A melhora para 3; T=6.
3. Fixe A (3): T melhora para 4.
4. Fixe T (4). O caminho pai é S–B–A–T, custo $1+2+1=4$.

| Extração da fila | Relaxamentos feitos | Distâncias ao terminar essa extração (S,A,B,T) | Predecessores atualizados |
|---|---|---|---|
| inicial | — | (0,∞,∞,∞) | nenhum |
| S (0) | S–A: 0+4; S–B: 0+1 | (0,4,1,∞) | pai(A)=S; pai(B)=S |
| B (1) | B–A: 1+2 melhora 4→3; B–T: 1+5 | (0,3,1,6) | pai(A)=B; pai(T)=B |
| A (3) | A–T: 3+1 melhora 6→4 | (0,3,1,4) | pai(T)=A |
| T (4) | destino extraído; encerra | (0,3,1,4) | caminho: S→B→A→T |

O detalhe decisivo é a **melhora**: quando A é alcançado direto de S, seu custo é 4. Depois, o caminho S→B→A custa 1+2=3, então trocamos tanto o rótulo quanto o predecessor de A. Ao processar A, o custo até T cai de 6 para 4. Não basta registrar o primeiro caminho encontrado; Dijkstra compara custos.

## 3. Bellman–Ford

Para origem s, relaxe todas as arestas repetidamente V−1 vezes. Um caminho simples usa no máximo V−1 arestas; cada passagem propaga caminhos com mais uma aresta. Uma passagem adicional que ainda reduz distância revela ciclo de peso negativo alcançável a partir de s. Ciclos negativos tornam indefinido o custo mínimo para vértices alcançáveis a partir deles.

Tempo $O(VE)$, espaço $O(V)$ além das arestas. Pare antes se uma passagem não alterar nenhuma distância.

**Por que V−1 passagens?** Um caminho mínimo quando não há ciclo negativo pode ser escolhido simples: se repetisse um vértice, conteria ciclo de peso não negativo que poderia ser removido sem aumentar o custo. Caminho simples tem no máximo V−1 arestas. Cada rodada permite que a melhor informação avance ao menos mais uma aresta; por isso V−1 rodadas bastam. Para que a detecção funcione, ignore relaxamentos partindo de distância infinita.

### Exemplo do peso negativo

Arcos S→A(4), S→B(5), B→A(−3), A→T(2). Um caminho melhor até A é S→B→A de custo 2, que Dijkstra não pode tratar com garantia; Bellman–Ford encontra T com custo 4.

**Bellman–Ford nesta rede.** A ordem de relaxamento abaixo é S→A, S→B, B→A, A→T. O resultado ao final de cada passagem é:

| Estado | d(S) | d(A) | d(B) | d(T) | O que aconteceu |
|---|---:|---:|---:|---:|---|
| Inicial | 0 | ∞ | ∞ | ∞ | Só a origem é conhecida |
| Passagem 1 | 0 | 2 | 5 | 4 | S→A primeiro sugere 4; B→A melhora para 5−3=2; depois A→T dá 4 |
| Passagem 2 | 0 | 2 | 5 | 4 | Nenhum relaxamento melhora os valores; pode encerrar |

O resultado de A é 2, com predecessor B; o de T é 4, com predecessor A. A passagem extra de detecção também não encontra melhoria, então não há ciclo negativo alcançável nesta rede. A ordem das arestas pode alterar em qual passagem os valores aparecem, mas não o resultado final.

## 4. Floyd–Warshall

Calcula distâncias mínimas entre todos os pares por programação dinâmica. Inicialize $D[i][j]$ com peso direto (ou ∞), diagonal zero. Para cada vértice intermediário k, permita k nos caminhos:

$$
D[i][j]\leftarrow\min(D[i][j],D[i][k]+D[k][j]).
$$

```text
para k = 1..V:
  para i = 1..V:
    para j = 1..V:
      D[i][j] = min(D[i][j], D[i][k] + D[k][j])
```

Tempo $O(V^3)$, espaço $O(V^2)$. Aceita pesos negativos, mas não ciclos negativos: ao fim, $D[v][v]<0$ indica que existe ciclo negativo envolvendo v. Use infinito com cuidado para não somar valores que causem overflow; pule a atualização quando um trecho for inalcançável.

**Interpretação da programação dinâmica:** após a iteração k, $D[i][j]$ representa o menor custo entre i e j usando apenas vértices intermediários dentre os já processados. Um caminho ótimo ou não usa k, mantendo o valor anterior, ou usa k e pode ser dividido em i→k e k→j; a recorrência compara essas duas possibilidades. Para reconstruir caminhos, guarde também um próximo vértice ou predecessor sempre que a distância melhorar.

### Matriz pequena, passo a passo

Considere os arcos A→B com custo 3, B→C com custo 2 e A→C com custo 10. Inicialmente, caminhos diretos são conhecidos; ausência de caminho é ∞ e a diagonal é zero:

| Inicial | A | B | C |
|---|---:|---:|---:|
| **A** | 0 | 3 | 10 |
| **B** | ∞ | 0 | 2 |
| **C** | ∞ | ∞ | 0 |

Quando B passa a ser permitido como intermediário, compare o custo atual A→C (10) com A→B→C ($3+2=5$). O segundo é menor, então atualize $D[A][C]$ para 5. As outras distâncias não melhoram.

| Depois de permitir B | A | B | C |
|---|---:|---:|---:|
| **A** | 0 | 3 | 5 |
| **B** | ∞ | 0 | 2 |
| **C** | ∞ | ∞ | 0 |

Essa matriz final informa distâncias de todos os pares, não apenas de uma origem. A melhora também registra o intermediário B, permitindo recuperar A→B→C.


## 5. Árvore Geradora Mínima (AGM)

![Grafo ponderado e uma árvore geradora mínima destacada em verde.](imagens/ag-mst.svg)

**Figura 2.** A árvore destacada em verde conecta todos os cinco vértices sem formar ciclos. A soma dos pesos de suas arestas é 1 + 2 + 3 + 2 = 8. As arestas cinzas pertencem ao grafo original, mas não foram selecionadas para a árvore geradora mínima.

### O que é uma Árvore Geradora Mínima?

Uma **Árvore Geradora Mínima (AGM)** é uma estrutura que conecta todos os vértices de um grafo com o menor custo total possível, sem formar ciclos.

Para existir uma AGM, o grafo deve ser:
- **Não direcionado:** as arestas não possuem sentido definido.
- **Conexo:** existe um caminho entre quaisquer dois vértices.
- **Ponderado:** as arestas possuem pesos ou custos.

Em outras palavras, queremos conectar todos os vértices gastando o mínimo possível, sem adicionar conexões desnecessárias que formem ciclos.

### AGM não é caminho mínimo!

É importante não confundir esses dois conceitos:

- **Árvore Geradora Mínima:** minimiza a soma dos pesos de todas as arestas selecionadas para conectar o grafo inteiro.
- **Caminho Mínimo:** encontra o caminho de menor custo **entre dois vértices específicos**.

Portanto, uma AGM não garante que a rota entre dois vértices seja a mais curta possível. Ela busca minimizar o custo total da rede de conexões.

### Propriedades importantes

1. **Quantidade de arestas:** uma AGM com `n` vértices possui exatamente `n - 1` arestas.

2. **Ausência de ciclos:** uma AGM nunca possui ciclos, pois é uma árvore.

3. **Conexidade:** todos os vértices precisam estar conectados.

4. **Unicidade:** se todos os pesos das arestas forem distintos, a AGM será única. Se houver pesos repetidos, pode existir mais de uma AGM com o mesmo custo mínimo.

5. **Grafo desconexo:** se o grafo original não for conexo, não existe uma única árvore que conecte todos os vértices. Nesse caso, obtemos uma **floresta geradora mínima**, formada por uma AGM para cada componente conexa.

### Atenção para as provas!

Se temos um grafo com `n` vértices e selecionamos exatamente `n - 1` arestas, isso não garante, por si só, que encontramos uma AGM.

As arestas também precisam:
- Conectar todos os vértices.
- Não formar nenhum ciclo.
- Produzir o menor custo total possível.

Uma seleção com `n - 1` arestas que contém um ciclo não consegue conectar todos os vértices, portanto não forma uma árvore geradora.


### Kruskal

Kruskal começa com cada vértice sozinho e considera as arestas da mais barata para a mais cara. Aceite uma aresta se ela juntar duas partes que ainda não estavam conectadas; rejeite-a se já houver um caminho entre seus extremos, pois ela fecharia um ciclo. Continue até todas as partes se unirem. Em termos de implementação, **Find(u)** informa a qual parte u pertence; se Find(u)=Find(v), a aresta seria rejeitada. Caso contrário, aceite-a e use **Union(u,v)** para juntar as partes. Com ordenação, o custo é $O(E\log E)$ (a ordenação domina); a memória auxiliar é $O(V)$. Empates podem resultar em árvores diferentes com o mesmo custo mínimo.

![Um quadro intermediário da execução de Kruskal reproduzido dos slides, com arestas selecionadas destacadas.](imagens/kruskal-exemplo-slide-50.png)

**Figura 2. Fonte: slide 50 do PDF [“12-AGM - Prim - Kruskal”](<Slides/12-AGM - Prim - Kruskal.pdf>).** A árvore à direita é o conjunto de arestas aceitas até aquele quadro; no grafo à esquerda, as arestas já consideradas aparecem riscadas na lista ordenada. A regra para cada item é simples: se seus extremos ainda estão em componentes diferentes, aceite; se já existe um caminho entre eles na floresta construída, rejeite porque fecharia ciclo.

### Prim

Prim começa por um vértice e mantém uma única árvore em crescimento. A cada passo, escolha a aresta mais barata que liga um vértice já incluído a um vértice que ainda está fora; assim, a árvore aumenta sem se partir em componentes separadas. Uma aresta mais barata entre dois vértices de fora espera, porque ainda não ajuda a conectar a árvore atual ao restante. Com heap e lista de adjacência, $O(E\log V)$. Para grafos desconexos, reinicie por componente se quiser uma floresta.

![Quadro da execução de Prim nos slides: vértices já inseridos na árvore e arestas candidatas à fronteira.](imagens/prim-exemplo-slide-30.png)

**Figura 3. Fonte: slide 30 do PDF [“12-AGM - Prim - Kruskal”](<Slides/12-AGM - Prim - Kruskal.pdf>).** A região escura indica vértices já inseridos na AGM parcial; a aresta pontilhada está em análise. Prim não escolhe simplesmente “a menor aresta do grafo”: a escolha precisa cruzar a fronteira entre o que já está conectado e o que ainda falta. Uma aresta mais barata inteiramente fora da árvore espera até que um de seus extremos entre.

**Justificativa comum (propriedade do corte):** para qualquer corte que separa vértices já conectados dos ainda não conectados, uma aresta de menor peso que cruza esse corte é segura: existe uma AGM contendo-a. Se uma AGM ótima não a contiver, adicionar a aresta cria um ciclo; nesse ciclo há outra aresta atravessando o mesmo corte, de peso igual ou maior. Trocá-la pela aresta escolhida mantém conectividade e não aumenta custo. Kruskal aplica essa ideia aos componentes atuais; Prim, ao corte entre a árvore em crescimento e o restante.

### Exemplo comum

Use o mesmo grafo nos dois métodos: $V=\{A,B,C,D\}$ e pesos AB=1, BC=2, AC=3, CD=4, BD=5. O objetivo é conectar os quatro vértices com custo mínimo sem criar ciclo.

**Kruskal, passo a passo.** Ordene as arestas: AB(1), BC(2), AC(3), CD(4), BD(5). Comece com quatro componentes isoladas.

| Aresta examinada | Componentes antes | Decisão | Motivo |
|---|---|---|---|
| AB(1) | {A}, {B}, {C}, {D} | aceita | conecta A e B, sem ciclo |
| BC(2) | {A,B}, {C}, {D} | aceita | conecta C à componente de A,B |
| AC(3) | {A,B,C}, {D} | rejeitada | A e C já têm caminho A–B–C; aceitá-la fecharia ciclo |
| CD(4) | {A,B,C}, {D} | aceita | incorpora D; já há n−1=3 arestas, pode parar |

AGM: {AB,BC,CD}, custo $1+2+4=7$.

**Prim, passo a passo começando em A.** A cada linha, compare apenas arestas com uma ponta dentro da árvore parcial e outra fora.

| Árvore parcial | Arestas que cruzam a fronteira | Menor escolhida | Nova árvore |
|---|---|---|---|
| {A} | AB(1), AC(3) | AB(1) | {A,B} |
| {A,B} | AC(3), BC(2), BD(5) | BC(2) | {A,B,C} |
| {A,B,C} | CD(4), BD(5) | CD(4) | {A,B,C,D} |

Prim chega à mesma AGM de custo 7. A diferença está na estratégia: Kruskal mantém uma floresta de várias partes e une componentes; Prim mantém uma única árvore crescendo de uma raiz. Com pesos distintos, a AGM é única; com empates, podem sair árvores diferentes de mesmo custo.

## 6. Exercícios

1. Qual algoritmo escolher para pesos não negativos de uma origem? **Resposta:** Dijkstra.
2. Qual detecta ciclo negativo alcançável? **Resposta:** Bellman–Ford (relaxamento extra).
3. Quer todas as distâncias entre pares em grafo pequeno e denso. **Resposta:** Floyd–Warshall é opção direta.
4. Pesos iguais em Kruskal podem mudar o custo final? **Resposta:** podem mudar a árvore escolhida, não o peso ótimo.

## Referências

- Cormen et al., *Introduction to Algorithms*, capítulos sobre caminhos mínimos e árvores geradoras mínimas.
- Sedgewick e Wayne, [Minimum spanning trees](https://algs4.cs.princeton.edu/43mst/) e [Shortest paths](https://algs4.cs.princeton.edu/44sp/).
- [Slides 12–15](README.md#materiais-de-aula-encontrados).
