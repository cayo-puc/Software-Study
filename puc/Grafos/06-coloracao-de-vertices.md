# Coloração de vértices

> **Aula identificada no acervo:** coloração, algoritmo guloso e Welsh–Powell (22). Definições e exemplos são complementação didática; consulte o PDF para exemplos e nomenclaturas exatos da aula.

## 1. Definição e motivação

Uma coloração própria de vértices atribui cores aos vértices de modo que extremidades de toda aresta tenham cores diferentes. O **número cromático** \(\chi(G)\) é o menor número de cores em uma coloração própria. Aplicações incluem alocação de horários, registradores de compilador e atribuição de canais sujeitos a interferência.

Modele cada tarefa como vértice e conflito como aresta; tarefas adjacentes não podem ocupar o mesmo horário. O modelo não decide sozinho restrições adicionais como duração e salas: elas exigem formulação mais rica.

## 2. Guloso

![Coloração própria de um grafo: extremidades de cada aresta têm cores distintas.](imagens/coloracao-gulosa.svg)

**Figura 1.** A imagem mostra uma coloração válida com duas cores. Na ordem A,B,C,D,E, o guloso dá azul a A, laranja a B; C não pode usar azul, pois é adjacente a A, e recebe laranja. D pode usar azul, pois seus vizinhos B e C são laranja; E recebe laranja, pois é adjacente a D. Confira cada aresta: suas extremidades têm cores diferentes.

Em uma ordem escolhida, atribua a cada vértice a menor cor positiva ainda não usada por seus vizinhos já coloridos.

```text
para v na ordem escolhida:
    proibidas = cores dos vizinhos já coloridos
    atribua a menor cor positiva fora de proibidas
```

O resultado é sempre uma coloração própria, mas não necessariamente usa o mínimo de cores. Com listas de adjacência e marcação eficiente das cores proibidas, tempo usual \(O(V+E)\) por coloração (ou custo adicional dependente do máximo grau/cores).

### Exemplo

No caminho A–B–C–D, ordem A,B,C,D produz cores 1,2,1,2. Uma ordem diferente ainda usa no máximo duas neste caso. No ciclo ímpar C₅, guloso pode usar 3 cores, embora em certas ordens consiga a coloração mínima 3; um ciclo par precisa de 2.

Para qualquer grafo, o guloso usa no máximo \(\Delta+1\), onde \(\Delta\) é grau máximo: ao colorir um vértice há no máximo Δ cores presentes em seus vizinhos, então uma entre Δ+1 está livre.

## 3. Welsh–Powell

Heurística gulosa que ordena vértices por grau decrescente e depois aplica as cores sucessivamente: para uma cor, percorre a lista e pinta cada vértice que não é adjacente a nenhum já pintado com aquela cor; então inicia outra cor para os restantes. Empates de grau podem ser resolvidos arbitrariamente e alterar o resultado. Ela busca uma boa coloração, mas não garante \(\chi(G)\).

Exemplo no caminho A–B–C–D: graus B=C=2, A=D=1. Com ordem B,C,A,D, cor 1 em B e D; cor 2 em C e A. Resultado próprio com duas cores.

## 4. Limites e aplicações

- Clique de tamanho r exige ao menos r cores: \(\omega(G)\le\chi(G)\).
- Guloso dá limite superior \(\chi(G)\le\Delta+1\).
- Para grafo planar, o teorema das quatro cores garante \(\chi(G)\le4\); isso é resultado mais forte e específico.
- Minimizar a coloração é NP-difícil em geral, razão para heurísticas práticas.

Na coloração de mapas, estados/regiões tornam-se vértices e fronteiras compartilhadas tornam-se arestas do grafo dual. A apostila de [planaridade](Planaridade/PlanaridadeEmGrafos.md) aborda essa relação e imagens correspondentes.

## 5. Exercícios

1. Qual é a coloração mínima de uma árvore com pelo menos duas folhas? **Resposta:** duas, pois árvore é bipartida e tem pelo menos uma aresta.
2. O guloso em ordem arbitrária sempre é ótimo? **Resposta:** não; apenas garante uma coloração válida.
3. Uma clique K₅ precisa de quantas cores? **Resposta:** cinco, pois todo par é adjacente.

## Referências

- Sedgewick e Wayne, [Graph coloring](https://algs4.cs.princeton.edu/41graph/).
- Diestel, *Graph Theory*, [site do autor](https://diestel-graph-theory.com/).
- [Slides 22 — coloração](README.md#materiais-de-aula-encontrados).
