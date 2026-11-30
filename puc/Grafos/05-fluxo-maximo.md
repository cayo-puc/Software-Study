# Fluxo máximo

> **Aulas identificadas no acervo:** Ford–Fulkerson (16); Edmonds–Karp e Dinic (17). A rede e os cálculos numéricos deste caderno são exemplos didáticos novos.

## 1. Rede de fluxo

Uma rede é um dígrafo com fonte s, sorvedouro t e capacidade não negativa $c(u,v)$ em cada arco. Um fluxo $f$ satisfaz:

1. **Capacidade:** $0\le f(u,v)\le c(u,v)$.
2. **Conservação:** para todo vértice interno v, fluxo que entra = fluxo que sai.

O valor do fluxo é o fluxo líquido que sai de s (equivalentemente, entra em t). Busca-se maximizá-lo. Aplicações: banda de rede, alocação, logística e capacidade de produção.

Uma forma simples de imaginar a rede é como um conjunto de canos: a **capacidade** é o máximo que cabe por unidade de tempo e o **fluxo** é o que está passando agora. Um cano pode ter capacidade 10 e estar levando apenas 4. Em qualquer ponto intermediário, o que chega precisa sair: a água não desaparece nem se acumula ali. Só a fonte produz fluxo e só o sorvedouro o recebe.

## 2. Rede residual e caminho aumentante

![Rede de fluxo didática com rótulos fluxo/capacidade em uma solução de valor cinco.](imagens/rede-fluxo.svg)

**Figura 1.** Cada rótulo mostra fluxo/capacidade. A conservação vale: em a entram e saem 3; em b entram e saem 2; em c entram 5 e saem 5. Na fonte saem 5 e no sorvedouro entram 5. Como os dois arcos que saem da fonte estão saturados, não há caminho aumentante a partir de s; o fluxo de valor 5 é máximo.

Essa figura é uma rede ilustrativa própria. O exemplo numérico a seguir usa outra rede para tornar visível como Ford–Fulkerson pode precisar de um caminho aumentante adicional.

O residual indica quanto fluxo ainda pode ser enviado. Para arco u→v, capacidade residual direta é $c(u,v)-f(u,v)$; também existe arco reverso v→u com residual $f(u,v)$, que permite desfazer parte de uma decisão anterior. Um **caminho aumentante** de s a t usa somente arcos de capacidade residual positiva. Aumente pelo gargalo, o menor residual no caminho.

**Exemplo de arco reverso:** se já enviamos 2 unidades de A para B, o residual guarda também a possibilidade de voltar de B para A em até 2 unidades. Usar esse retorno não cria capacidade no problema original; significa cancelar parte da escolha anterior para abrir espaço a uma rota melhor. Ao alterar um caminho, subtraia o valor enviado nos arcos reversos e some nos arcos diretos.

## 3. Ford–Fulkerson

Comece com fluxo zero. Enquanto existir caminho aumentante, envie nele o gargalo e atualize a rede residual. Quando não houver caminho, o fluxo é máximo (teorema fluxo máximo/corte mínimo). Com capacidades inteiras e busca por caminho simples, termina; com capacidades irracionais, variantes de escolha podem não terminar. O tempo depende do valor do fluxo para implementação básica, tipicamente $O(E\cdot |f^*|)$ com capacidades inteiras e aumento unitário no pior caso, logo pseudo-polinomial.

### Exemplo calculado

Capacidades: s→a=3, s→b=2, a→b=1, a→t=2, b→t=3.

| Rodada | Caminho encontrado | Residual no caminho | Gargalo enviado | O que mudou |
|---|---|---|---:|---|
| 1 | s→a→t | 3, 2 | 2 | Envia 2 por a→t; restam 1 em s→a e 0 em a→t |
| 2 | s→b→t | 2, 3 | 2 | Envia 2 por s→b; restam 0 em s→b e 1 em b→t |
| 3 | s→a→b→t | 1, 1, 1 | 1 | Usa a capacidade restante de s→a, a→b e b→t |

Depois das três rodadas, s envia 3 para a e 2 para b; a envia 2 para t e 1 para b; b envia 3 para t. Assim, em a entram 3 e saem 3; em b entram 2+1 e saem 3. A fonte envia $3+2=5$ e o destino recebe $2+3=5$.

Valor total 5. A capacidade total que sai de s também é 5, portanto nenhum fluxo pode exceder esse limite; o encontrado é máximo.

## 4. Edmonds–Karp

É Ford–Fulkerson escolhendo sempre um caminho aumentante com menor número de arestas por BFS na rede residual. A escolha torna a complexidade polinomial: $O(VE^2)$. Serve para qualquer capacidade não negativa; útil para redes pequenas/médias e demonstração conceitual. Cada atualização precisa manter corretamente os arcos reversos residuais.

**Como a BFS escolhe:** começa em s, visita primeiro os vértices a uma aresta de distância, depois os a duas, e assim por diante. A primeira vez que t é alcançado, o caminho reconstruído tem o menor número de arcos residuais. “Mais curto” aqui significa menos arestas, não menor soma de capacidades.

## 5. Dinic

Dinic também usa BFS para formar níveis (distância em arestas a partir de s) e depois envia **fluxo bloqueador** por caminhos que avançam de nível em nível, até não haver mais caminho no grafo de níveis. Repete construção de níveis. Complexidade geral $O(V^2E)$; há limites melhores em classes específicas, mas não são necessários para a implementação introdutória. Em grafos esparsos costuma ser competitivo.

No exemplo anterior, a primeira BFS forma os níveis: s fica no nível 0; a e b, no nível 1; t, no nível 2. O grafo de níveis só permite avançar para o próximo nível. Dinic consegue enviar 2 por s→a→t e 2 por s→b→t na mesma fase; nenhum outro caminho desse grafo de níveis pode levar mais fluxo porque s→b fica saturado. Ao refazer a BFS na residual, aparece o caminho mais longo s→a→b→t, que ainda leva 1. O total chega a 5. O termo **bloqueador** quer dizer que, depois de procurar todos os caminhos admissíveis naquela fase, não resta caminho s–t usando somente os níveis atuais; não significa necessariamente que o fluxo global já seja máximo.

## 6. Corte mínimo e leitura do resultado

Um corte (S,T) particiona vértices com s∈S e t∈T. Sua capacidade soma capacidades originais dos arcos que saem de S para T. O teorema max-flow min-cut afirma que o valor máximo do fluxo é a menor capacidade de corte. Após terminar o algoritmo, os vértices alcançáveis de s na residual formam S de um corte mínimo.

**Conferência no exemplo:** separamos $S=\{s\}$ e $T=\{a,b,t\}$. Os arcos que cruzam da fonte para o outro lado são s→a (capacidade 3) e s→b (capacidade 2); a capacidade do corte é 5. Nenhum fluxo pode atravessar esse corte com mais de 5 unidades. Como já construímos fluxo 5, temos uma prova curta de que não há solução melhor.

## 7. Erros comuns

- Ignorar arcos reversos: pode impedir a correção de uma escolha anterior.
- Somar fluxos que entram em s ou saem de t sem usar fluxo líquido.
- Violar conservação em vértices intermediários.
- Confundir capacidade com fluxo atualmente enviado.
- Alegar complexidade de Ford–Fulkerson independente dos valores de capacidade.

## 8. Exercícios

1. Em um caminho aumentante, qual quantidade deve ser enviada? **Resposta:** mínimo residual ao longo dele, o gargalo.
2. Para que servem as arestas reversas residuais? **Resposta:** permitir reduzir fluxo enviado anteriormente e redirecioná-lo.
3. Edmonds–Karp difere de Ford–Fulkerson na escolha do quê? **Resposta:** usa BFS para escolher caminho aumentante com menos arestas.

## Referências

- Cormen et al., *Introduction to Algorithms*, capítulo de fluxo máximo.
- Ahuja, Ravindra K.; Magnanti, Thomas L.; Orlin, James B. *Network Flows: Theory, Algorithms, and Applications*. Prentice Hall, 1993.
- [Slides 16–17](README.md#materiais-de-aula-encontrados).
