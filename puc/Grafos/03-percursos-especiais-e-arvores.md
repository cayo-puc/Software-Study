# Percursos especiais e árvores

> **Aulas identificadas:** grafos Hamiltonianos e Eulerianos/Fleury (10), material sobre árvores e ordenação topológica por DFS/Kahn. Propriedades, algoritmos e exercícios são explicações complementares quando não identificadas como título literal do slide.
>
> **Notas pessoais integradas:** acrescentei a motivação histórica de Euler e as condições de paridade dos graus para percursos Eulerianos, explicando a diferença entre percorrer arestas e visitar vértices.

## 1. Percursos Eulerianos e Hamiltonianos

Um **circuito Euleriano** percorre cada aresta exatamente uma vez e retorna à origem; um **caminho Euleriano** percorre cada aresta uma vez sem exigir retorno. Um **ciclo Hamiltoniano** visita cada vértice exatamente uma vez e retorna ao início; um caminho Hamiltoniano visita cada vértice uma vez. Euler trata de **arestas**, Hamilton de **vértices**.

| Pergunta | Euler | Hamilton |
|---|---|---|
| O que precisa ser usado/visitado? | Cada aresta exatamente uma vez | Cada vértice exatamente uma vez |
| Pode repetir vértices? | Sim, pode voltar a um vértice | Não, num caminho/ciclo Hamiltoniano os vértices não se repetem |
| Analogia | Percorrer cada rua uma vez | Visitar cada cidade uma vez |

Exemplo que separa as ideias: no triângulo A–B–C–A com uma ponta C–D, a sequência D–C–A–B–C usa cada aresta uma vez (Euler), mas repete C. Já D–C–A–B visita os quatro vértices uma vez (Hamilton), porém não percorre a aresta B–C. Uma sequência pode cumprir um objetivo e não o outro.

O problema histórico das pontes de Königsberg pergunta se seria possível caminhar pela cidade cruzando cada ponte exatamente uma vez. Ao trocar cada região por vértice e cada ponte por aresta, a pergunta vira: “o grafo tem caminho Euleriano?”. Isso explica a origem da ideia de modelar um problema real com vértices e arestas; a pergunta não é sobre visitar cada região uma única vez.

### Condições úteis em grafos não direcionados

Desconsiderando vértices isolados, um grafo conexo tem circuito Euleriano se e somente se todos os vértices têm grau par. Tem caminho Euleriano aberto se e somente se exatamente dois vértices têm grau ímpar. Vértices ímpares são extremos possíveis.

**Por que a paridade aparece?** Em cada visita a um vértice intermediário, uma aresta usada para chegar precisa ser acompanhada por outra ainda não usada para sair. As arestas incidentes, portanto, formam pares. Num circuito, isso vale inclusive para a origem, então todos os graus são pares. Num caminho aberto, só início e fim ficam com uma incidência sem par; por isso exatamente dois vértices podem ter grau ímpar.

Exemplo: no caminho A–B–C–D, graus 1,2,2,1, então existe trilha Euleriana aberta de A a D, mas não circuito. Num ciclo, todos têm grau 2 e o próprio ciclo é Euleriano.

Checklist antes de tentar construir um percurso Euleriano:

1. Ignore vértices isolados: eles não participam de arestas.
2. Verifique se os vértices de grau positivo ficam numa única componente.
3. Conte os graus ímpares: zero significa circuito; dois significa caminho aberto; qualquer outro número significa que não existe percurso Euleriano.
4. A contagem decide se existe; um algoritmo como Fleury encontra a sequência.

Não há condição simples igualmente eficiente e necessária/suficiente para Hamiltonianidade em grafos gerais; decidir o ciclo Hamiltoniano é NP-completo. Critérios conhecidos são suficientes, não testes universais.

## 2. Algoritmo de Fleury

Fleury constrói uma trilha Euleriana escolhendo a cada passo uma aresta disponível que não seja ponte, exceto quando não houver alternativa. Remove a aresta usada e segue até consumir todas. A regra evita abandonar prematuramente uma parte restante do grafo. Implementação ingênua que testa ponte a cada passo pode ser lenta, aproximadamente $O(E^2)$; Hierholzer é alternativa linear $O(V+E)$ (complemento).

### Exemplo

Considere o ciclo A–B–C–D–A. Todos os graus são pares. Iniciando em A, escolha AB, depois BC, CD e DA. Cada aresta aparece uma única vez e retorna a A. Em um ciclo, qualquer início/direção funciona; a regra sobre pontes não altera a escolha inicial.

Um exemplo com uma ponte mostra por que Fleury precisa dessa regra:

![Dois triângulos unidos pela ponte C–D, usada por último na trilha de Fleury.](imagens/fleury-ponte.svg)

Os dois triângulos são ligados apenas por C–D. Os vértices C e D têm grau 3 (ímpar); os outros têm grau 2. Portanto, existe trilha Euleriana aberta de C até D. Comece no vértice ímpar C:

| Passo | Aresta escolhida | Por que essa escolha? |
|---|---|---|
| 1 | C–A | Não é ponte; ainda há outro caminho no triângulo esquerdo |
| 2 | A–B | É a única aresta não usada que sai de A |
| 3 | B–C | Fecha o triângulo esquerdo; voltamos a C |
| 4 | C–D | Agora é a única aresta não usada que sai de C; podemos cruzar |
| 5–7 | D–E, E–F, F–D | Percorre todas as arestas restantes e termina em D |

Se, no passo 1, atravessássemos C–D, gastaríamos a única ligação entre os triângulos. Poderíamos completar o triângulo da direita, mas ficaríamos sem como voltar ao da esquerda para usar A–B–C. Fleury evita essa escolha enquanto houver outra saída.

## 3. Árvores

![Árvore enraizada com raiz r, dois níveis de descendentes e quatro folhas.](imagens/arvore-enraizada.svg)

**Figura 1.** A estrutura tem sete vértices e seis arestas, é conexa e não contém ciclo; portanto, é uma árvore. A raiz r tem filhos a e b. Os vértices c,d,e,f são folhas nesta árvore enraizada. Em algoritmo, esse desenho também pode ser a árvore produzida por uma busca, embora a raiz seja uma escolha de orientação e não uma propriedade de árvore não enraizada.

Uma **árvore** é um grafo não direcionado conexo e acíclico. Para grafo finito, são equivalentes:

- conexo e sem ciclos;
- entre todo par de vértices existe exatamente um caminho simples;
- conexo e tem $n-1$ arestas;
- acíclico e tem $n-1$ arestas.

Uma prova da contagem: toda árvore com pelo menos dois vértices tem folha (por exemplo, ponta de um caminho simples máximo). Remova essa folha e sua única aresta; sobra uma árvore menor. Por indução, arestas $(n-2)+1=n-1$. Para demonstrar unicidade de caminho, dois caminhos distintos entre o mesmo par formariam ciclo.

Uma **floresta** é acíclica, possivelmente desconexa; com n vértices e c componentes, tem $n-c$ arestas. Em árvore com n≥2, há pelo menos duas folhas.

Pense numa árvore como uma rede de caminhos sem voltas: entre dois pontos existe um único caminho. Se houvesse dois caminhos diferentes entre os mesmos pontos, eles formariam um ciclo; se não houvesse caminho nenhum, o grafo seria desconexo. Por isso a árvore com n vértices precisa ter exatamente n−1 arestas: cada nova aresta deve conectar um vértice ainda separado, sem criar volta.

### Enraizamento e vocabulário

Escolher uma raiz organiza uma árvore em relações pai/filho. **Folha** não tem filhos (em árvore não enraizada, grau 1, com ressalva da árvore de um vértice); **altura** é a maior distância da raiz a uma folha; **ancestral/descendente** descrevem a relação ao longo dos pais. Árvores modelam hierarquias, sintaxe, índices e decisões.

No desenho, r é a raiz, a e b são filhos de r, e c,d,e,f são folhas: não têm filhos. Em uma estrutura de pastas, por exemplo, a raiz pode ser a pasta principal, subpastas são descendentes e arquivos sem subpastas correspondem a folhas.

## 4. Árvores geradoras

Uma árvore geradora de G é subgrafo que contém todos os vértices e é uma árvore. Todo grafo conexo possui uma árvore geradora: execute DFS/BFS e mantenha as arestas que descobrem cada vértice. Uma floresta geradora tem uma árvore por componente.

Se G é uma rede de cidades conectada por estradas, uma árvore geradora mantém todas as cidades ligadas, mas remove estradas redundantes que fechariam ciclos. Para n cidades, ela tem n−1 estradas. Se o objetivo for minimizar o custo total dessas estradas, procuramos uma **árvore geradora mínima** (Prim e Kruskal, no caderno 04).

## 5. Ordenação topológica

Uma **ordenação topológica** de um dígrafo coloca u antes de v para cada arco u→v. Existe se e somente se o grafo é acíclico (DAG). Representa dependências: se uma tarefa precisa de outra, a predecessora deve vir primeiro.

### Kahn

1. Calcule graus de entrada; insira todos os vértices de grau zero numa fila.
2. Retire um, acrescente à ordem e “remova” seus arcos, atualizando graus.
3. Insira vértices que chegam a grau zero.
4. Se foram emitidos menos de V vértices, há ciclo; senão, a lista é uma ordenação.

Tempo $O(V+E)$. Em DAG, sempre há pelo menos um vértice de grau zero: se todos tivessem predecessor, seguir predecessores indefinidamente num grafo finito encontraria ciclo.

### Exemplo resolvido

Dependências: A→C, B→C, C→D. Inicialmente graus de entrada A=0, B=0, C=2, D=1. Emita A e B (a ordem entre eles pode variar); C passa a 0 e é emitido; então D. Resultado A,B,C,D. Também B,A,C,D é válido. DFS oferece outro método: em DAG, ordenar por tempo decrescente de término; uma aresta de retorno detecta ciclo.

| Momento | Graus de entrada restantes | Fila de grau zero | Ação |
|---|---|---|---|
| inicial | A:0, B:0, C:2, D:1 | A, B | começa com tarefas sem pré-requisito |
| retira A | B:0, C:1, D:1 | B | remove a dependência A→C |
| retira B | C:0, D:1 | C | agora C já não depende de A ou B |
| retira C | D:0 | D | remove C→D |
| retira D | nenhum vértice restante | vazia | ordenação completa |

Se ao final sobrarem vértices que nunca chegaram a grau zero, há um ciclo de dependências. Por exemplo, A→B e B→A obrigariam cada tarefa a esperar pela outra; não existe primeira tarefa que pudesse começar.

**Como conferir uma ordem candidata:** percorra todos os arcos e confirme que a origem sempre aparece antes do destino. Se qualquer arco apontar para uma posição anterior, a ordem não respeita a dependência. Uma ordem válida não precisa ser única: tarefas sem caminho de dependência entre si podem trocar de posição.

## 6. Exercícios

1. Árvore com 12 vértices: quantas arestas? **Resposta:** 11.
2. Grafo conexo com 9 vértices e 8 arestas: se é simples? Ele é árvore? **Resposta:** sim, conexo e $m=n-1$, portanto acíclico.
3. Para ciclo Euleriano, todos os graus precisam ser pares; essa condição garante ciclo Hamiltoniano? **Resposta:** não; Euler e Hamilton impõem requisitos diferentes.
4. Se Kahn termina com 4 de 5 vértices, o que se conclui? **Resposta:** há ciclo (ao menos um subgrafo residual cíclico).

## Referências

- Diestel, *Graph Theory*, [site do autor](https://diestel-graph-theory.com/).
- Cormen et al., *Introduction to Algorithms*, capítulos sobre árvores e ordenação topológica.
- [Materiais de aula sobre percursos, árvores e ordenação](README.md#materiais-de-aula-encontrados).
