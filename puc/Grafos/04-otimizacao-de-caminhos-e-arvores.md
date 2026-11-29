# Caminhos mínimos e árvores geradoras mínimas

> **Aulas identificadas no acervo:** AGM/Prim/Kruskal (12); Dijkstra (13); Bellman–Ford (14); Floyd–Warshall (15). Os exemplos numéricos e explicações aqui são complementações reproduzíveis, não transcrições dos slides.

## 1. Caminho mínimo

![Rede ponderada usada para ilustrar uma rota de menor custo.](imagens/rede-ponderada.svg)

**Figura 1.** Na rede não direcionada mostrada, o caminho S–A–C–T custa 4+2+1=7; S–B–S não é um caminho simples até T, e S–B–C–T custa 1+5+1=7. Pesos indicam custo e não distância visual. O exemplo serve para acompanhar relaxamentos de Dijkstra.

Em grafo ponderado, o custo de um caminho é a soma dos pesos das arestas. Caminho mínimo entre s e t tem menor custo entre os caminhos válidos. A escolha do algoritmo depende de direção, sinal dos pesos e se queremos uma origem ou todos os pares.

Formalmente, para caminho \(P=(v_0=s,v_1,\ldots,v_k=t)\), seu custo é \(w(P)=\sum_{i=0}^{k-1}w(v_i,v_{i+1})\). Distância \(\delta(s,t)\) é o mínimo desses custos; se não existe caminho, vale \(+\infty\). Com ciclos negativos alcançáveis que também levam ao destino, não há mínimo finito: é possível reduzir o custo repetindo o ciclo.

| Algoritmo | Cenário | Tempo típico com representação indicada | Peso negativo? |
|---|---|---:|---|
| Dijkstra | uma origem, pesos não negativos | \(O((V+E)\log V)\), heap e listas | não |
| Bellman–Ford | uma origem | \(O(VE)\) | sim; detecta ciclo negativo alcançável |
| Floyd–Warshall | todos os pares | \(O(V^3)\), espaço \(O(V^2)\) | sim, se não houver ciclo negativo relevante |

## 2. Dijkstra

Mantém estimativa de distância; repetidamente fixa o vértice ainda não fixado com menor estimativa e relaxa suas arestas. **Relaxar** u→v significa testar se \(d[u]+w(u,v)<d[v]\); se sim, atualizar d[v] e pai[v]. Pesos não negativos são essenciais para que uma distância fixada não melhore depois.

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

Com heap binário e lista de adjacência: \(O((V+E)\log V)\); memória \(O(V+E)\). Não use em presença de aresta negativa: pode finalizar uma distância cedo demais.

**Invariante de correção:** quando o algoritmo extrai u com menor rótulo provisório, esse rótulo é a distância verdadeira. Suponha que exista caminho mais barato até u. Considere nesse caminho o primeiro vértice x ainda não fixado e seu predecessor y, que já foi fixado. Ao processar y, o algoritmo relaxou y–x; como todos os pesos são não negativos, o prefixo até x não custa mais que o caminho completo até u. Isso contradiz u ser o rótulo mínimo extraído. A hipótese de pesos não negativos entra exatamente nesse argumento.

### Exemplo passo a passo

Arestas não direcionadas: S–A(4), S–B(1), B–A(2), A–T(1), B–T(5). Inicialize S=0; os demais ∞.

1. Fixe S: A=4, B=1.
2. Fixe B (1): A melhora para 3; T=6.
3. Fixe A (3): T melhora para 4.
4. Fixe T (4). O caminho pai é S–B–A–T, custo \(1+2+1=4\).

## 3. Bellman–Ford

Para origem s, relaxe todas as arestas repetidamente V−1 vezes. Um caminho simples usa no máximo V−1 arestas; cada passagem propaga caminhos com mais uma aresta. Uma passagem adicional que ainda reduz distância revela ciclo de peso negativo alcançável a partir de s. Ciclos negativos tornam indefinido o custo mínimo para vértices alcançáveis a partir deles.

Tempo \(O(VE)\), espaço \(O(V)\) além das arestas. Pare antes se uma passagem não alterar nenhuma distância.

**Por que V−1 passagens?** Um caminho mínimo quando não há ciclo negativo pode ser escolhido simples: se repetisse um vértice, conteria ciclo de peso não negativo que poderia ser removido sem aumentar o custo. Caminho simples tem no máximo V−1 arestas. Cada rodada permite que a melhor informação avance ao menos mais uma aresta; por isso V−1 rodadas bastam. Para que a detecção funcione, ignore relaxamentos partindo de distância infinita.

### Exemplo do peso negativo

Arcos S→A(4), S→B(5), B→A(−3), A→T(2). Um caminho melhor até A é S→B→A de custo 2, que Dijkstra não pode tratar com garantia; Bellman–Ford encontra T com custo 4.

## 4. Floyd–Warshall

Calcula distâncias mínimas entre todos os pares por programação dinâmica. Inicialize \(D[i][j]\) com peso direto (ou ∞), diagonal zero. Para cada vértice intermediário k, permita k nos caminhos:

\[
D[i][j]\leftarrow\min(D[i][j],D[i][k]+D[k][j]).
\]

```text
para k = 1..V:
  para i = 1..V:
    para j = 1..V:
      D[i][j] = min(D[i][j], D[i][k] + D[k][j])
```

Tempo \(O(V^3)\), espaço \(O(V^2)\). Aceita pesos negativos, mas não ciclos negativos: ao fim, \(D[v][v]<0\) indica que existe ciclo negativo envolvendo v. Use infinito com cuidado para não somar valores que causem overflow; pule a atualização quando um trecho for inalcançável.

**Interpretação da programação dinâmica:** após a iteração k, \(D[i][j]\) representa o menor custo entre i e j usando apenas vértices intermediários dentre os já processados. Um caminho ótimo ou não usa k, mantendo o valor anterior, ou usa k e pode ser dividido em i→k e k→j; a recorrência compara essas duas possibilidades. Para reconstruir caminhos, guarde também um próximo vértice ou predecessor sempre que a distância melhorar.

## 5. Árvore geradora mínima (AGM)

![Grafo ponderado e uma árvore geradora mínima destacada em verde.](imagens/ag-mst.svg)

**Figura 2.** A árvore verde conecta todos os cinco vértices sem ciclo. Seu custo é 1+2+3+2=8. As conexões cinzas continuam disponíveis no grafo original, mas não fazem parte da árvore selecionada. Uma AGM minimiza a soma global, não necessariamente cada rota individual.

Em grafo não direcionado, conexo e ponderado, uma AGM é árvore que cobre todos os vértices e minimiza a soma dos pesos. Não é caminho mínimo entre todos os pares: otimiza o custo total da rede de conexão. Se o grafo for desconexo, obtém-se floresta geradora mínima.

Se todos os pesos forem distintos, a AGM é única. Com pesos repetidos, pode haver várias árvores ótimas. Uma AGM em n vértices tem exatamente n−1 arestas; se a seleção de n−1 arestas formar ciclo, então alguma componente ficará desconectada, portanto não é árvore geradora.

### Kruskal

Ordene arestas por peso; percorra nessa ordem, adicionando uma aresta se unir componentes diferentes. Union-Find (conjuntos disjuntos) verifica componentes. Com ordenação, \(O(E\log E)\), memória \(O(V)\). Empates podem resultar em AGM diferente com mesmo custo.

### Prim

Cresce uma árvore a partir de um vértice: a cada passo escolhe aresta de menor peso que sai da árvore para um vértice fora dela. Com heap e lista de adjacência, \(O(E\log V)\). Para grafos desconexos, reinicie por componente se quiser floresta.

**Justificativa comum (propriedade do corte):** para qualquer corte que separa vértices já conectados dos ainda não conectados, uma aresta de menor peso que cruza esse corte é segura: existe uma AGM contendo-a. Se uma AGM ótima não a contiver, adicionar a aresta cria um ciclo; nesse ciclo há outra aresta atravessando o mesmo corte, de peso igual ou maior. Trocá-la pela aresta escolhida mantém conectividade e não aumenta custo. Kruskal aplica essa ideia aos componentes atuais; Prim, ao corte entre a árvore em crescimento e o restante.

### Exemplo comum

Arestas AB=1, AC=4, BC=2, BD=5, CD=3. Kruskal escolhe AB(1), BC(2), pula AC(4) porque fecharia ciclo ABC, escolhe CD(3). AGM tem custo 6 e conecta A,B,C,D.

## 6. Exercícios

1. Qual algoritmo escolher para pesos não negativos de uma origem? **Resposta:** Dijkstra.
2. Qual detecta ciclo negativo alcançável? **Resposta:** Bellman–Ford (relaxamento extra).
3. Quer todas as distâncias entre pares em grafo pequeno e denso. **Resposta:** Floyd–Warshall é opção direta.
4. Pesos iguais em Kruskal podem mudar o custo final? **Resposta:** podem mudar a árvore escolhida, não o peso ótimo.

## Referências

- Cormen et al., *Introduction to Algorithms*, capítulos sobre caminhos mínimos e árvores geradoras mínimas.
- Sedgewick e Wayne, [Minimum spanning trees](https://algs4.cs.princeton.edu/43mst/) e [Shortest paths](https://algs4.cs.princeton.edu/44sp/).
- [Slides 12–15](README.md#materiais-de-aula-encontrados).
