# Teoria dos Grafos

Índice de estudo da disciplina, organizado a partir dos materiais disponibilizados. A pasta [`Slides/`](Slides/) contém somente os PDFs de aula preservados. Recortes de páginas usados para ilustrar as anotações e diagramas próprios ficam em [`imagens/`](imagens/), com indicação da origem quando são imagens do professor. Os títulos dos PDFs confirmam o escopo abaixo; exemplos e detalhes devem ser conferidos nos slides originais antes de serem tratados como transcrição literal da aula.

## Cadernos

1. [Fundamentos e representação](01-fundamentos-e-representacao.md) — introdução, conceitos, representações, isomorfismo e subgrafos.
2. [Caminhos, buscas e conectividade](02-caminhos-buscas-e-conectividade.md) — passeios e caminhos, BFS, DFS, conectividade e separabilidade.
3. [Percursos especiais e árvores](03-percursos-especiais-e-arvores.md) — Hamilton, Euler, Fleury, árvores e ordenação topológica.
4. [Árvores geradoras mínimas e caminhos mínimos](04-otimizacao-de-caminhos-e-arvores.md) — Prim, Kruskal, Dijkstra, Bellman–Ford e Floyd–Warshall.
5. [Fluxo máximo](05-fluxo-maximo.md) — Ford–Fulkerson, Edmonds–Karp e Dinic.
6. [Planaridade](07-planaridade-em-grafos.md) — faces, Euler, dualidade e quatro cores. Apostila preexistente preservada.
7. [Coloração de vértices](06-coloracao-de-vertices.md) — algoritmo guloso e Welsh–Powell.

## Materiais de aula encontrados

| Ordem indicada pelo nome | Arquivo preservado | Assunto indicado |
|---|---|---|
| 01 | [Introdução](Slides/01-Introdução.pdf) | Introdução |
| 02 | [Conceitos fundamentais](<Slides/02-Conceitos fundamentais_01_2026.pdf>) | Conceitos fundamentais |
| 03 | [Representação de grafo](<Slides/03-Representação de grafo.pdf>) | Representações |
| 04 | [Isomorfismo e subgrafo](Slides/04-Isomorfismo-Subgrafo_.pdf) | Isomorfismo e subgrafos |
| 05 | [Caminhos](Slides/05-Caminhos.pdf) | Caminhos |
| 06–08 | [Busca em grafos](<Slides/06-Busca em grafos.pdf>), [DFS](<Slides/07-Busca em profundidade.pdf>), [BFS](<Slides/08-Busca em largura.pdf>) | Busca |
| 09 | [Conectividade, separabilidade e Kosaraju](<Slides/09-Conectividade-Separabilidade - Kosaraju.pdf>) | Conectividade e componentes fortes |
| 10 | [Hamiltonianos, Eulerianos e Fleury](<Slides/10-Grafos Hamiltonianos e Eurelianos - Fleury (1).pdf>) | Percursos especiais |
| — | [Árvore](Slides/Árvore.pdf) | Árvores |
| — | [Ordenação topológica, DFS e Kahn](<Slides/Ordenação topológica - DFS - Kahn.pptx.pdf>) | DAGs e ordenação |
| 12 | [Árvore geradora mínima: Prim e Kruskal](<Slides/12-AGM - Prim - Kruskal.pdf>) | AGM |
| 13–15 | [Dijkstra](<Slides/13-Caminho Mínimo - Dijkstra.pdf>), [Bellman–Ford](<Slides/14-Caminho Mínimo - Bellman-Ford.pdf>), [Floyd–Warshall](<Slides/15-Caminho Mínimo - Floyd-Warshall.pdf>) | Caminhos mínimos |
| 16–17 | [Ford–Fulkerson](<Slides/16-Fluxo Máximo - Ford-Fulkerson.pdf>), [Edmonds–Karp e Dinic](<Slides/17-Fluxo Máximo - Edmonds-Karp - Dinic (3).pdf>) | Fluxo máximo |
| 21 | [Planaridade](<Slides/21-Planaridade em grafos.pptx.pdf>) | Planaridade |
| 22 | [Coloração, guloso e Welsh–Powell](<Slides/22-Coloração - Guloso - Welsh-Powell.pptx.pdf>) | Coloração |

Os números 11 e 18–20 não aparecem no conjunto encontrado. Isso registra apenas uma lacuna no acervo local, não ausência desses temas no curso. Busca por clique, centralidade, emparelhamentos e outros tópicos não constam em títulos de materiais presentes; não são apresentados como conteúdo ministrado.

## Proveniência e limites

- **Conteúdo de aula confirmado pelo acervo:** títulos dos PDFs e páginas inspecionadas dos slides 09, 12, 13 e 21. A sequência nominal foi mantida, com materiais sem número encaixados pelo tema.
- **Complementação didática:** definições formais, explicações, pseudocódigo, exemplos novos, demonstrações curtas e complexidades incluídas nos cadernos. Não são transcrições dos slides.
- **Recursos visuais:** recortes de páginas dos slides 03, 07, 09, 12, 13 e 21 estão em [`imagens/`](imagens/), nunca misturados aos PDFs em `Slides/`. Foram incluídos recortes de DFS (slide 07, página 3), conectividade/Kosaraju/cortes (slide 09, páginas 40, 61, 65, 70, 75, 80, 84, 87 e 89), Prim (slide 12, página 30), Kruskal (slide 12, página 50), Dijkstra (slide 13, página 30) e planaridade (slides 21, páginas 31, 32 e 36). Cada recorte tem sua origem identificada no caderno.
- **Diagramas didáticos:** arquivos SVG em [`imagens/`](imagens/) ajudam a explicar fundamentos, matrizes, grafos bipartidos, percursos, componentes, fluxo e coloração. Cada diagrama acompanha o exemplo descrito e não é atribuído ao professor.
- **Anotações pessoais:** conceitos legíveis nas fotos do caderno foram transcritos e desenvolvidos nos cadernos de fundamentos, caminhos/buscas e percursos/árvores; as imagens manuscritas serviram como fonte do aluno, não como conteúdo dos slides.
- **Referências adicionais:** livros clássicos indicados no caderno de referências. Para exemplos e detalhes efetivamente cobrados em aula, consultar sempre o PDF correspondente.

## Exercícios e revisão

Cada caderno inclui exemplos trabalhados e perguntas curtas de fixação com respostas em seção própria. A lista de exercícios apresentada é material didático novo, não uma afirmação de que os enunciados vieram do professor.
