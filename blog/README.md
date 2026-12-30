# Guia — Blog

Esta seção reúne textos de divulgação científica, notas técnicas em **R** e **Python**, bastidores de expedições e reflexões sobre ciência aberta e biodiversidade marinha.

Os posts ficam organizados em subpastas dentro de `blog/posts/` e são listados automaticamente em `blog/index.qmd` (e os 3 mais recentes também aparecem na página inicial `index.qmd`).

---

## Como criar um novo post

1. **Crie uma pasta** dentro de `blog/posts/` com um identificador curto, em minúsculas, sem espaços ou acentos (ex.: `blog/posts/expedicao-abrolhos-2027/`).
2. **Crie o arquivo `index.qmd`** dentro dessa pasta usando o modelo abaixo:

```markdown
---
title: "Título do seu post"
description: "Resumo curto de 1 ou 2 linhas que aparece no card da listagem."
date: "2027-01-15"
categories: [Biodiversidade Marinha, Linguagem R]
image: "../../../img/blog-placeholder.svg"
---

![Legenda da imagem.](../../../img/blog-placeholder.svg){fig-alt="Descrição alternativa" .img-fluid .rounded .mb-4}

Escreva aqui o conteúdo do seu post em Markdown.

## Subtítulo

Você pode incluir listas, links, citações e blocos de código em R ou Python.
```

---

## Campos e boas práticas

- **Herança automática (`blog/posts/_metadata.yml`):** todos os posts herdam automaticamente `author`, `lang: pt-BR`, `title-block-banner: true`, `toc: true` e `freeze: true`. Não é necessário repetir esses campos.
- **`date`:** use o formato ISO `YYYY-MM-DD`. A listagem ordena os posts da data mais recente para a mais antiga.
- **`image`:**
  - Enquanto não houver imagem própria, utilize `"../../../img/blog-placeholder.svg"`.
  - Quando adicionar uma imagem real na mesma pasta do post (ex.: `capa.jpg`), altere para `image: "capa.jpg"` e atualize a imagem no corpo do texto (ou remova o bloco `![...]` se quiser a imagem apenas no card da listagem).
- **Links internos:** como `blog/posts/<slug>/index.qmd` está a 3 níveis da raiz do site, use `../../../` para apontar para outras seções (ex.: `[Publicações](../../../publications/index.qmd)`).

---

[&larr; Voltar ao índice principal](../README.md)
