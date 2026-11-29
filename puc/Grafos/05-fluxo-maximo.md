# Fluxo máximo

> **Aulas identificadas no acervo:** Ford–Fulkerson (16); Edmonds–Karp e Dinic (17). A rede e os cálculos numéricos deste caderno são exemplos didáticos novos.

## 1. Rede de fluxo

Uma rede é um dígrafo com fonte s, sorvedouro t e capacidade não negativa $c(u,v)$ em cada arco. Um fluxo $f$ satisfaz:

1. **Capacidade:** $0\le f(u,v)\le c(u,v)$.
2. **Conservação:** para todo vértice interno v, fluxo que entra = fluxo que sai.

O valor do fluxo é o fluxo líquido que sai de s (equivalentemente, entra em t). Busca-se maximizá-lo. Aplicações: banda de rede, alocação, logística e capacidade de produção.

## 2. Rede residual e caminho aumentante

![Rede de fluxo didática com rótulos fluxo/capacidade em uma solução de valor cinco.](imagens/rede-fluxo.svg)

**Figura 1.** Cada rótulo mostra fluxo/capacidade. A conservação vale: em a entram e saem 3; em b entram e saem 2; em c entram 5 e saem 5. Na fonte saem 5 e no sorvedouro entram 5. Como os dois arcos que saem da fonte estão saturados, não há caminho aumentante a partir de s; o fluxo de valor 5 é máximo.

Essa figura é uma rede ilustrativa própria. O exemplo numérico a seguir usa outra rede para tornar visível como Ford–Fulkerson pode precisar de um caminho aumentante adicional.

O residual indica quanto fluxo ainda pode ser enviado. Para arco u→v, capacidade residual direta é $c(u,v)-f(u,v)$; também existe arco reverso v→u com residual $f(u,v)$, que permite desfazer parte de uma decisão anterior. Um **caminho aumentante** de s a t usa somente arcos de capacidade residual positiva. Aumente pelo gargalo, o menor residual no caminho.

## 3. Ford–Fulkerson

Comece com fluxo zero. Enquanto existir caminho aumentante, envie nele o gargalo e atualize a rede residual. Quando não houver caminho, o fluxo é máximo (teorema fluxo máximo/corte mínimo). Com capacidades inteiras e busca por caminho simples, termina; com capacidades irracionais, variantes de escolha podem não terminar. O tempo depende do valor do fluxo para implementação básica, tipicamente $O(E\cdot |f^*|)$ com capacidades inteiras e aumento unitário no pior caso, logo pseudo-polinomial.

### Exemplo calculado

Capacidades: s→a=3, s→b=2, a→b=1, a→t=2, b→t=3.

1. Caminho s→a→t tem gargalo min(3,2)=2; envie 2.
2. Caminho s→b→t tem gargalo min(2,3)=2; envie 2.
3. Caminho s→a→b→t ainda tem residual 1 em cada arco; envie 1.

Valor total 5. A capacidade total que sai de s também é 5, portanto nenhum fluxo pode exceder esse limite; o encontrado é máximo.

## 4. Edmonds–Karp

É Ford–Fulkerson escolhendo sempre um caminho aumentante com menor número de arestas por BFS na rede residual. A escolha torna a complexidade polinomial: $O(VE^2)$. Serve para qualquer capacidade não negativa; útil para redes pequenas/médias e demonstração conceitual. Cada atualização precisa manter corretamente os arcos reversos residuais.

## 5. Dinic

Dinic também usa BFS para formar níveis (distância em arestas a partir de s) e depois envia **fluxo bloqueador** por caminhos que avançam de nível em nível, até não haver mais caminho no grafo de níveis. Repete construção de níveis. Complexidade geral $O(V^2E)$; há limites melhores em classes específicas, mas não são necessários para a implementação introdutória. Em grafos esparsos costuma ser competitivo.

## 6. Corte mínimo e leitura do resultado

Um corte (S,T) particiona vértices com s∈S e t∈T. Sua capacidade soma capacidades originais dos arcos que saem de S para T. O teorema max-flow min-cut afirma que o valor máximo do fluxo é a menor capacidade de corte. Após terminar o algoritmo, os vértices alcançáveis de s na residual formam S de um corte mínimo.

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
