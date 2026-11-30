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

### Tipos de aresta

Durante uma busca em largura em um grafo não direcionado, a aresta `{v, w}` pode ser rotulada de uma das seguintes quatro formas:

- **Aresta de árvore ou pai:** quando a aresta `{v, w}` é usada para visitar `w` pela 1ª vez, isto é, caso `nível[w] = nível[v] + 1` e `pai[w] = v`.

- **Aresta de tio:** caso `nível[w] = nível[v] + 1` e `pai[w] ≠ v`.

- **Aresta de irmão:** caso `nível[w] = nível[v]` e `pai[w] = pai[v]`.

- **Aresta de primo:** caso `nível[w] = nível[v]` e `pai[w] ≠ pai[v]`.

**Atenção:** as classificações de avanço e cruzamento são utilizadas na DFS de grafos direcionados, não na BFS.

### BFS e grafos bipartidos

Um grafo é bipartido quando podemos dividir seus vértices em dois conjuntos, de maneira que nenhuma aresta conecte dois vértices do mesmo conjunto.

Uma forma de identificar isso é utilizar os níveis da BFS.

Se todas as arestas conectarem níveis de paridades diferentes, o grafo é bipartido!!!

**E quando aparece uma aresta entre vértices do mesmo nível?**

Imagine que temos uma aresta entre B e C, sendo ambos do nível 1.

O caminho pela árvore BFS seria:

A → B

A → C

E agora temos a aresta B → C.

Isso forma um ciclo:

A → B → C → A

Esse ciclo tem 3 arestas, ou seja, é ímpar.

Aresta entre vértices do mesmo nível **Aresta de irmão**: evidencia um ciclo ímpar e, portanto, o grafo não é bipartido.

### Propriedade fundamental da BFS

Uma propriedade fundamental da busca em largura (BFS) é:

\[
|nível[v] - nível[w]| \leq 1
\]

Isso significa que uma aresta nunca pode conectar vértices cujos níveis diferem por 2 ou mais.

#### Por quê?

Imagine que temos uma aresta ligando B ao G:

- B está no nível 1.
- G está no nível 2.

Isso é permitido.

Mas imagine uma aresta ligando A diretamente a um vértice no nível 3.

Se essa aresta existisse, o vértice deveria ter sido descoberto no nível 1, pois A é a raiz.

Portanto, uma aresta entre vértices de níveis 0 e 3 seria impossível em uma BFS corretamente executada.


## 3. Busca em profundidade (DFS)

![Estados dos vértices durante uma execução de DFS mostrados nos slides da disciplina.](imagens/dfs-slide-03.png)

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

### Classificação dos tipos de aresta

Durante uma busca em profundidade (DFS) em um grafo direcionado, as arestas podem ser classificadas em quatro tipos:

- **Aresta de árvore:** quando a aresta é utilizada para descobrir um vértice que ainda não foi visitado, fazendo parte da árvore DFS.

- **Aresta de retorno (back edge):** quando a aresta aponta para um vértice ancestral na árvore DFS. **Indica a existência de um ciclo**.

- **Aresta de avanço (forward edge):** quando a aresta aponta para um descendente já descoberto, mas não é a aresta utilizada para descobri-lo.

- **Aresta de cruzamento (cross edge):** quando a aresta conecta dois vértices que não possuem relação de ancestralidade entre si na árvore DFS, ou seja, nenhum é ancestral ou descendente do outro.

- **DFS em grafo direcionado:** possui as quatro classificações: árvore, retorno, avanço e cruzamento.

- **DFS em grafo não direcionado:** possui apenas arestas de árvore e de retorno. Toda aresta que não pertence à árvore DFS é uma aresta de retorno.

**Atenção:** as classificações de avanço e cruzamento são utilizadas na DFS de grafos direcionados, não na BFS.

## 4. Alcançabilidade, conectividade e componentes

Antes dos detalhes, esta tabela separa perguntas que parecem parecidas, mas pedem respostas diferentes:

| Conceito | Pergunta em linguagem simples | Ferramenta/resultado |
|---|---|---|
| Alcançabilidade | Saindo de u, consigo chegar a v seguindo as setas? | BFS/DFS ou fecho transitivo |
| Componente conexa | Quais vértices ficam no mesmo grupo se as arestas não têm direção? | Uma busca por grupo |
| Componente fortemente conexa | Quais vértices de um dígrafo conseguem ir e voltar entre si? | Kosaraju usa DFS e o grafo transposto |
| Corte | Que conjunto de vértices ou arestas preciso remover para separar partes? | Identificar vulnerabilidades da rede |
| Articulação / ponte | Um único vértice / uma única aresta cuja remoção separa o grafo? | Casos mínimos de cortes |
| $\kappa(G)$ / $\lambda(G)$ | Quantos vértices / quantas arestas, no mínimo, precisam falhar para desconectar? | Medidas de robustez |

Uma analogia útil é uma rede de ruas. **Alcançabilidade** pergunta se existe uma rota de A até B. **Componentes** identificam bairros entre os quais há rotas. Um **corte** é um conjunto de ruas ou cruzamentos que, fechado, separa os bairros. Uma ponte ou articulação é um ponto único de falha. Em ruas de mão única (dígrafo), ida e volta são perguntas diferentes; por isso estudamos componentes fortemente conexas e usamos o grafo com todas as setas invertidas.

### Alcançabilidade

Em um dígrafo, dizemos que **v é alcançável a partir de u** quando existe um caminho dirigido de u até v, seguindo as setas no sentido correto. Se houver A→B, isso permite ir de A para B; não permite concluir que B alcança A. A alcançabilidade em dígrafos, portanto, não é necessariamente simétrica.

Há duas convenções para o caminho de u até ele mesmo. A relação **não reflexiva** exige caminho com pelo menos uma aresta; a relação **reflexiva** considera também o caminho vazio, de comprimento zero, então todo vértice alcança a si próprio. Vou indicar qual convenção está sendo usada quando montarmos uma matriz.

Uma busca BFS ou DFS iniciada em u encontra exatamente os vértices alcançáveis a partir de u: a busca só segue arestas existentes e, ao terminar, já examinou as saídas de todo vértice que conseguiu alcançar. Isso responde uma pergunta de uma origem. Para responder a mesma pergunta de todas as origens, usamos o fecho transitivo.

### Conectividade e componentes

Em um grafo **não direcionado**, conectado significa que há caminho entre qualquer par de vértices. Uma **componente conexa** é um conjunto maximal de vértices que são alcançáveis uns dos outros. “Maximal” quer dizer que não dá para acrescentar outro vértice do grafo sem perder a propriedade de conexão. Um vértice isolado é, sozinho, uma componente.

![Grafo desconexo com duas componentes e um vértice isolado.](imagens/componentes-conexas.svg)

**Figura 3.** As partes em verde e azul são componentes conexas distintas; G está isolado e forma sua própria componente. Embora D e E apareçam próximos no papel, não há caminho entre eles: posição não cria aresta.

![Exemplo dos slides em que cada contorno pontilhado delimita uma componente conexa maximal.](imagens/componentes-slide-40.png)

**Figura 4. Fonte: slide 40 do PDF [“09-Conectividade-Separabilidade - Kosaraju”](<Slides/09-Conectividade-Separabilidade - Kosaraju.pdf>).** O contorno pontilhado agrupa vértices que estão conectados entre si. Não há caminho entre contornos diferentes. As componentes são maximais: todo vértice que pudesse ser incorporado sem perder a conexão já está dentro do contorno.

Em linguagem simples: dentro de uma componente, você consegue ir de qualquer ponto a qualquer outro seguindo arestas. Um vértice isolado forma sozinho uma componente. Para contar componentes, comece uma busca num vértice ainda não visitado e marque tudo que ela alcança; quando a busca terminar, aumente o contador e reinicie em outro vértice não visitado. Cada reinício corresponde a uma componente diferente.

| Reinício | Vértices alcançados | Componente encontrada |
|---|---|---|
| 1 | A, B, C, D | {A,B,C,D} |
| 2 | E, F | {E,F} |
| 3 | G | {G} — vértice isolado |

Este é um exemplo de procedimento, não um grafo do slide: ao terminar, há três componentes. O custo total continua $O(V+E)$ porque cada vértice e aresta é examinado um número limitado de vezes.

Em um **dígrafo**, há duas noções importantes:

- **Fortemente conexo:** para cada par u,v, existe caminho dirigido de u a v e também de v a u.
- **Fracamente conexo:** se ignorarmos as setas e tratarmos cada arco como uma aresta sem direção, o grafo resultante é conexo.

Uma **componente fortemente conexa** (CFC) é um conjunto maximal em que cada vértice alcança todos os outros seguindo as setas. Dentro de uma CFC há ida e volta entre todos os pares; entre CFCs pode haver arcos em apenas um sentido.

### Grafo transposto (ou reverso)

O **transposto** de um dígrafo G, também chamado **grafo reverso**, mantém os mesmos vértices e inverte todos os arcos. Para cada arco u→v em G, existe v→u em $G^T$. Não se mudam os vértices nem se “espelha” o desenho: apenas se inverte a direção de cada aresta.

Se A é a matriz de adjacência de G, a matriz do transposto é $A^T$, isto é, trocamos linhas por colunas. Em listas de adjacência, o que era sucessor de u passa a ser predecessor de u (e vice-versa).

### Fecho transitivo

O **fecho transitivo** registra alcançabilidade entre todos os pares. Crie uma matriz $T$ de tamanho $|V|\times|V|$: $T[i][j]=1$ quando j é alcançável a partir de i; caso contrário, vale 0. A matriz começa como a matriz de adjacência e recebe 1 para cada par ligado por um caminho de dois ou mais arcos.

![O fecho transitivo inclui a relação A→C porque há o caminho A→B→C, apesar de não existir esse arco em G.](imagens/fecho-transitivo.svg)

No segundo painel, a seta tracejada é uma **relação inferida pela existência de caminho**, não uma nova aresta que necessariamente será adicionada à rede original. O vértice D fica fora porque não há caminho dirigido de A até D.

Considere o dígrafo A→B e B→C, com D isolado. A matriz de adjacência descreve apenas arcos diretos:

| Adjacência | A | B | C | D |
|---|---:|---:|---:|---:|
| **A** | 0 | 1 | 0 | 0 |
| **B** | 0 | 0 | 1 | 0 |
| **C** | 0 | 0 | 0 | 0 |
| **D** | 0 | 0 | 0 | 0 |

Mas C é alcançável a partir de A pelo caminho A→B→C, embora não exista arco direto A→C. O fecho transitivo **não reflexivo** fica:

| Alcançabilidade por caminho com pelo menos 1 arco | A | B | C | D |
|---|---:|---:|---:|---:|
| **A** | 0 | 1 | 1 | 0 |
| **B** | 0 | 0 | 1 | 0 |
| **C** | 0 | 0 | 0 | 0 |
| **D** | 0 | 0 | 0 | 0 |

Alguns livros usam “fecho transitivo” para a versão **reflexiva-transitiva**, que também marca a diagonal com 1 por causa do caminho vazio. Nesse caso, basta acrescentar 1 em A→A, B→B, C→C e D→D. A diagonal do fecho não reflexivo só vale 1 se houver ciclo que volte ao próprio vértice.

#### Algoritmo de Warshall

Warshall calcula esse fecho sem executar uma busca separada a partir de cada vértice. Considere os vértices como possíveis intermediários em ordem. Ao permitir o vértice k, i alcança j se já alcançava j, ou se alcança k e k alcança j:

$$
T[i][j]\leftarrow T[i][j]\lor(T[i][k]\land T[k][j]).
$$

```text
T = matriz de adjacência
para cada k:
    para cada i:
        para cada j:
            T[i][j] = T[i][j] OU (T[i][k] E T[k][j])
```

Para o exemplo, ao permitir B como intermediário, já sabemos que A alcança B e B alcança C; por isso marcamos A→C. A diagonal é inicializada com 1 apenas se quisermos o fecho reflexivo-transitivo. Tempo $O(V^3)$ e espaço $O(V^2)$; para um único vértice de origem, uma BFS/DFS é mais econômica.

### Algoritmo de Kosaraju para componentes fortemente conexas

Kosaraju encontra todas as CFCs em duas buscas em profundidade e uma inversão dos arcos. A aula 09 apresenta o exemplo por meio de tempos de descoberta/finalização e do grafo $G^R$.

![Quadro do exemplo de Kosaraju nos slides, com tempos da primeira DFS e o grafo reverso $G^R$.](imagens/kosaraju-slide-61.png)

**Figura 5. Fonte: slide 61 do PDF [“09-Conectividade-Separabilidade - Kosaraju”](<Slides/09-Conectividade-Separabilidade - Kosaraju.pdf>).** As setas do desenho são as do grafo reverso, e os tempos vêm da primeira DFS. Os contornos destacam grupos identificados como componentes; a sequência de finalização determina por onde começar a segunda busca.

1. Faça uma DFS completa em G e anote cada vértice quando sua chamada termina. Se G tiver partes desconexas, reinicie em cada vértice ainda branco.
2. Construa $G^T$ invertendo cada arco. (grafo transposto)
3. Ordene os vértices do maior para o menor tempo de término da primeira DFS.
4. Percorra essa ordem. Sempre que encontrar vértice ainda não visitado, faça uma DFS em $G^T$. Todos os vértices alcançados nessa busca formam uma CFC.

#### Execução completa em um exemplo pequeno

Use os arcos A→B, B→C, C→A, C→D, D→E, E→D e E→F. As listas de vizinhos são percorridas em ordem alfabética.

**Primeira DFS em G:** começando em A, a busca aprofunda A→B→C→D→E→F. F não tem saída nova, então as chamadas terminam na ordem F, E, D, C, B, A. A segunda passagem usa a ordem inversa desse término: A, B, C, D, E, F.

Agora inverta os arcos: B→A, C→B, A→C, D→C, E→D, D→E e F→E.

| Raiz da segunda DFS em $G^T$ | Vértices alcançados ainda não classificados | CFC encontrada | Por que a busca para ali? |
|---|---|---|---|
| A | A, C, B | {A,B,C} | D→C entra em C, mas C já foi visitado; não há arco de volta da CFC para D |
| B, depois C | nenhum novo | — | já pertencem a {A,B,C} |
| D | D, E | {D,E} | D e E alcançam um ao outro no transposto |
| E | nenhum novo | — | já pertence a {D,E} |
| F | F | {F} | seu único arco F→E leva a uma CFC já identificada |

Assim, as CFCs são {A,B,C}, {D,E} e {F}. Em G, C alcança D, mas D não alcança C; por isso as duas primeiras CFCs são distintas. Um vértice isolado ou sem ciclo próprio também forma uma CFC de um único vértice.

**Por que funciona, intuitivamente?** A primeira DFS dá prioridade de término às componentes que estão “antes” das outras no grafo condensado (o DAG que contrai cada CFC em um vértice). Ao inverter as setas, a componente escolhida primeiro não consegue escapar para uma componente ainda não identificada. Assim, a busca no transposto coleta exatamente uma CFC por vez.

O tempo total é $O(V+E)$: cada passagem examina vértices e arcos em tempo linear, e construir $G^T$ também percorre cada arco uma vez. O espaço é $O(V+E)$ para o transposto, marcações e ordem de término. Kosaraju é simples de entender, mas precisa manter ou construir o grafo reverso; Tarjan é uma alternativa de uma passagem (complemento, não identificado como aula).

## 5. Separabilidade: cortes, articulações e pontes

### Cortes: a ideia geral

Um **corte** é um conjunto de elementos cuja remoção separa o grafo. Os elementos removidos podem ser arestas ou vértices; dizer qual tipo é importante.

Em um grafo conexo, um **corte de arestas** é um conjunto $F\subseteq E$ cuja remoção deixa o grafo desconexo. O tamanho do corte é $|F|$. Uma única aresta que, removida, desconecta o grafo é uma **ponte**.

![Exemplo dos slides de um corte de arestas: remover as duas arestas destacadas isola o vértice c.](imagens/corte-arestas-slide-70.png)

**Figura 6. Fonte: slide 70 do PDF [“09-Conectividade-Separabilidade - Kosaraju”](<Slides/09-Conectividade-Separabilidade - Kosaraju.pdf>).** As duas arestas verdes formam um corte: sem elas, c fica separado dos outros vértices. O conjunto precisa ser removido como um todo; nenhuma das duas, sozinha, precisa ser ponte.

Uma forma comum de especificar um corte é escolher um conjunto de vértices $S$ e separar S de $V\setminus S$. A **fronteira de arestas** é

$$
\delta(S)=\{\{u,v\}\in E: u\in S, v\notin S\}.
$$

São exatamente as arestas que cruzam a linha divisória. Removê-las impede qualquer caminho entre S e o restante. O conjunto S não pode ser vazio nem conter todos os vértices se queremos uma partição não trivial.

![Nos slides, a fronteira de S é construída escolhendo todas as arestas com uma ponta dentro e outra fora.](imagens/corte-fronteira-slide-75.png)

**Figura 7. Fonte: slide 75 do PDF [“09-Conectividade-Separabilidade - Kosaraju”](<Slides/09-Conectividade-Separabilidade - Kosaraju.pdf>).** Esse corte é definido por uma partição dos vértices; a fronteira contém as arestas que atravessam a partição. É uma maneira sistemática de formar um corte de arestas.

No exemplo do slide, $S=\{a,c,e\}$. As arestas que cruzam para fora são $\delta(S)=\{\{a,b\},\{a,f\},\{e,b\},\{e,f\}\}$. Uma aresta como a–c fica fora da fronteira porque as duas extremidades pertencem a S.

Um **corte de vértices** é um conjunto $S\subseteq V$ cuja remoção (junto com as arestas incidentes) desconecta o grafo ou o torna trivial, conforme a convenção do material. Uma articulação é um corte de vértices de tamanho 1 que aumenta o número de componentes.

![Corte de vértices {a,e} mostrado nos slides: a remoção separa o conjunto restante.](imagens/corte-vertices-slide-65.png)

**Figura 8. Fonte: slide 65 do PDF [“09-Conectividade-Separabilidade - Kosaraju”](<Slides/09-Conectividade-Separabilidade - Kosaraju.pdf>).** O corte contém dois vértices, a e e. Remover esses vértices e todas as arestas incidentes separa o grafo em partes. Portanto, é um corte de vértices, mas nenhum dos dois precisa ser uma articulação sozinho.

### Conectividade por vértices e por arestas

A **conectividade por vértices** $\kappa(G)$ é o menor número de vértices que precisamos remover para desconectar o grafo; a **conectividade por arestas** $\lambda(G)$ é o menor número de arestas que precisamos remover. O **grau mínimo** $\delta(G)$ é apenas o menor grau entre os vértices. Para grafo conexo não trivial, vale

$$
\kappa(G)\leq\lambda(G)\leq\delta(G).
$$

Em palavras: $\kappa$ mede quantos vértices é preciso remover para separar a rede; $\lambda$ mede quantas arestas; $\delta$ é o menor número de conexões que um vértice tem. Um vértice de grau mínimo pode ser isolado removendo todas as suas arestas incidentes, o que explica $\lambda\leq\delta$. A relação não diz que os três valores sempre são iguais.

![Resumo de conectividade por vértices κ, por arestas λ e grau mínimo δ nos slides.](imagens/conectividade-kappa-lambda-slide-80.png)

**Figura 9. Fonte: slide 80 do PDF [“09-Conectividade-Separabilidade - Kosaraju”](<Slides/09-Conectividade-Separabilidade - Kosaraju.pdf>).** O slide compara os dois grafos: os números de cortes mínimos podem ser diferentes mesmo quando os desenhos têm estrutura parecida.

### Articulações e pontes

Em um grafo conexo, um vértice $v$ é **articulação** (ou vértice de corte) se removê-lo aumenta o número de componentes conexas. Ele é um ponto único de falha: todas as rotas entre certas partes passam por v.

![Exemplo da aula: remover o vértice c separa o grafo em duas componentes.](imagens/articulacao-slide-84.png)

**Figura 10. Fonte: slide 84 do PDF [“09-Conectividade-Separabilidade - Kosaraju”](<Slides/09-Conectividade-Separabilidade - Kosaraju.pdf>).** A figura mostra o que testar: apague c e todas as arestas que tocam c. O lado esquerdo e o direito deixam de ter caminho entre si; logo c é articulação.

Uma aresta $e$ é **ponte** (ou aresta de corte) se removê-la aumenta o número de componentes. Pense em ruas: se uma única rua liga um bairro ao restante, ela é ponte; uma rota alternativa significa que aquela rua não é ponte.

![Exemplo da aula: a aresta b–e é uma ponte.](imagens/ponte-slide-87.png)

**Figura 11. Fonte: slide 87 do PDF [“09-Conectividade-Separabilidade - Kosaraju”](<Slides/09-Conectividade-Separabilidade - Kosaraju.pdf>).** Ao remover b–e, e fica isolado, então a aresta é ponte.

![A aresta a–c não é ponte porque a remoção preserva um caminho entre os vértices.](imagens/nao-ponte-slide-89.png)

**Figura 12. Fonte: slide 89 do mesmo PDF.** A–C é uma aresta do ciclo a–b–c–a. Se a–c for retirada, ainda existe o caminho alternativo a–b–c; logo, sua remoção não desconecta o grafo e ela não é ponte.

Uma articulação é um corte de **vértices** de tamanho um; uma ponte é um corte de **arestas** de tamanho um. Um conjunto de corte pode ter vários vértices ou arestas, então “corte” é uma noção mais geral. A notação $\delta(S)$ representa a fronteira de arestas de um conjunto S; $\delta(G)$ representa o grau mínimo do grafo. O argumento deixa claro qual significado está em uso.

![Grafo com ciclo ABC e uma folha D ligada por C, útil para diferenciar articulação de ponte.](imagens/articulacao-ponte-comparacao.svg)

Neste exemplo, podemos conferir cada remoção sem decorar a definição:

| O que removemos? | Componentes depois da remoção | Conclusão |
|---|---|---|
| Vértice C e suas arestas | {A,B} e {D} | C é articulação |
| Aresta C–D | {A,B,C} e {D} | C–D é ponte |
| Aresta A–B | {A,B,C,D} continua em uma componente: A–C–B e C–D | Não é ponte; há rota alternativa pelo ciclo |

Na última linha, depois de retirar A–B, ainda existe o caminho A–C–B; de C até D segue C–D. Uma aresta do ciclo não é ponte porque o outro lado do ciclo mantém a conexão.

### Encontrar articulações e pontes com DFS

Uma DFS permite decidir se a subárvore de um filho tem como voltar a um ancestral sem passar pelo vértice pai. Para cada vértice v, guarde:

- `disc[v]`: instante em que a DFS descobriu v;
- `low[v]`: menor instante de descoberta alcançável a partir da subárvore de v usando arestas da árvore DFS e, no máximo, uma aresta de retorno.

Para uma aresta de árvore v–w, em que w é filho de v:

- Se `low[w] >= disc[v]`, a subárvore de w não tem rota para um ancestral **estritamente acima** de v. Se v não é a raiz da DFS, v é articulação.
- Se `low[w] > disc[v]`, nem sequer há rota de retorno a v; a aresta v–w é ponte.

A diferença entre `>=` e `>` importa: se `low[w] == disc[v]`, a subárvore consegue voltar a v, então a aresta v–w não é ponte; porém, ao remover v, essa rota também desaparece, então v pode continuar sendo articulação.

A raiz da árvore DFS é caso especial: ela é articulação somente se tiver pelo menos dois filhos na árvore DFS. Se tiver um filho, remover a raiz deixa a única subárvore em uma componente só. Aplicando a DFS a todas as componentes, o tempo é $O(V+E)$.

```text
DFS(v):
    disc[v] = low[v] = relógio++
    filhos = 0
    para cada vizinho w de v:
        se w não foi descoberto:
            pai[w] = v; filhos++
            DFS(w)
            low[v] = min(low[v], low[w])
            se pai[v] existe e low[w] >= disc[v]: v é articulação
            se low[w] > disc[v]: a aresta (v,w) é ponte
        senão se w != pai[v]:
            low[v] = min(low[v], disc[w])
    se v é raiz e filhos > 1: v é articulação
```

O pseudocódigo considera grafo simples. Em multigrafos, é preciso ignorar apenas a aresta exata que levou ao pai, não todas as arestas paralelas entre v e pai[v].


## 6. Escolha do algoritmo

| Necessidade | Método | Observação |
|---|---|---|
| Alcançabilidade a partir de uma origem | BFS ou DFS | Ambos $O(V+E)$ com listas; seguem arcos no sentido indicado |
| Menos arestas em grafo não ponderado | BFS | Não usar DFS como garantia de menor caminho |
| Componentes conexas | BFS/DFS por componente | Grafo não direcionado |
| Alcançabilidade entre todos os pares | Fecho de Warshall | $O(V^3)$ tempo e $O(V^2)$ memória |
| Componentes fortemente conexas | Kosaraju | Dígrafo; duas passagens DFS e grafo transposto |
| Articulações e pontes | DFS com `disc` e `low` | $O(V+E)$ em listas de adjacência |
| Robustez por vértices/arestas | $\kappa(G)$ / $\lambda(G)$ | Tamanho do menor corte de cada tipo |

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
6. No dígrafo A→B, B→C, C→A, C→D, qual é o transposto? **Resposta:** B→A, C→B, A→C e D→C; cada arco troca origem e destino.
7. No exemplo de Kosaraju, quais CFCs são encontradas? **Resposta:** {A,B,C}, {D,E} e {F}. C alcança D, mas não há caminho de retorno de D a C.
8. Se há arcos A→B e B→C, mas não A→C, A alcança C? **Resposta:** sim, pelo caminho de comprimento 2; por isso o fecho marca T[A][C]=1.
9. No caminho A–B–C, quais são a articulação e as pontes? **Resposta:** B é articulação; AB e BC são pontes. No triângulo A–B–C–A não há pontes, pois cada aresta tem rota alternativa.

## Referências

- Cormen, Thomas H. et al. *Introduction to Algorithms*. 4th ed. MIT Press, 2022. Capítulos de busca em largura e profundidade.
- Sedgewick e Wayne, [Graph search](https://algs4.cs.princeton.edu/41graph/).
- [Slides 05–09](README.md#materiais-de-aula-encontrados).
