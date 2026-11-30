# Fluxo máximo

> **Aulas no acervo:** Ford–Fulkerson (16); Edmonds–Karp e Dinic (17). Os exemplos numéricos e os diagramas passo a passo abaixo foram feitos para explicar as ideias; não são transcrições dos slides.

## 1. O que o problema pergunta?

Imagine uma rede de canos, estradas ou conexões de dados. Há um ponto de partida, chamado **fonte** $s$, e um ponto de chegada, chamado **sorvedouro** $t$. Cada seta representa uma ligação que só aceita uma quantidade limitada.

- **Capacidade** é o limite da ligação: quanto, no máximo, pode passar.
- **Fluxo** é o que está passando agora. Pode ser menor do que a capacidade.
- **Valor do fluxo** é a quantidade total que sai da fonte e chega ao sorvedouro.

Por exemplo, uma ligação de capacidade 10 pode estar transportando fluxo 4. Não confundimos “cabe até 10” com “estão passando 10”.

Um fluxo válido precisa respeitar duas regras:

1. **Não ultrapassar os limites:** em cada seta, fluxo enviado ≤ capacidade.
2. **Conservar o fluxo nos pontos intermediários:** tudo que chega a um ponto que não é fonte nem destino precisa sair dele. O fluxo não some nem aparece no meio da rede.

O objetivo é encontrar o maior valor possível que a rede consegue levar de $s$ até $t$.

## 2. Gargalo: o menor limite do caminho

Considere o caminho $s\to a\to b\to t$. As capacidades das três ligações são 8, 3 e 6. A quantidade que pode percorrer o **caminho inteiro** é limitada pela ligação mais estreita:

![Caminho com capacidades 8, 3 e 6; a ligação a–b é o gargalo de capacidade 3.](imagens/gargalo-caminho.svg)

O **gargalo** é o menor valor entre as capacidades residuais do caminho:

$$
\min(8,3,6)=3.
$$

Logo, enviamos **3 unidades em cada uma das três setas**. São as mesmas três unidades viajando em sequência: primeiro passam por $s\to a$, depois por $a\to b$ e, por fim, por $b\to t$. Não somamos os três números: não são três cargas separadas.

| Ligação | Capacidade original | Fluxo enviado agora | Ainda cabe no sentido da seta? |
|---|---:|---:|---:|
| $s\to a$ | 8 | 3 | $8-3=5$ |
| $a\to b$ | 3 | 3 | $3-3=0$ |
| $b\to t$ | 6 | 3 | $6-3=3$ |

A ligação $a\to b$ ficou **saturada**: atingiu a capacidade total e não aceita mais fluxo para a frente. Isso não impede que outras rotas da rede sejam usadas.

## 3. Rede residual: o que ainda dá para fazer?

A **rede residual** é um mapa atualizado das opções restantes. Ela responde duas perguntas para cada ligação:

- Quanto ainda posso enviar para a frente? Para $u\to v$, é capacidade original menos fluxo já usado.
- Quanto posso cancelar de uma decisão anterior? Se já enviei fluxo de $u$ para $v$, aparece uma opção residual de retorno $v\to u$ com esse valor.

![Fluxo 3/8, 3/3 e 3/6 no caminho; embaixo, capacidades residuais diretas e opções de retorno.](imagens/residual-caminho.svg)

No exemplo, restam 5 unidades em $s\to a$, **zero** em $a\to b$ e 3 em $b\to t$. As setas vermelhas tracejadas mostram que até 3 unidades poderiam voltar no sentido contrário, caso seja útil cancelar parte do fluxo anterior.

Um caminho de $s$ até $t$ usando apenas setas residuais com capacidade positiva é um **caminho aumentante**. Para usá-lo:

1. Leia o residual de cada seta do caminho.
2. Pegue o menor residual: esse é o novo gargalo $\Delta$.
3. Some $\Delta$ ao fluxo nas setas percorridas para a frente.
4. Nas setas de retorno, retire $\Delta$ do fluxo da ligação original correspondente.
5. Atualize a rede residual e procure outro caminho.

As setas de retorno não são novas estradas da rede original. Elas são uma ferramenta para corrigir uma escolha e redirecionar o fluxo.

### Por que precisamos permitir cancelamentos?

Imagine capacidades iguais a 1 nas ligações $s\to a$, $s\to b$, $a\to b$, $a\to t$ e $b\to t$. Se a primeira escolha for $s\to a\to b\to t$, usamos a ligação $a\to b$. Depois, a rede residual oferece a rota $s\to b\to a\to t$: a seta $b\to a$ cancela o fluxo que tinha sido colocado em $a\to b$. Assim, uma unidade pode seguir $s\to a\to t$ e outra $s\to b\to t$, totalizando 2.

![Duas rodadas: a segunda usa o arco residual b–a para desfazer o fluxo anterior em a–b e abrir uma rota melhor.](imagens/arco-reverso-exemplo.svg)

Isso mostra por que olhar apenas para as capacidades originais não basta: uma ligação saturada não pode ser usada mais para a frente, mas seu arco residual de retorno ainda pode permitir reorganizar o fluxo.

O resultado dessa correção é: $s\to a=1$, $s\to b=1$, $a\to b=0$, $a\to t=1$ e $b\to t=1$. Em $a$ entra 1 e sai 1; em $b$ entra 1 e sai 1. A ligação $a\to b$ foi liberada para que o fluxo pudesse ser redistribuído.

## 4. Ford–Fulkerson: repetir até não haver caminho

Ford–Fulkerson é a ideia geral de procurar e usar caminhos aumentantes. Em linguagem simples:

```text
comece com fluxo zero
enquanto houver caminho de s até t na rede residual:
    gargalo = menor residual nesse caminho
    atualize o fluxo e os residuais ao longo do caminho
quando não houver caminho, pare
```

Cada atualização mantém a conservação: em um ponto intermediário do caminho, a mesma quantidade $\Delta$ entra e sai. Se nenhum caminho residual chegar a $t$, já não há como aumentar o valor do fluxo.

Com capacidades inteiras, cada aumento envia pelo menos uma unidade inteira; como a capacidade total é finita, o processo termina. Com capacidades irracionais, escolhas ruins de caminhos podem produzir uma sequência infinita de aumentos cada vez menores; por isso a regra de Edmonds–Karp dá uma garantia de término e tempo polinomial para capacidades não negativas.

### Exemplo completo: três aumentos

Agora use a rede com capacidades $s\to a=3$, $s\to b=2$, $a\to b=1$, $a\to t=2$ e $b\to t=3$. Em cada quadro abaixo, os números junto às setas são os **residuais antes da rodada**; as setas verdes são o caminho escolhido.

![Três passos de Ford–Fulkerson: primeiro s–a–t com gargalo 2, depois s–b–t com gargalo 2, por fim s–a–b–t com gargalo 1.](imagens/ford-fulkerson-tres-rodadas.svg)

| Rodada | Caminho | Residuais lidos na ordem do caminho | Gargalo | Valor total depois da rodada |
|---|---|---|---:|---:|
| 1 | $s\to a\to t$ | 3, 2 | $\min(3,2)=2$ | 2 |
| 2 | $s\to b\to t$ | 2, 3 | $\min(2,3)=2$ | 4 |
| 3 | $s\to a\to b\to t$ | 1, 1, 1 | $\min(1,1,1)=1$ | 5 |

Na terceira rodada, as mesmas 1 unidade passam por três arestas em sequência. Aumentamos o valor total de 4 para 5 — não para 7. O valor do fluxo é contado uma vez, na saída da fonte (ou na entrada do destino).

No final, os fluxos são $s\to a=3$, $s\to b=2$, $a\to b=1$, $a\to t=2$ e $b\to t=3$:

- Em $a$: entram 3 e saem $2+1=3$.
- Em $b$: entram $2+1=3$ e saem 3.
- A fonte envia $3+2=5$; o destino recebe $2+3=5$.

Conferir esses balanços é uma boa forma de encontrar erro de conta.

## 5. Edmonds–Karp: qual caminho escolhe?

**Edmonds–Karp é Ford–Fulkerson com uma regra para escolher o caminho:** usa busca em largura (BFS) na rede residual. A BFS prefere o caminho com **menos arestas**. “Mais curto”, aqui, não quer dizer menor soma de capacidades nem maior gargalo; significa menor número de setas.

Na rede do exemplo, $s\to a\to t$ tem duas arestas; a BFS pode escolhê-lo primeiro. Depois escolhe $s\to b\to t$, também com duas. Quando esses caminhos deixam de estar disponíveis, resta $s\to a\to b\to t$, com três. O gargalo ainda é calculado do mesmo modo: mínimo dos residuais encontrados no caminho.

O uso de BFS garante tempo $O(VE^2)$, independentemente do valor numérico das capacidades. A rede pode ter capacidades não inteiras; a condição é que sejam não negativas.

## 6. Dinic: enviar vários caminhos na mesma fase

Dinic também começa com BFS. Ela coloca cada vértice em um **nível**, conforme o menor número de setas residuais a partir de $s$. Na primeira fase do exemplo:

| Nível | Vértices |
|---:|---|
| 0 | $s$ |
| 1 | $a,b$ |
| 2 | $t$ |

Na fase, só se usam setas que avançam de um nível para o seguinte. Assim, Dinic pode enviar 2 por $s\to a\to t$ e 2 por $s\to b\to t$. A ligação $a\to b$ não serve nessa fase: $a$ e $b$ estão no mesmo nível, então ela não avança. Quando não há mais fluxo para enviar respeitando esses níveis, a fase acabou.

Dinic então refaz a BFS na rede residual. Agora aparece uma rota mais longa, $s\to a\to b\to t$, que ainda transporta 1. O valor total chega a 5. O conjunto de caminhos que bloqueia novas passagens **na fase atual** é chamado fluxo bloqueador; ele não quer dizer, por si só, que o fluxo máximo global já foi atingido. O algoritmo geral tem tempo $O(V^2E)$.

## 7. Corte mínimo: como provar que já chegamos ao máximo?

Um **corte** divide os vértices em dois grupos $S$ e $T$, com a fonte em $S$ e o destino em $T$. Sua capacidade é a soma das capacidades originais das setas que saem de $S$ e entram em $T$.

Toda unidade que chega ao destino precisa atravessar esse corte. Portanto, o fluxo nunca pode ser maior do que a capacidade de qualquer corte. O teorema **fluxo máximo = corte mínimo** diz que, ao terminar o algoritmo, o maior fluxo possível é igual à menor capacidade de corte.

![Fluxo final com os arcos saturados que cruzam o corte S={s}; fluxo e capacidade do corte valem 5.](imagens/rede-fluxo.svg)

No exemplo, separamos $S=\{s\}$ e $T=\{a,b,t\}$. Só duas setas cruzam a linha: $s\to a$, de capacidade 3, e $s\to b$, de capacidade 2. A capacidade do corte é $3+2=5$. Já encontramos fluxo 5, então não pode existir fluxo maior. Essa igualdade é uma prova de que a resposta está certa.

## 8. Como os três métodos se relacionam?

| Método | O que faz em cada etapa | Lembrete |
|---|---|---|
| Ford–Fulkerson | Escolhe um caminho aumentante e envia seu gargalo | A ideia geral; a escolha pode variar |
| Edmonds–Karp | Escolhe o caminho residual com menos arestas, usando BFS | Continua enviando o gargalo do caminho |
| Dinic | Forma níveis com BFS e envia caminhos admissíveis em conjunto | Refaz os níveis quando a fase fica bloqueada |

Todos atualizam a rede residual e podem usar arcos de retorno. A diferença é principalmente **como organizam a busca** pelos caminhos.

## 9. Erros comuns

- Usar a capacidade original em vez do residual atualizado.
- Somar as capacidades das arestas do caminho para calcular o gargalo. Deve-se pegar o **menor** residual.
- Enviar o gargalo em apenas uma aresta. Ele atravessa **todas** as arestas do caminho.
- Somar a mesma carga uma vez por aresta; cada unidade que percorre o caminho conta uma vez no valor total.
- Esquecer que um arco residual reverso cancela fluxo anterior; ele não é uma nova ligação original.
- Não conferir conservação nos vértices intermediários.
- Dizer que o fluxo é máximo sem explicar por que não há aumento possível ou sem apresentar um corte que prove o limite.

## 10. Exercícios rápidos

1. Um caminho tem residuais 9, 5 e 7. Qual é o gargalo? **Resposta:** 5. Envie 5 por cada uma das três setas; são as mesmas unidades ao longo do caminho.
2. Depois de enviar 3 numa ligação com capacidade 3, quanto resta no sentido original? **Resposta:** zero. A ligação está saturada.
3. Se foram enviados 2 de $a$ para $b$, o que significa o residual reverso $b\to a=2$? **Resposta:** podemos cancelar até 2 unidades da escolha $a\to b$ e redirecionar o fluxo.
4. Edmonds–Karp escolhe o caminho de maior capacidade? **Resposta:** não. A BFS escolhe um com menor número de arestas; depois calculamos o gargalo.
5. Um fluxo de valor 8 atravessa um corte de capacidade 8. O que podemos concluir? **Resposta:** é máximo, pois nenhum fluxo pode superar a capacidade desse corte.

## Referências

- Cormen et al., *Introduction to Algorithms*, capítulo de fluxo máximo.
- Ahuja, Ravindra K.; Magnanti, Thomas L.; Orlin, James B. *Network Flows: Theory, Algorithms, and Applications*. Prentice Hall, 1993.
- [Slides 16–17](README.md#materiais-de-aula-encontrados).
