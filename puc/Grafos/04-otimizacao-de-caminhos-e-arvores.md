# Caminhos mínimos e árvores geradoras mínimas

> **Aulas identificadas no acervo:** AGM/Prim/Kruskal (12); Dijkstra (13); Bellman–Ford (14); Floyd–Warshall (15). Os exemplos numéricos e explicações aqui são complementações reproduzíveis, não transcrições dos slides.

## 1. Caminho mínimo

Em grafo ponderado, o custo de um caminho é a soma dos pesos das arestas. Caminho mínimo entre s e t tem menor custo entre os caminhos válidos. A escolha do algoritmo depende de direção, sinal dos pesos e se queremos uma origem ou todos os pares.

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

### Exemplo passo a passo

Arestas não direcionadas: S–A(4), S–B(1), B–A(2), A–T(1), B–T(5). Inicialize S=0; os demais ∞.

1. Fixe S: A=4, B=1.
2. Fixe B (1): A melhora para 3; T=6.
3. Fixe A (3): T melhora para 4.
4. Fixe T (4). O caminho pai é S–B–A–T, custo \(1+2+1=4\).

## 3. Bellman–Ford

Para origem s, relaxe todas as arestas repetidamente V−1 vezes. Um caminho simples usa no máximo V−1 arestas; cada passagem propaga caminhos com mais uma aresta. Uma passagem adicional que ainda reduz distância revela ciclo de peso negativo alcançável a partir de s. Ciclos negativos tornam indefinido o custo mínimo para vértices alcançáveis a partir deles.

Tempo \(O(VE)\), espaço \(O(V)\) além das arestas. Pare antes se uma passagem não alterar nenhuma distância.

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

## 5. Árvore geradora mínima (AGM)

Em grafo não direcionado, conexo e ponderado, uma AGM é árvore que cobre todos os vértices e minimiza a soma dos pesos. Não é caminho mínimo entre todos os pares: otimiza o custo total da rede de conexão. Se o grafo for desconexo, obtém-se floresta geradora mínima.

### Kruskal

Ordene arestas por peso; percorra nessa ordem, adicionando uma aresta se unir componentes diferentes. Union-Find (conjuntos disjuntos) verifica componentes. Com ordenação, \(O(E\log E)\), memória \(O(V)\). Empates podem resultar em AGM diferente com mesmo custo.

### Prim

Cresce uma árvore a partir de um vértice: a cada passo escolhe aresta de menor peso que sai da árvore para um vértice fora dela. Com heap e lista de adjacência, \(O(E\log V)\). Para grafos desconexos, reinicie por componente se quiser floresta.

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
