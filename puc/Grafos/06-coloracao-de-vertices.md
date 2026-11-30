# Coloração de vértices

> **Aula identificada no acervo:** coloração, algoritmo guloso e Welsh–Powell (22). Definições e exemplos são complementação didática; consulte o PDF para exemplos e nomenclaturas exatos da aula.

## 1. Definição e motivação

Uma coloração própria de vértices atribui cores aos vértices de modo que extremidades de toda aresta tenham cores diferentes. O **número cromático** $\chi(G)$ é o menor número de cores em uma coloração própria. Aplicações incluem alocação de horários, registradores de compilador e atribuição de canais sujeitos a interferência.

Modele cada tarefa como vértice e conflito como aresta; tarefas adjacentes não podem ocupar o mesmo horário. O modelo não decide sozinho restrições adicionais como duração e salas: elas exigem formulação mais rica.

Por exemplo, se duas provas têm alunos em comum, ligue os vértices dessas provas por uma aresta. Cores iguais podem representar o mesmo horário: provas sem aresta entre si podem ocorrer juntas. Se A conflita com B, elas precisam de horários diferentes. A meta matemática é usar o menor número possível de cores, mas uma regra rápida nem sempre encontra esse mínimo.

## 2. Guloso

![Coloração própria de um grafo: extremidades de cada aresta têm cores distintas.](imagens/coloracao-gulosa.svg)

**Figura 1.** A imagem mostra uma coloração válida com duas cores. Na ordem A,B,C,D,E, o guloso dá azul a A, laranja a B; C não pode usar azul, pois é adjacente a A, e recebe laranja. D pode usar azul, pois seus vizinhos B e C são laranja; E recebe laranja, pois é adjacente a D. Confira cada aresta: suas extremidades têm cores diferentes.

Em uma ordem escolhida, atribua a cada vértice a menor cor positiva ainda não usada por seus vizinhos já coloridos.

```text
para v na ordem escolhida:
    proibidas = cores dos vizinhos já coloridos
    atribua a menor cor positiva fora de proibidas
```

O resultado é sempre uma coloração própria, mas não necessariamente usa o mínimo de cores. Com listas de adjacência e marcação eficiente das cores proibidas, tempo usual $O(V+E)$ por coloração (ou custo adicional dependente do máximo grau/cores).

Para entender a regra, pense em cada cor como um horário já reservado. Ao chegar a um vértice, olhe apenas para os vizinhos que já receberam cor e risque os horários deles. Escolha o primeiro horário que sobrou. Vizinhos ainda sem cor não influenciam essa decisão; quando forem processados, eles é que terão de respeitar a cor atual.

### Exemplo

No caminho A–B–C–D, ordem A,B,C,D produz cores 1,2,1,2. Uma ordem diferente ainda usa no máximo duas neste caso. No ciclo ímpar C₅, guloso pode usar 3 cores, embora em certas ordens consiga a coloração mínima 3; um ciclo par precisa de 2.

No grafo da figura, seguindo a ordem A,B,C,D,E:

| Vértice processado | Cores já usadas nos vizinhos anteriores | Cor escolhida |
|---|---|---|
| A | nenhuma | 1 (azul) |
| B | 1 (vizinho A) | 2 (laranja) |
| C | 1 (vizinho A) | 2 (laranja) |
| D | 2 (vizinhos B e C) | 1 (azul) |
| E | 1 (vizinho D) | 2 (laranja) |

O método é seguro: quando um vértice é pintado, a cor escolhida é diferente da cor de todo vizinho já pintado. Mais tarde, cada vizinho restante seguirá a mesma regra. Isso garante que nenhuma aresta termine com as duas pontas da mesma cor. O que não fica garantido é que a quantidade de cores seja a menor possível.

Para qualquer grafo, o guloso usa no máximo $\Delta+1$, onde $\Delta$ é grau máximo: ao colorir um vértice há no máximo Δ cores presentes em seus vizinhos, então uma entre Δ+1 está livre.

## 3. Welsh–Powell

Heurística gulosa que ordena vértices por grau decrescente e depois aplica as cores sucessivamente: para uma cor, percorre a lista e pinta cada vértice que não é adjacente a nenhum já pintado com aquela cor; então inicia outra cor para os restantes. Empates de grau podem ser resolvidos arbitrariamente e alterar o resultado. Ela busca uma boa coloração, mas não garante $\chi(G)$.

Em palavras: primeiro tente colorir os vértices mais “conflituosos”, os que têm mais vizinhos. Para a cor atual, percorra a lista e aproveite todos os vértices que não brigam com os que já receberam essa cor. Depois repita com outra cor para os que ficaram de fora. A ordem por grau é uma estratégia para reduzir conflitos, não uma prova de ótimo.

Exemplo no caminho A–B–C–D: graus B=C=2, A=D=1. Com ordem B,C,A,D, cor 1 em B e D; cor 2 em C e A. Resultado próprio com duas cores.

Passo a passo: a lista inicial é B,C,A,D (os dois vértices de maior grau primeiro). Na primeira passada, pinte B com a cor 1. C não pode receber 1, pois é vizinho de B; A também não pode, pois é vizinho de B. D não é vizinho de B e recebe 1. Na segunda passada, C recebe a cor 2; A não é vizinho de C, então também recebe 2. Terminamos com duas cores e todas as arestas ligando cores diferentes.

## 4. Limites e aplicações

- Clique de tamanho r exige ao menos r cores: $\omega(G)\le\chi(G)$.
- Guloso dá limite superior $\chi(G)\le\Delta+1$.
- Para grafo planar, o teorema das quatro cores garante $\chi(G)\le4$; isso é resultado mais forte e específico.
- Minimizar a coloração é NP-difícil em geral, razão para heurísticas práticas.

Uma situação importante: se o grafo tem uma aresta, são necessárias pelo menos duas cores. Em árvores e em qualquer grafo bipartido com ao menos uma aresta, duas cores bastam. Para outros grafos, uma clique de r vértices força r cores; já o limite $\Delta+1$ diz que o guloso sempre consegue terminar com no máximo grau máximo mais um. Limites ajudam a conferir respostas: se ambos coincidem, descobrimos o número cromático sem testar todas as colorações.

Na coloração de mapas, estados/regiões tornam-se vértices e fronteiras compartilhadas tornam-se arestas do grafo dual. A apostila de [planaridade](07-planaridade-em-grafos.md) aborda essa relação e imagens correspondentes.

## 5. Exercícios

1. Qual é a coloração mínima de uma árvore com pelo menos duas folhas? **Resposta:** duas, pois árvore é bipartida e tem pelo menos uma aresta.
2. O guloso em ordem arbitrária sempre é ótimo? **Resposta:** não; apenas garante uma coloração válida.
3. Uma clique K₅ precisa de quantas cores? **Resposta:** cinco, pois todo par é adjacente.

## Referências

- Sedgewick e Wayne, [Graph coloring](https://algs4.cs.princeton.edu/41graph/).
- Diestel, *Graph Theory*, [site do autor](https://diestel-graph-theory.com/).
- [Slides 22 — coloração](README.md#materiais-de-aula-encontrados).
