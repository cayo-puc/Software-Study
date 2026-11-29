# Caminhos, buscas e conectividade

> **Aulas indicadas pelo acervo:** caminhos (05), busca geral (06), DFS (07), BFS (08), conectividade/separabilidade e Kosaraju (09). O pseudocódigo e os exemplos trabalhados são complementação didática; use os PDFs para conferir convenções e instâncias de aula.
>
> **Notas pessoais integradas:** organizei a distinção entre passeio, trilha, caminho e ciclo; busca em grafo; componentes conexas; e os conceitos de separador e ponte que aparecem nas fotos do caderno.

## 1. Passeios, trilhas e caminhos

![Grafo pequeno para acompanhar a definição de passeio, trilha e caminho.](imagens/grafo-exemplo.svg)

Comece pela pergunta mais simples: **o que significa percorrer um grafo?** Escrevemos a sequência de vértices visitados. Cada par consecutivo precisa estar ligado por uma aresta; em um dígrafo, a seta também precisa apontar no sentido do movimento.

| Nome | O que pode se repetir? | Exemplo no desenho (arestas AB, AC, BC, CD) |
|---|---|---|
| Passeio (walk) | vértices e arestas | A–B–C–A–B |
| Trilha (trail) | vértices podem repetir; arestas não | A–B–C–A |
| Caminho simples (path) | nem vértices nem arestas | A–B–C–D |
| Passeio fechado | termina onde começou | A–B–C–A |
| Ciclo simples | fechado, sem repetir vértices internos | A–B–C–A |

O **comprimento** é a quantidade de arestas usadas. Por isso A–B–C–D tem comprimento 3, embora liste quatro vértices. Um caminho trivial com um único vértice tem comprimento 0.

Exemplo com arestas AB, BC, CA, CD: A–B–C–A é ciclo de comprimento 3; A–B–C–D é caminho simples de comprimento 3; A–B–C–A–B é passeio, mas não trilha, porque AB se repete.

As inclusões são: todo caminho simples é uma trilha, e toda trilha é um passeio; as recíprocas não valem. Um passeio fechado pode repetir vértices e arestas. Um ciclo simples fecha no ponto inicial e não repete outros vértices. Essa distinção é útil porque algumas propriedades são sobre repetir arestas (Euler) e outras sobre visitar vértices uma única vez (Hamilton).

## 2. Busca em largura (BFS)

![Camadas de distância produzidas por uma BFS iniciada em s.](imagens/bfs-camadas.svg)

**Figura 1.** A camada k contém os vértices cuja menor distância a s é k arestas. Arestas entre vértices já descobertos não criam novo nível. Essa propriedade explica por que a fila FIFO é adequada: ela retira primeiro os vértices descobertos em níveis menores.

BFS (busca em largura) explora primeiro todos os vértices a uma aresta da origem, depois os a duas arestas e assim por diante. Resolve alcance e caminho com menor número de arestas em grafo não ponderado. Usa uma **fila FIFO**: o primeiro vértice que entra é o primeiro que sai, como uma fila de atendimento. É isso que mantém a exploração em camadas.

```text
BFS(G, s):
    para cada v: visitado[v] = falso; dist[v] = infinito
    visitado[s] = verdadeiro; dist[s] = 0
    fila = [s]
    enquanto fila não vazia:
        u = remover_frente(fila)
        para cada v em adj[u]:
            se não visitado[v]:
                visitado[v] = verdadeiro
                dist[v] = dist[u] + 1
                pai[v] = u
                inserir_fim(fila, v)
```

Com listas de adjacência, tempo $O(V+E)$ e memória $O(V)$, além da representação. Marcar como visitado ao inserir evita duplicatas na fila. Reconstrua o caminho voltando por `pai` do destino até s.

### Execução ilustrativa

Use arestas A–B, A–C, B–D, C–D, C–E, D–F e ordem alfabética de vizinhos. Origem A:

| Passo | Retira | Novos na fila | Distância atribuída |
|---|---|---|---|
| inicial | — | A | d(A)=0 |
| 1 | A | B,C | d(B)=d(C)=1 |
| 2 | B | D | d(D)=2 |
| 3 | C | E (D já descoberto) | d(E)=2 |
| 4 | D | F | d(F)=3 |

O caminho encontrado até F é A–B–D–F. Há outro caminho de mesmo comprimento A–C–D–F; o pai escolhido depende da ordem dos vizinhos.

**O que cada coluna da tabela está contando?** Ao retirar A, descobrimos seus vizinhos B e C e os colocamos no fim da fila. B sai antes de C; ao examiná-lo, D é descoberto e recebe distância 2. Quando C sai, D já foi marcado, então não é inserido de novo; E, ainda não visto, entra depois de D. Marcar o vértice no momento da inserção — e não só quando ele sai da fila — evita duplicatas e mantém um único predecessor.

| Instante | Fila depois da operação | O que aprendemos |
|---|---|---|
| início | [A] | distância de A é 0 |
| depois de examinar A | [B,C] | B e C estão a 1 aresta |
| depois de examinar B | [C,D] | D foi descoberto a 2 arestas |
| depois de examinar C | [D,E] | D já era conhecido; E também está a 2 arestas |
| depois de examinar D | [E,F] | F está a 3 arestas |

Essa execução também mostra o efeito da ordem de vizinhos: o destino pode ter mais de um predecessor válido com a mesma distância mínima. BFS escolhe o primeiro encontrado, não necessariamente um caminho “único”.

## 3. Busca em profundidade (DFS)

![Estados dos vértices durante uma execução de DFS mostrados nos slides da disciplina.](Slides/dfs-slide-03.png)

**Figura 2. Fonte: slide 3 do PDF “07-Busca em profundidade”, Prof. Luiz Henrique.** O slide distingue vértice branco (ainda não descoberto), cinza (descoberto, mas com vizinhos por examinar) e preto (explorado por completo). A imagem foi renderizada da página 3 do PDF; a sequência de cores é útil para entender a recursão e o retorno.

DFS (busca em profundidade) segue um vizinho ainda não visitado até não poder avançar, então **retrocede** ao ponto de escolha mais recente. Pense em explorar um labirinto: continue por um corredor novo; se ele terminar, volte até uma bifurcação com saída não explorada. Pode ser recursiva (a pilha de chamadas faz os retornos) ou usar uma pilha explícita. É base para componentes, detecção de ciclos, ordenação topológica e articulações.

```text
DFS(u):
    visitado[u] = verdadeiro
    para cada v em adj[u]:
        se não visitado[v]:
            pai[v] = u
            DFS(v)
```

Para cobrir grafo possivelmente desconexo, envolva com laço por todos os vértices não visitados. Tempo $O(V+E)$ com lista de adjacência e espaço $O(V)$ entre visitados, pais e pilha de recursão. Recursão profunda pode exceder a pilha da linguagem; use pilha explícita para entradas grandes.

No grafo anterior, iniciando em A e escolhendo vizinhos alfabeticamente, uma execução recursiva visita A, B, D, C, E, F (ao voltar de C, segue F a partir de D). A árvore DFS depende da ordem; o conjunto alcançável não.

| Evento (vizinhos em ordem alfabética) | Ação | Pilha de chamadas |
|---|---|---|
| descobre A | segue para B | A → B |
| descobre B | segue para D | A → B → D |
| descobre D | C já é vizinho não visitado | A → B → D → C |
| descobre C | A e D já foram vistos; segue para E | A → B → D → C → E |
| termina E e C | não há vizinho novo; retorna a D | A → B → D |
| volta a D | segue para F | A → B → D → F |
| termina F, D, B e A | todas as listas de adjacência foram examinadas | a pilha fica vazia |

**Nota sobre a ordem:** a tabela descreve a ideia de aprofundar e voltar. Uma execução literal depende de como a lista de adjacência é percorrida e de em que momento todos os vizinhos são marcados. O conjunto de vértices alcançados é estável; a ordem e a árvore de busca podem mudar.

O estado branco/cinza/preto ajuda a raciocinar sobre uma execução: branco significa ainda não visto; cinza, chamada ativa e vizinhos em exame; preto, chamada encerrada. Em grafo direcionado, uma aresta para vértice cinza é uma aresta de retorno e revela ciclo direcionado. Uma aresta para vértice preto pode ser de avanço ou cruzamento, conforme a árvore DFS. Em grafo não direcionado, arestas que não pertencem à árvore apontam para ancestrais (desconsiderando a duplicação de cada aresta na lista de adjacência).

**Por que a DFS cobre a componente?** Quando a chamada termina, todos os vizinhos de cada vértice visitado já foram examinados. Se algum vértice da componente ainda não tivesse sido descoberto, haveria um caminho até ele saindo do conjunto visitado; a primeira aresta que sai desse conjunto teria sido examinada e descoberto o próximo vértice, contradição.

## 4. Componentes e conectividade

Um grafo não direcionado é **conexo** quando há caminho entre todo par de vértices. Uma **componente conexa** é um conjunto maximal de vértices mutuamente alcançáveis. Uma DFS/BFS iniciada em vértice ainda não visitado encontra uma componente; repetir a busca por todos custa $O(V+E)$.

![Grafo desconexo com duas componentes e um vértice isolado.](imagens/componentes-conexas.svg)

**Figura 3.** As partes em verde e azul são componentes conexas distintas; G está isolado e forma sua própria componente. Embora D e E apareçam próximos no papel, não há caminho entre eles: posição não cria aresta.

Em linguagem simples: dentro de uma componente, você consegue ir de qualquer ponto a qualquer outro seguindo arestas. Um vértice isolado forma sozinho uma componente. Para contar componentes, comece uma busca num vértice ainda não visitado e marque tudo que ela alcança; quando a busca terminar, aumente o contador e reinicie em outro vértice não visitado. Cada reinício corresponde a uma componente diferente.

| Reinício | Vértices alcançados | Componente encontrada |
|---|---|---|
| 1 | A, B, C, D | {A,B,C,D} |
| 2 | D, E | {D,E} |
| 3 | F | {F} — vértice isolado |

Este é um exemplo de procedimento, não um grafo do slide: ao terminar, há três componentes. O custo total continua $O(V+E)$ porque cada vértice e aresta é examinado um número limitado de vezes.

Em dígrafos, **fortemente conexo** significa que para todo u,v há caminho direcionado u→v e v→u. **Fracamente conexo** significa conexo ao ignorar direções. O algoritmo de Kosaraju, anunciado no material 09, encontra componentes fortemente conexas:

1. Faça DFS no grafo original e registre vértices por tempo de término.
2. Inverta todos os arcos, construindo $G^T$.
3. Processe $G^T$ na ordem decrescente de término; cada nova DFS identifica uma componente forte.

Tempo $O(V+E)$, memória $O(V+E)$. A ordem de término conduz a busca entre componentes na ordem que impede que uma DFS misture componentes distintas. Kosaraju requer grafo transposto; Tarjan é alternativa de uma passagem (complemento, não inferido como aula).

## 5. Vértices e arestas de corte

Em grafo conexo, um **vértice de articulação** (separador) é um vértice cuja remoção aumenta o número de componentes. Uma **ponte** é uma aresta cuja remoção desconecta os extremos. Em rede, indicam ponto único de falha. DFS com tempos de descoberta e valores `low` permite encontrá-los em $O(V+E)$; detalhes de raiz DFS e back edges são sutis, portanto devem ser validados junto ao tratamento da aula 09.

Exemplo simples: no caminho A–B–C, B é articulação e as duas arestas são pontes. No triângulo A–B–C–A, nenhuma aresta é ponte: removendo qualquer uma, os extremos continuam conectados pelo outro lado. A remoção de vértice sempre remove também suas arestas incidentes; não se deve confundir as duas operações.

**Separador** é outro nome para vértice de articulação neste contexto: o vértice separa partes do grafo quando retirado. A ponte é a versão para uma aresta. Verifique sempre quantos componentes havia antes e depois da remoção; uma aresta que não é ponte pode ainda ser importante para o custo ou capacidade da rede, mas não é indispensável para a conectividade.

**Ideia do teste DFS (complemento):** `disc[v]` registra o instante em que v foi descoberto e `low[v]` o menor instante alcançável pela subárvore DFS de v usando arestas da árvore mais, no máximo, uma aresta de retorno. Para filho w de v, se `low[w] >= disc[v]`, não há caminho por trás de w para um ancestral estrito de v; v separa essa subárvore. Para a raiz da DFS, a condição especial é ter ao menos dois filhos na árvore. Aresta de árvore v–w é ponte se `low[w] > disc[v]`. Essas desigualdades são diferentes: igualdade ainda dá rota de retorno até o próprio v.

## 6. Escolha do algoritmo

| Necessidade | Método | Observação |
|---|---|---|
| Alcançabilidade | BFS ou DFS | Ambos $O(V+E)$ com listas |
| Menos arestas em grafo não ponderado | BFS | Não usar DFS como garantia de menor caminho |
| Componentes conexas | BFS/DFS por componente | Grafo não direcionado |
| Componentes fortemente conexas | Kosaraju | Dígrafo; duas passagens DFS |

Busca em grafo **ponderado** não minimiza soma dos pesos por usar BFS. Para isso, escolha algoritmo de caminhos mínimos de acordo com os pesos (caderno 04).

## 7. Reconstrução e verificações

Para reconstruir caminho de BFS, parta do alvo e siga `pai` até a origem; inverta a sequência. Se `pai[t]` nunca foi definido e t≠s, t não foi alcançado. O comprimento reconstruído deve coincidir com `dist[t]`. Em DFS, `pai` também reconstrói um caminho, mas não há garantia de ser o menor.

Exemplo da figura: partindo de s, uma reconstrução de t é s–a–c–t ou s–b–d–t (conforme quais arcos de ligação se escolham); ambos têm três arestas. A propriedade importante da BFS é que nenhuma rota com menos arestas existe, pois todas as camadas anteriores já foram examinadas antes da descoberta de t.

## 8. Exercícios

1. Em um grafo não ponderado, BFS encontra menor caminho segundo qual métrica? **Resposta:** número de arestas, não soma de pesos arbitrários.
2. Um grafo não direcionado tem duas componentes. Quantas árvores de busca uma DFS completa produz? **Resposta:** duas árvores, uma por componente.
3. Um dígrafo é fracamente conexo; isso garante que exista caminho dirigido entre todo par? **Resposta:** não. Desconsiderar direção só garante conexão no grafo subjacente.
4. A sequência A–B–C–A–B do exemplo é trilha? **Resposta:** não: a aresta AB é usada duas vezes. É um passeio, pois cada passo ainda segue uma aresta.
5. Ao executar BFS, o que significa `dist[v]=3`? **Resposta:** foi encontrado um caminho de três arestas da origem até v, e nenhum com menos arestas existe.

## Referências

- Cormen, Thomas H. et al. *Introduction to Algorithms*. 4th ed. MIT Press, 2022. Capítulos de busca em largura e profundidade.
- Sedgewick e Wayne, [Graph search](https://algs4.cs.princeton.edu/41graph/).
- [Slides 05–09](README.md#materiais-de-aula-encontrados).
