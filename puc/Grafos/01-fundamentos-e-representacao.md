# Fundamentos e representação de grafos

> **Escopo da aula identificado nos materiais:** introdução, conceitos fundamentais, representação, isomorfismo e subgrafo (slides 01–04). As explicações, provas breves e exemplos abaixo são complementação didática; consulte os PDFs para a notação e exemplos específicos usados em aula.
>
> **Notas pessoais integradas:** incluí as definições de bipartido/bipartido completo, grafo complementar, grafo regular, laços e arestas paralelas, além da convenção da matriz de incidência direcionada ($-1$ na origem, $+1$ no destino), que aparecem nas fotos do caderno.

## 1. Por que estudar grafos?

Um grafo modela entidades e relações. Em uma rede social, pessoas são vértices e relações são arestas; em dependências de compilação, tarefas são vértices e uma aresta indica precedência. A abstração separa a estrutura das entidades concretas: o mesmo algoritmo pode operar sobre cidades, serviços ou módulos de software.

Historicamente, a disciplina costuma ser introduzida pelo problema das pontes de Königsberg, estudado por Leonhard Euler em 1736. A observação decisiva foi representar regiões por pontos e pontes por linhas, perguntando se cada ponte poderia ser atravessada uma vez. O problema motivou o estudo de percursos e graus. **Complementação histórica** baseada em [Biggs, Lloyd e Wilson, *Graph Theory 1736–1936*](#referências).

## 2. Definição e vocabulário

![Grafo simples não direcionado usado nos exemplos: cada linha é uma aresta entre dois vértices nomeados.](imagens/grafo-exemplo.svg)

**Figura 1.** Grafo de quatro vértices e quatro arestas. A imagem mostra a estrutura abstrata: comprimentos e posição não carregam significado. Por exemplo, A e D não são adjacentes; a adjacência é determinada pelo conjunto de arestas, não pela proximidade visual.

Um **grafo não direcionado** é um par $G=(V,E)$, onde $V$ é um conjunto finito de vértices e $E$ é um conjunto de pares não ordenados de vértices. Um **grafo direcionado** usa pares ordenados, chamados arcos. A ordem dos elementos de um par não direcionado não importa; no arco $(u,v)$, importa.

- **Ordem:** $|V|=n$, quantidade de vértices.
- **Tamanho:** $|E|=m$, quantidade de arestas/arcos.
- **Adjacência:** dois vértices são adjacentes quando uma aresta os liga.
- **Incidência:** uma aresta incide em cada extremidade.
- **Laço:** aresta que liga um vértice a ele mesmo.
- **Arestas paralelas:** arestas distintas entre o mesmo par de vértices.
- **Simples:** sem laços nem arestas paralelas.
- **Multigrafo:** permite arestas paralelas; convenções sobre laços variam por texto.
- **Ponderado:** arestas/arcos carregam valores, por exemplo custo, distância ou latência.

Em um grafo simples não direcionado, $E\subseteq\{\{u,v\}:u,v\in V,u\ne v\}$. Portanto, há no máximo $n(n-1)/2$ arestas. O termo “grafo” sem qualificador pode ter convenções diferentes; declare o modelo usado.

### Exemplo 1 — modelo de entregas

Considere centros $V=\{A,B,C,D\}$ e estradas bidirecionais $E=\{\{A,B\},\{A,C\},\{B,C\},\{C,D\}\}$. Então $n=4$, $m=4$. Se o tempo de viagem entre A e B for 12 minutos, associe peso 12 àquela aresta. Se a rua só permitir tráfego A→B, modele um arco direcionado, não uma aresta bidirecional.

### Grafos simples, laços e arestas paralelas

![Um laço em u e duas arestas distintas ligando u a v.](imagens/laco-arestas-paralelas.svg)

Um **laço** começa e termina no mesmo vértice. **Arestas paralelas** são conexões distintas com as mesmas extremidades. Um grafo simples proíbe os dois; um multigrafo pode permiti-los. Pense em duas cidades ligadas por duas estradas diferentes: se a identidade da estrada importa, uma única aresta não representa toda a informação.

Em grafo não direcionado, o laço contribui 2 para o grau: ao percorrer a aresta, ela toca o vértice nas duas pontas. Arestas paralelas contam cada uma uma vez em cada extremidade. Em dígrafo, o laço contribui 1 para o grau de entrada e 1 para o de saída. Essas convenções mantêm as fórmulas de soma dos graus consistentes.

### Grafos bipartidos

Um grafo é **bipartido** se seus vértices podem ser separados em dois conjuntos disjuntos $A$ e $B$ de modo que toda aresta tenha uma ponta em A e outra em B. Não há aresta dentro de A nem dentro de B. Uma maneira intuitiva de testar é tentar pintar os vértices com duas cores alternadas ao atravessar cada aresta; se uma contradição surgir, o grafo não é bipartido.

![Grafo bipartido completo K₂,₃: cada vértice da parte A liga a todos os da parte B.](imagens/bipartido-k23.svg)

No desenho, $A=\{a_1,a_2\}$ e $B=\{b_1,b_2,b_3\}$. O **bipartido completo** $K_{m,n}$ contém todas as conexões possíveis entre as duas partes: tem $m+n$ vértices e $mn$ arestas. Portanto, $K_{2,3}$ tem 5 vértices e $2\cdot3=6$ arestas. “Completo” aqui não significa que haja arestas dentro de cada parte.

### Grafo complementar

![Um grafo e seu complemento, com as arestas ausentes em G destacadas no painel da direita.](imagens/grafo-complementar.svg)

O **complemento** $\overline{G}$ de um grafo simples G tem os mesmos vértices; dois vértices diferentes são adjacentes em $\overline{G}$ exatamente quando não eram adjacentes em G. Para cada par de vértices distintos, uma aresta aparece em exatamente um dos dois grafos. Logo, se G tem n vértices, $|E(G)|+|E(\overline G)|=n(n-1)/2$. Isso é diferente de bipartido completo: são conceitos separados.

No desenho, as linhas sólidas azuis do painel G são as arestas existentes. As tracejadas vermelhas mostram pares ausentes; no painel à direita, esses pares tornam-se as arestas sólidas do complemento.

## 3. Grau

Em grafo não direcionado, o grau $d(v)$ é o número de extremidades de aresta incidentes em $v$; portanto, um laço conta duas vezes. Em dígrafo, $d^-(v)$ é o grau de entrada e $d^+(v)$, o de saída.

**Lema do aperto de mãos:**
$$
\sum_{v\in V} d(v)=2m.
$$
Cada aresta não direcionada contribui uma unidade em cada extremidade. Um laço contribui duas unidades no mesmo vértice. Consequência: a quantidade de vértices de grau ímpar é par.

Para dígrafos, cada arco sai de um vértice e entra em outro, então $\sum_v d^+(v)=\sum_v d^-(v)=m$.

Na lista direcionada $A\to B$, $A\to C$, $B\to C$, A tem saída 2 e entrada 0; B tem saída 1 e entrada 1; C tem saída 0 e entrada 2. O grau total de um vértice direcionado é, quando esse termo é usado, $d^+(v)+d^-(v)$.

No exemplo anterior, os graus são $d(A)=2,d(B)=2,d(C)=3,d(D)=1$. A soma é 8, que coincide com $2m=8$. Há dois graus ímpares.

Um grafo é **regular de grau r** se cada vértice tem grau r. No grafo completo $K_n$, cada vértice se conecta aos outros $n-1$, então ele é $(n-1)$-regular e tem $n(n-1)/2$ arestas. Essa conta também vem do aperto de mãos: $nr=2m$.

Por exemplo, o ciclo $C_4$ é regular de grau 2. O grafo completo $K_4$ é regular de grau 3, pois cada vértice liga-se aos outros três. Portanto, ser regular não significa ser completo.

## 4. Representações computacionais

Usaremos a ordem de vértices $(A,B,C,D)$ no exemplo.

### Lista de arestas

`(A,B), (A,C), (B,C), (C,D)`

É compacta para percorrer ou armazenar cada aresta uma vez: espaço $O(n+m)$ incluindo vértices isolados. Para perguntar se uma aresta específica existe, uma busca simples pode custar $O(m)$.

### Lista de adjacência

```text
A: B, C
B: A, C
C: A, B, D
D: C
```

Cada vértice aponta para seus vizinhos. Espaço $O(n+m)$ em grafo não direcionado (cada aresta aparece nas duas listas); adequada para grafos esparsos e buscas. Teste de adjacência é proporcional ao grau do vértice, salvo estruturas auxiliares.

Em um dígrafo, a lista de A registra seus **sucessores** (arcos que saem de A). Para A→B, A→C e B→C:

```text
Sucessores:
A: B, C
B: C
C: —

Predecessores:
A: —
B: A
C: A, B
```

Sucessor é o destino alcançado seguindo um arco para a frente; predecessor é o vértice de onde um arco chega. A lista de predecessores pode ser construída percorrendo os arcos e registrando a origem no destino.

### Matriz de adjacência

| Vértice | A | B | C | D |
|---|---:|---:|---:|---:|
| **A** | 0 | 1 | 1 | 0 |
| **B** | 1 | 0 | 1 | 0 |
| **C** | 1 | 1 | 0 | 1 |
| **D** | 0 | 0 | 1 | 0 |

Linha $i$, coluna $j$ contém 1 quando existe aresta entre os vértices correspondentes, e 0 caso contrário. Por exemplo, a célula (C,D) vale 1 e (A,D) vale 0. Para grafo não direcionado simples a matriz é simétrica e diagonal zero. Espaço $O(n^2)$, consulta de adjacência $O(1)$; pode desperdiçar espaço em redes esparsas. Em multigrafo, uma célula fora da diagonal pode guardar a quantidade de arestas paralelas. Laços ficam na diagonal; há convenções que guardam 1 por laço e outras que guardam 2 para que a soma da linha corresponda ao grau. Declare qual usa.

### Matriz de incidência

![Slide do professor que apresenta a dimensão da matriz de incidência em um dígrafo.](imagens/representacao-slide-03.png)

**Figura 2. Fonte: página 3 do PDF [“03-Representação de grafo”](<Slides/03-Representação de grafo.pdf>).** A ideia principal do slide é a dimensão: uma linha por vértice e uma coluna por aresta. A tabela abaixo mostra o que se coloca nessas células.

Linhas são vértices, colunas são arestas. Com colunas $e_1=AB,e_2=AC,e_3=BC,e_4=CD$:

| Vértice | e₁ = AB | e₂ = AC | e₃ = BC | e₄ = CD |
|---|---:|---:|---:|---:|
| **A** | 1 | 1 | 0 | 0 |
| **B** | 1 | 0 | 1 | 0 |
| **C** | 0 | 1 | 1 | 1 |
| **D** | 0 | 0 | 0 | 1 |

Cada coluna tem dois 1s para uma aresta simples não direcionada. Em multigrafo, cada aresta paralela recebe sua própria coluna. Um laço é incidente duas vezes ao mesmo vértice e, na convenção compatível com grau, sua coluna tem 2 nessa linha. Uma convenção para dígrafos usa −1 na origem e +1 no destino; declare qual convenção adota. A representação enfatiza quais vértices participam de cada aresta.

### Matrizes para um grafo direcionado

Considere os arcos $A\to B$, $A\to C$ e $B\to C$. Na matriz de adjacência, linha indica **origem** e coluna indica **destino**:

| Origem \ Destino | A | B | C |
|---|---:|---:|---:|
| **A** | 0 | 1 | 1 |
| **B** | 0 | 0 | 1 |
| **C** | 0 | 0 | 0 |

Assim, a linha A contém dois 1s porque saem dois arcos de A; a coluna C tem dois 1s porque chegam dois arcos a C. A matriz não é simétrica: A→B existe, mas B→A não.

Para a incidência direcionada, nomeie $e_1=A\to B$, $e_2=B\to C$, $e_3=A\to C$. Usando −1 na origem e +1 no destino:

| Vértice | $e_1$ A→B | $e_2$ B→C | $e_3$ A→C |
|---|---:|---:|---:|
| **A** | −1 | 0 | −1 |
| **B** | +1 | −1 | 0 |
| **C** | 0 | +1 | +1 |

Cada coluna representa exatamente um arco e soma zero: há uma origem (−1) e um destino (+1). Se uma fonte define a convenção inversa, os sinais mudam, mas a informação continua equivalente.

### Conferência cruzada das representações

Para o grafo desenhado acima, a lista de adjacência de A é B,C; a linha A da matriz de adjacência tem 1 apenas nas colunas B,C; na matriz de incidência, a linha A tem 1 nas colunas das arestas AB e AC. Cada formato codifica as mesmas quatro arestas, apenas organiza a informação de maneira diferente. O vértice D tem grau 1: aparece uma vez na lista de vizinhos e sua linha na matriz de adjacência contém um único 1.

| Operação | Lista de adjacência | Matriz de adjacência |
|---|---|---|
| Percorrer vizinhos de v | $O(d(v))$ | $O(V)$ para varrer linha |
| Consultar se u–v existe | até $O(d(u))$ | $O(1)$ |
| Inserir aresta não direcionada | amortizado $O(1)$ por extremo | $O(1)$ em duas células |
| Memória em rede esparsa | proporcional a V+E | proporcional a V² |

Em um dígrafo, a linha u da matriz registra arcos que **saem** de u e a coluna v registra arcos que **entram** em v. A matriz deixa de ser necessariamente simétrica. Em grafo com arestas paralelas, armazenar apenas 0/1 perde a multiplicidade; use contagem ou estrutura de multigrafo.

| Representação | Espaço | Consulta de adjacência | Uso típico |
|---|---:|---:|---|
| Lista de arestas | $O(n+m)$ | até $O(m)$ | leitura e varredura das arestas |
| Lista de adjacência | $O(n+m)$ | até $O(d(v))$ | grafos esparsos e buscas |
| Matriz de adjacência | $O(n^2)$ | $O(1)$ | grafos densos e consulta frequente |
| Matriz de incidência | $O(nm)$ | não é sua operação mais direta | análise algébrica de arestas |

## 5. Subgrafos e isomorfismo

$H=(V_H,E_H)$ é subgrafo de $G=(V,E)$ se $V_H\subseteq V$ e $E_H\subseteq E$, com as extremidades de cada aresta em $V_H$. **Subgrafo induzido** por $S\subseteq V$ inclui todas as arestas de G cujas duas extremidades pertencem a S. Remover apenas vértices e suas arestas incidentes produz esse subgrafo induzido.

Do exemplo, S={A,B,C} induz o triângulo ABC. Se retirarmos também a aresta BC, obtemos um subgrafo não induzido em S.

Grafos $G$ e $H$ são **isomorfos** se existe bijeção $\varphi:V(G)\to V(H)$ que preserva adjacência: $\{u,v\}\in E(G)\iff\{\varphi(u),\varphi(v)\}\in E(H)$. Os nomes e o desenho podem mudar; a estrutura permanece. Em dígrafos, a direção também deve ser preservada; em grafos ponderados, os pesos conforme a definição de isomorfismo usada também.

![Dois desenhos rotulados diferentes que representam o mesmo caminho de quatro vértices.](imagens/isomorfismo.svg)

No desenho, use o mapeamento $A\mapsto x$, $B\mapsto z$, $C\mapsto y$, $D\mapsto w$. As arestas AB, BC, CD vão, respectivamente, para xz, zy, yw, que são exatamente as arestas de H. Os nomes e a posição mudaram, mas todos os pares ligados e não ligados foram preservados; por isso os grafos são isomorfos.

Grau, número de vértices/arestas, quantidade de componentes e multiconjunto de graus são invariantes úteis para **descartar** isomorfismo. Coincidirem não prova isomorfismo; é necessário exibir um mapeamento que preserve todas as arestas e não arestas.

## 6. Exercícios

1. Um grafo simples não direcionado tem 7 vértices. Qual é o máximo de arestas? **Resposta:** $7\cdot6/2=21$.
2. Os graus são 1, 2, 2, 3, 4. Quantas arestas existem? **Resposta:** soma 12, então $m=6$.
3. Para uma rede com 1000 vértices e 1200 arestas, escolha matriz ou lista de adjacência para BFS. **Resposta:** lista, usualmente mais econômica: $O(n+m)$ contra $O(n^2)$.
4. O ciclo de quatro vértices é bipartido? E o triângulo? **Resposta:** o ciclo par é bipartido, alternando as duas partes ao redor do ciclo; o triângulo não, porque ao alternar cores a última aresta ligaria vértices da mesma parte.
5. Um grafo simples com quatro vértices tem três arestas. Quantas tem seu complemento? **Resposta:** há $4\cdot3/2=6$ pares possíveis; faltam $6-3=3$ arestas.
6. Na matriz direcionada do exemplo, quantos arcos saem de A e quantos chegam em C? **Resposta:** dois saem de A (linha A) e dois chegam em C (coluna C).

## Referências

- Diestel, Reinhard. *Graph Theory*. 5th ed. Springer, 2017. [Página do autor e versão eletrônica](https://diestel-graph-theory.com/).
- Sedgewick, Robert; Wayne, Kevin. *Algorithms*, 4th ed., seção Graphs. [Princeton Algorithms](https://algs4.cs.princeton.edu/40graphs/).
- Materiais primários da disciplina: [slides 01–04](README.md#materiais-de-aula-encontrados).
