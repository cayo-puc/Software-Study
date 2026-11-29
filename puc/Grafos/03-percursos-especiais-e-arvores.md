# Percursos especiais e árvores

> **Aulas identificadas:** grafos Hamiltonianos e Eulerianos/Fleury (10), material sobre árvores e ordenação topológica por DFS/Kahn. Propriedades, algoritmos e exercícios são explicações complementares quando não identificadas como título literal do slide.

## 1. Percursos Eulerianos e Hamiltonianos

Um **circuito Euleriano** percorre cada aresta exatamente uma vez e retorna à origem; um **caminho Euleriano** percorre cada aresta uma vez sem exigir retorno. Um **ciclo Hamiltoniano** visita cada vértice exatamente uma vez e retorna ao início; um caminho Hamiltoniano visita cada vértice uma vez. Euler trata de **arestas**, Hamilton de **vértices**.

### Condições úteis em grafos não direcionados

Desconsiderando vértices isolados, um grafo conexo tem circuito Euleriano se e somente se todos os vértices têm grau par. Tem caminho Euleriano aberto se e somente se exatamente dois vértices têm grau ímpar. Vértices ímpares são extremos possíveis.

Exemplo: no caminho A–B–C–D, graus 1,2,2,1, então existe trilha Euleriana aberta de A a D, mas não circuito. Num ciclo, todos têm grau 2 e o próprio ciclo é Euleriano.

Não há condição simples igualmente eficiente e necessária/suficiente para Hamiltonianidade em grafos gerais; decidir o ciclo Hamiltoniano é NP-completo. Critérios conhecidos são suficientes, não testes universais.

## 2. Algoritmo de Fleury

Fleury constrói uma trilha Euleriana escolhendo a cada passo uma aresta disponível que não seja ponte, exceto quando não houver alternativa. Remove a aresta usada e segue até consumir todas. A regra evita abandonar prematuramente uma parte restante do grafo. Implementação ingênua que testa ponte a cada passo pode ser lenta, aproximadamente \(O(E^2)\); Hierholzer é alternativa linear \(O(V+E)\) (complemento).

### Exemplo

Considere o ciclo A–B–C–D–A. Todos os graus são pares. Iniciando em A, escolha AB, depois BC, CD e DA. Cada aresta aparece uma única vez e retorna a A. Em um ciclo, qualquer início/direção funciona; a regra sobre pontes não altera a escolha inicial.

## 3. Árvores

![Árvore enraizada com raiz r, dois níveis de descendentes e quatro folhas.](imagens/arvore-enraizada.svg)

**Figura 1.** A estrutura tem sete vértices e seis arestas, é conexa e não contém ciclo; portanto, é uma árvore. A raiz r tem filhos a e b. Os vértices c,d,e,f são folhas nesta árvore enraizada. Em algoritmo, esse desenho também pode ser a árvore produzida por uma busca, embora a raiz seja uma escolha de orientação e não uma propriedade de árvore não enraizada.

Uma **árvore** é um grafo não direcionado conexo e acíclico. Para grafo finito, são equivalentes:

- conexo e sem ciclos;
- entre todo par de vértices existe exatamente um caminho simples;
- conexo e tem \(n-1\) arestas;
- acíclico e tem \(n-1\) arestas.

Uma prova da contagem: toda árvore com pelo menos dois vértices tem folha (por exemplo, ponta de um caminho simples máximo). Remova essa folha e sua única aresta; sobra uma árvore menor. Por indução, arestas \((n-2)+1=n-1\). Para demonstrar unicidade de caminho, dois caminhos distintos entre o mesmo par formariam ciclo.

Uma **floresta** é acíclica, possivelmente desconexa; com n vértices e c componentes, tem \(n-c\) arestas. Em árvore com n≥2, há pelo menos duas folhas.

### Enraizamento e vocabulário

Escolher uma raiz organiza uma árvore em relações pai/filho. **Folha** não tem filhos (em árvore não enraizada, grau 1, com ressalva da árvore de um vértice); **altura** é a maior distância da raiz a uma folha; **ancestral/descendente** descrevem a relação ao longo dos pais. Árvores modelam hierarquias, sintaxe, índices e decisões.

## 4. Árvores geradoras

Uma árvore geradora de G é subgrafo que contém todos os vértices e é uma árvore. Todo grafo conexo possui uma árvore geradora: execute DFS/BFS e mantenha as arestas que descobrem cada vértice. Uma floresta geradora tem uma árvore por componente.

## 5. Ordenação topológica

Uma **ordenação topológica** de um dígrafo coloca u antes de v para cada arco u→v. Existe se e somente se o grafo é acíclico (DAG). Representa dependências: se uma tarefa precisa de outra, a predecessora deve vir primeiro.

### Kahn

1. Calcule graus de entrada; insira todos os vértices de grau zero numa fila.
2. Retire um, acrescente à ordem e “remova” seus arcos, atualizando graus.
3. Insira vértices que chegam a grau zero.
4. Se foram emitidos menos de V vértices, há ciclo; senão, a lista é uma ordenação.

Tempo \(O(V+E)\). Em DAG, sempre há pelo menos um vértice de grau zero: se todos tivessem predecessor, seguir predecessores indefinidamente num grafo finito encontraria ciclo.

### Exemplo resolvido

Dependências: A→C, B→C, C→D. Inicialmente graus de entrada A=0, B=0, C=2, D=1. Emita A e B (a ordem entre eles pode variar); C passa a 0 e é emitido; então D. Resultado A,B,C,D. Também B,A,C,D é válido. DFS oferece outro método: em DAG, ordenar por tempo decrescente de término; uma aresta de retorno detecta ciclo.

**Como conferir uma ordem candidata:** percorra todos os arcos e confirme que a origem sempre aparece antes do destino. Se qualquer arco apontar para uma posição anterior, a ordem não respeita a dependência. Uma ordem válida não precisa ser única: tarefas sem caminho de dependência entre si podem trocar de posição.

## 6. Exercícios

1. Árvore com 12 vértices: quantas arestas? **Resposta:** 11.
2. Grafo conexo com 9 vértices e 8 arestas: se é simples? Ele é árvore? **Resposta:** sim, conexo e \(m=n-1\), portanto acíclico.
3. Para ciclo Euleriano, todos os graus precisam ser pares; essa condição garante ciclo Hamiltoniano? **Resposta:** não; Euler e Hamilton impõem requisitos diferentes.
4. Se Kahn termina com 4 de 5 vértices, o que se conclui? **Resposta:** há ciclo (ao menos um subgrafo residual cíclico).

## Referências

- Diestel, *Graph Theory*, [site do autor](https://diestel-graph-theory.com/).
- Cormen et al., *Introduction to Algorithms*, capítulos sobre árvores e ordenação topológica.
- [Materiais de aula sobre percursos, árvores e ordenação](README.md#materiais-de-aula-encontrados).
