# Licenças e atribuições

O arquivo [LICENSE](./LICENSE) cobre o código próprio do projeto. Os componentes de terceiros mantêm as suas licenças. Os textos completos e os avisos de copyright estão em [LICENCAS-DE-TERCEIROS.txt](./LICENCAS-DE-TERCEIROS.txt).

## Componentes distribuídos em `libs/`

| Componente | Arquivo | Versão | Uso | Licença | Relação com o pacote oficial |
|---|---|---|---|---|---|
| @highlightjs/cdn-assets | `libs/highlight.min.js` | 11.12.0 | Destaque de sintaxe | BSD-3-Clause | igual ao pacote oficial |
| dompurify | `libs/dompurify.min.js` | 3.5.0 | Sanitização do HTML do preview e do SVG dos diagramas | MPL-2.0 OR Apache-2.0 | sem a linha do mapa de depuração |
| github-markdown-css | `libs/github-markdown.css` | 5.9.0 | Visual base do preview | MIT | igual ao pacote oficial |
| github-syntax-dark | `libs/highlight.min.css` | 0.5.0 | Cores do destaque de sintaxe | MIT | só as quebras de linha mudam |
| katex | `libs/katex.min.css`, `libs/katex.min.js`, `libs/fonts/KaTeX_*` | 0.18.4 | Fórmulas matemáticas e fontes | MIT (fontes: OFL-1.1) | igual ao pacote oficial |
| markdown-it-footnote | `libs/markdown-it-footnote.min.js` | 4.0.0 | Notas de rodapé | MIT | igual ao pacote oficial |
| markdown-it-task-lists | `libs/markdown-it-task-lists.min.js` | 2.1.1 | Listas de tarefas | ISC | igual ao pacote oficial |
| markdown-it | `libs/markdown-it.min.js` | 15.0.3 | Leitura do Markdown | MIT | sem a linha do mapa de depuração |
| mermaid | `libs/mermaid.min.js` | 12.4.0 | Diagramas | MIT | com os ajustes descritos abaixo |
| Catálogo de emojis | `libs/emojis.js` | dados de iamcal/emoji-data e github/gemoji | Atalhos de emoji sem rede | MIT | gerado a partir dos dados citados no próprio arquivo |

Dentro do markdown-it: entities 8.1.0 (BSD-2-Clause), linkify-it 6.1.0 (MIT), mdurl 2.1.0 (MIT), punycode.js 2.3.1 (MIT), uc.micro 3.0.0 (MIT).

## Mermaid

`libs/mermaid.min.js` é o arquivo `dist/mermaid.min.js` do pacote npm mermaid 12.4.0, com alterações deste projeto feitas em 27/12/2026:

- **P1**: Fontes e tamanhos vindos da configuração do diagrama são normalizados pelo próprio navegador antes de virar CSS; valor inválido é recusado.
- **P2**: CSS escrito pelo autor do diagrama é analisado (css-tree 3.2.1) e recusado se usar !important ou recurso externo; rótulos e dicas passam pela mesma conferência.
- **P3**: Estilos do produto deixam de usar !important; a ordem e a especificidade passam a decidir, com registro das classes que definem traço.
- **P4**: A chave do cache de medidas de texto separa os campos, para que textos diferentes não compartilhem medida.
- **P5**: O estilo do SVG recebe o nonce da página e só no documento da aplicação; não há liberação de estilo por unsafe-inline.
- **P6**: Pontos da montagem do SVG em que P2, P3 e P5 são chamados juntos.

O ajuste P2 acrescenta partes do css-tree 3.2.1 (MIT) ao arquivo.

Componentes incluídos no Mermaid: @braintree/sanitize-url 7.1.2 (MIT), chevrotain 13.2.0 (Apache-2.0), @chevrotain/cst-dts-gen 13.2.0 (Apache-2.0), @chevrotain/gast 13.2.0 (Apache-2.0), @chevrotain/regexp-to-ast 13.2.0 (Apache-2.0), @chevrotain/utils 13.2.0 (Apache-2.0), cose-base 1.0.3 (MIT), cose-base 2.2.0 (MIT), cytoscape 3.34.0 (MIT), cytoscape-cose-bilkent 4.1.0 (MIT), cytoscape-fcose 2.2.0 (MIT), d3 7.9.0 (ISC), d3-array 2.12.1 (BSD-3-Clause), d3-array 3.2.4 (ISC), d3-axis 3.0.0 (ISC), d3-brush 3.0.0 (ISC), d3-chord 3.0.1 (ISC), d3-color 3.1.0 (ISC), d3-contour 4.0.2 (ISC), d3-delaunay 6.0.4 (ISC), d3-dispatch 3.0.1 (ISC), d3-drag 3.0.0 (ISC), d3-dsv 3.0.1 (ISC), d3-ease 3.0.1 (BSD-3-Clause), d3-fetch 3.0.1 (ISC), d3-force 3.0.0 (ISC), d3-format 3.1.0 (ISC), d3-geo 3.1.1 (ISC), d3-hierarchy 3.1.2 (ISC), d3-interpolate 3.0.1 (ISC), d3-path 1.0.9 (BSD-3-Clause), d3-path 3.1.0 (ISC), d3-polygon 3.0.1 (ISC), d3-quadtree 3.0.1 (ISC), d3-random 3.0.1 (ISC), d3-sankey 0.12.3 (BSD-3-Clause), d3-scale 4.0.2 (ISC), d3-scale-chromatic 3.1.0 (ISC), d3-selection 3.0.0 (ISC), d3-shape 1.3.7 (BSD-3-Clause), d3-shape 3.2.0 (ISC), d3-time 3.1.0 (ISC), d3-time-format 4.1.0 (ISC), d3-timer 3.0.1 (ISC), d3-transition 3.0.1 (ISC), d3-zoom 3.0.0 (ISC), dagre-d3-es 7.0.14 (MIT), dayjs 1.11.21 (MIT), dompurify 3.4.17 ((MPL-2.0 OR Apache-2.0)), elkjs 0.12.0 (EPL-2.0), es-toolkit 1.45.1 (MIT), fastdom 1.0.12 (MIT), hachure-fill 0.5.2 (MIT), @iconify/utils 3.0.2 (MIT), internmap 2.0.3 (ISC), js-yaml 4.3.2 (MIT), katex 0.18.11 (MIT), khroma 2.1.0 (MIT), layout-base 1.0.2 (MIT), layout-base 2.0.1 (MIT), lodash-es 4.18.1 (MIT), marked 16.3.0 (MIT), path-data-parser 0.1.0 (MIT), points-on-curve 0.2.0 (MIT), points-on-path 0.2.1 (MIT), roughjs 4.6.6 (MIT), stylis 4.3.6 (MIT), ts-dedent 2.2.0 (MIT), @upsetjs/venn.js 2.0.0 (MIT).

### ELK

O Mermaid inclui o elkjs 0.12.0, distribuído sob a Eclipse Public License 2.0 e sem alterações deste projeto. O código-fonte correspondente está em:

- <https://github.com/kieler/elkjs/tree/ff5771d7165445c42c408bb8a090c8035272218c>
- <https://github.com/eclipse-elk/elk/tree/v0.12.0>

A EPL-2.0 vale para essa parte. As garantias e responsabilidades que ela exclui em nome dos autores também não são oferecidas por este projeto.

## Catálogo de emojis

`libs/emojis.js` liga 1.922 atalhos a caracteres Unicode. Não contém imagens nem fontes. O arquivo é gerado de forma repetível a partir destas revisões, ambas sob licença MIT:

| Origem | Revisão | Arquivo | Atalhos |
|---|---|---|---|
| [iamcal/emoji-data](https://github.com/iamcal/emoji-data/tree/e77759c296ed37beb0dbd63908b43d8619509c6d) | `e77759c2` | `emoji.json` | 1.843 diretos e 50 nomes equivalentes, listados pelo projeto |
| [github/gemoji](https://github.com/github/gemoji/tree/fadaeaf1f1a9be82b321316a6c5502e43138b2f6) | `fadaeaf1` | `db/emoji.json` | 3 |
| Padrão Unicode | U+1F1E6 a U+1F1FF | letras indicadoras regionais | 26 |

Os avisos de copyright das duas origens estão no início do próprio arquivo e em `LICENCAS-DE-TERCEIROS.txt`.

## Fontes do KaTeX

Os 60 arquivos `libs/fonts/KaTeX_*` usam a SIL Open Font License 1.1 e não foram alterados. O texto da licença acompanha o pacote. As fontes não podem ser vendidas isoladamente.

## Ao redistribuir

Mantenha juntos `LICENSE`, este arquivo, `LICENCAS-DE-TERCEIROS.txt` e os cabeçalhos dos arquivos de `libs/`. Ao atualizar uma biblioteca, atualize também a versão e a licença nesta lista.
