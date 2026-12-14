# Panorama Socioeconômico 2026 — Municípios do Paraná

Apresentações institucionais em HTML (estilo Neo Grid) de três municípios paranaenses, com indicadores econômicos, base produtiva e oportunidades de investimento.

| Município | Cor | Apresentação | PDFs |
|---|---|---|---|
| Santa Maria do Oeste | verde | [apresentacoes/santa-maria-do-oeste.html](apresentacoes/santa-maria-do-oeste.html) | [A4 paisagem](pdf/santa-maria-do-oeste-a4-paisagem.pdf) · [A4 vertical](pdf/santa-maria-do-oeste-a4-vertical.pdf) |
| Ortigueira | azul | [apresentacoes/ortigueira.html](apresentacoes/ortigueira.html) | [A4 paisagem](pdf/ortigueira-a4-paisagem.pdf) · [A4 vertical](pdf/ortigueira-a4-vertical.pdf) |
| Rio Branco do Sul | laranja | [apresentacoes/rio-branco-do-sul.html](apresentacoes/rio-branco-do-sul.html) | [A4 paisagem](pdf/rio-branco-do-sul-a4-paisagem.pdf) · [A4 vertical](pdf/rio-branco-do-sul-a4-vertical.pdf) |

Abra o `index.html` para o menu com as três apresentações. Para publicar como site: Settings → Pages → branch `main`, pasta `/ (root)`.

## Navegação

Setas do teclado, rolagem, clique ou toque avançam os slides. **G** abre a visão geral, **F** alterna tela cheia, **Esc** fecha a visão geral.

## Animações

As três apresentações usam o mesmo motor de transições: cada transição é escolhida pela relação entre os slides.

- Capa → seção: os painéis da capa se afastam do centro.
- Entrada de seção: persiana de 12 lâminas (as mesmas colunas da grade).
- Slides do mesmo assunto: deslizam no sentido da navegação (voltar inverte o sentido).
- Projetos → projeto em destaque: *match cut* — o painel do projeto principal viaja até virar o painel do destaque.
- Referências: dissolve.

Dentro de cada slide, os painéis surgem primeiro, por máscara a partir do lado em que estão; depois entram os títulos (letra a letra), os números (contando) e as barras. Ao voltar, o slide aparece já completo. Com "reduzir movimento" ativado no sistema, tudo vira uma troca simples.

As fontes (Space Grotesk e JetBrains Mono) são carregadas do jsDelivr; sem internet, o texto aparece numa fonte substituta.
