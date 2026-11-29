# Fundamentos e representação de grafos

> **Escopo da aula identificado nos materiais:** introdução, conceitos fundamentais, representação, isomorfismo e subgrafo (slides 01–04). As explicações, provas breves e exemplos abaixo são complementação didática; consulte os PDFs para a notação e exemplos específicos usados em aula.

## 1. Por que estudar grafos?

Um grafo modela entidades e relações. Em uma rede social, pessoas são vértices e relações são arestas; em dependências de compilação, tarefas são vértices e uma aresta indica precedência. A abstração separa a estrutura das entidades concretas: o mesmo algoritmo pode operar sobre cidades, serviços ou módulos de software.

Historicamente, a disciplina costuma ser introduzida pelo problema das pontes de Königsberg, estudado por Leonhard Euler em 1736. A observação decisiva foi representar regiões por pontos e pontes por linhas, perguntando se cada ponte poderia ser atravessada uma vez. O problema motivou o estudo de percursos e graus. **Complementação histórica** baseada em [Biggs, Lloyd e Wilson, *Graph Theory 1736–1936*](#referências).

## 2. Definição e vocabulário

![Grafo simples não direcionado usado nos exemplos: cada linha é uma aresta entre dois vértices nomeados.](imagens/grafo-exemplo.svg)

**Figura 1.** Grafo de cinco vértices e cinco arestas. A imagem mostra a estrutura abstrata: comprimentos e posição não carregam significado. Por exemplo, A e D não são adjacentes embora estejam visualmente perto; a adjacência é determinada pelo conjunto E.

Um **grafo não direcionado** é um par \(G=(V,E)\), onde \(V\) é um conjunto finito de vértices e \(E\) é um conjunto de pares não ordenados de vértices. Um **grafo direcionado** usa pares ordenados, chamados arcos. A ordem dos elementos de um par não direcionado não importa; no arco \((u,v)\), importa.

- **Ordem:** \(|V|=n\), quantidade de vértices.
- **Tamanho:** \(|E|=m\), quantidade de arestas/arcos.
- **Adjacência:** dois vértices são adjacentes quando uma aresta os liga.
- **Incidência:** uma aresta incide em cada extremidade.
- **Laço:** aresta que liga um vértice a ele mesmo.
- **Arestas paralelas:** arestas distintas entre o mesmo par de vértices.
- **Simples:** sem laços nem arestas paralelas.
- **Multigrafo:** permite arestas paralelas; convenções sobre laços variam por texto.
- **Ponderado:** arestas/arcos carregam valores, por exemplo custo, distância ou latência.

Em um grafo simples não direcionado, \(E\subseteq\{\{u,v\}:u,v\in V,u\ne v\}\). Portanto, há no máximo \(n(n-1)/2\) arestas. O termo “grafo” sem qualificador pode ter convenções diferentes; declare o modelo usado.

### Exemplo 1 — modelo de entregas

Considere centros \(V=\{A,B,C,D\}\) e estradas bidirecionais \(E=\{\{A,B\},\{A,C\},\{B,C\},\{C,D\}\}\). Então \(n=4\), \(m=4\). Se o tempo de viagem entre A e B for 12 minutos, associe peso 12 àquela aresta. Se a rua só permitir tráfego A→B, modele um arco direcionado, não uma aresta bidirecional.

## 3. Grau

Em grafo não direcionado, o grau \(d(v)\) é o número de extremidades de aresta incidentes em \(v\); portanto, um laço conta duas vezes. Em dígrafo, \(d^-(v)\) é o grau de entrada e \(d^+(v)\), o de saída.

**Lema do aperto de mãos:**
\[
\sum_{v\in V} d(v)=2m.
\]
Cada aresta não direcionada contribui uma unidade em cada extremidade. Um laço contribui duas unidades no mesmo vértice. Consequência: a quantidade de vértices de grau ímpar é par.

Para dígrafos, cada arco sai de um vértice e entra em outro, então \(\sum_v d^+(v)=\sum_v d^-(v)=m\).

No exemplo anterior, os graus são \(d(A)=2,d(B)=2,d(C)=3,d(D)=1\). A soma é 8, que coincide com \(2m=8\). Há dois graus ímpares.

## 4. Representações computacionais

Usaremos a ordem de vértices \((A,B,C,D)\) no exemplo.

### Lista de arestas

\[(A,B),(A,C),(B,C),(C,D).\]

É compacta para percorrer ou armazenar cada aresta uma vez: espaço \(O(n+m)\) incluindo vértices isolados. Para perguntar se uma aresta específica existe, uma busca simples pode custar \(O(m)\).

### Lista de adjacência

```text
A: B, C
B: A, C
C: A, B, D
D: C
```

Cada vértice aponta para seus vizinhos. Espaço \(O(n+m)\) em grafo não direcionado (cada aresta aparece nas duas listas); adequada para grafos esparsos e buscas. Teste de adjacência é proporcional ao grau do vértice, salvo estruturas auxiliares.

### Matriz de adjacência

\[
\begin{array}{c|rrrr}
 &A&B&C&D\\\hline
A&0&1&1&0\\
B&1&0&1&0\\
C&1&1&0&1\\
D&0&0&1&0
\end{array}
\]

Linha \(i\), coluna \(j\) contém 1 quando existe aresta entre os vértices correspondentes, e 0 caso contrário. Por exemplo, a célula (C,D) vale 1 e (A,D) vale 0. Para grafo não direcionado simples a matriz é simétrica e diagonal zero. Espaço \(O(n^2)\), consulta de adjacência \(O(1)\); pode desperdiçar espaço em redes esparsas. Em grafo ponderado, a célula pode guardar peso e um valor sentinela representar ausência.

### Matriz de incidência

Linhas são vértices, colunas são arestas. Com colunas \(e_1=AB,e_2=AC,e_3=BC,e_4=CD\):

\[
\begin{array}{c|rrrr}
 &e_1&e_2&e_3&e_4\\\hline
A&1&1&0&0\\ B&1&0&1&0\\ C&0&1&1&1\\ D&0&0&0&1
\end{array}
\]

Cada coluna tem dois 1s para uma aresta simples não direcionada. Uma convenção para dígrafos usa −1 na origem e +1 no destino; declare qual convenção adota. A representação enfatiza quais vértices participam de cada aresta.

### Conferência cruzada das representações

Para o grafo desenhado acima, a lista de adjacência de A é B,C; a linha A da matriz de adjacência tem 1 apenas nas colunas B,C; na matriz de incidência, as linhas A têm 1 nas colunas das arestas AB e AC. Cada formato codifica as mesmas cinco arestas, apenas organiza a informação de maneira diferente. O vértice E tem grau 1, logo aparece uma única vez na lista de vizinhos de D e a linha/coluna correspondente da matriz de adjacência contém só um 1.

| Operação | Lista de adjacência | Matriz de adjacência |
|---|---|---|
| Percorrer vizinhos de v | \(O(d(v))\) | \(O(V)\) para varrer linha |
| Consultar se u–v existe | até \(O(d(u))\) | \(O(1)\) |
| Inserir aresta não direcionada | amortizado \(O(1)\) por extremo | \(O(1)\) em duas células |
| Memória em rede esparsa | proporcional a V+E | proporcional a V² |

Em um dígrafo, a linha u da matriz registra arcos que **saem** de u e a coluna v registra arcos que **entram** em v. A matriz deixa de ser necessariamente simétrica. Em grafo com arestas paralelas, armazenar apenas 0/1 perde a multiplicidade; use contagem ou estrutura de multigrafo.

| Representação | Espaço | Consulta de adjacência | Uso típico |
|---|---:|---:|---|
| Lista de arestas | \(O(n+m)\) | até \(O(m)\) | leitura e varredura das arestas |
| Lista de adjacência | \(O(n+m)\) | até \(O(d(v))\) | grafos esparsos e buscas |
| Matriz de adjacência | \(O(n^2)\) | \(O(1)\) | grafos densos e consulta frequente |
| Matriz de incidência | \(O(nm)\) | não é sua operação mais direta | análise algébrica de arestas |

## 5. Subgrafos e isomorfismo

\(H=(V_H,E_H)\) é subgrafo de \(G=(V,E)\) se \(V_H\subseteq V\) e \(E_H\subseteq E\), com as extremidades de cada aresta em \(V_H\). **Subgrafo induzido** por \(S\subseteq V\) inclui todas as arestas de G cujas duas extremidades pertencem a S. Remover apenas vértices e suas arestas incidentes produz esse subgrafo induzido.

Do exemplo, S={A,B,C} induz o triângulo ABC. Se retirarmos também a aresta BC, obtemos um subgrafo não induzido em S.

Grafos \(G\) e \(H\) são **isomorfos** se existe bijeção \(\varphi:V(G)\to V(H)\) que preserva adjacência: \(\{u,v\}\in E(G)\iff\{\varphi(u),\varphi(v)\}\in E(H)\). Os nomes e o desenho podem mudar; a estrutura permanece. Em dígrafos, a direção também deve ser preservada; em grafos ponderados, os pesos conforme a definição de isomorfismo usada também.

Grau, número de vértices/arestas, quantidade de componentes e multiconjunto de graus são invariantes úteis para **descartar** isomorfismo. Coincidirem não prova isomorfismo; é necessário exibir um mapeamento que preserve todas as arestas e não arestas.

## 6. Exercícios

1. Um grafo simples não direcionado tem 7 vértices. Qual é o máximo de arestas? **Resposta:** \(7\cdot6/2=21\).
2. Os graus são 1, 2, 2, 3, 4. Quantas arestas existem? **Resposta:** soma 12, então \(m=6\).
3. Para uma rede com 1000 vértices e 1200 arestas, escolha matriz ou lista de adjacência para BFS. **Resposta:** lista, usualmente mais econômica: \(O(n+m)\) contra \(O(n^2)\).

## Referências

- Diestel, Reinhard. *Graph Theory*. 5th ed. Springer, 2017. [Página do autor e versão eletrônica](https://diestel-graph-theory.com/).
- Sedgewick, Robert; Wayne, Kevin. *Algorithms*, 4th ed., seção Graphs. [Princeton Algorithms](https://algs4.cs.princeton.edu/40graphs/).
- Materiais primários da disciplina: [slides 01–04](README.md#materiais-de-aula-encontrados).
