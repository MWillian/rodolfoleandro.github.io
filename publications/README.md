# Guia — Publicações

Esta seção reúne artigos científicos, preprints e produções bibliográficas, listados automaticamente em `publications/index.qmd` com busca e filtro por categoria.

Cada publicação fica em sua própria subpasta dentro de `publications/<slug>/index.qmd`.

---

## Como adicionar uma nova publicação

1. **Crie uma pasta** em `publications/` usando um identificador descritivo com ano (ex.: `publications/syllidae-ecology-2027/`).
2. **Crie o arquivo `index.qmd`** dentro dessa pasta seguindo o modelo:

```markdown
---
title: "Título completo do artigo ou preprint"
description: "Resumo curto em português (1 a 2 linhas) para o card da listagem."
date: "2027-03-10"
categories: [Ecologia Marinha, Polychaeta, Diversidade Funcional]
image: "../../img/publication-placeholder.svg"
---

![Espaço reservado para imagem da publicação.](../../img/publication-placeholder.svg){fig-alt="Publicação científica" .img-fluid .rounded .mb-4}

<ul class="list-unstyled" style="line-height: 1.8;">
  <li><strong>Periódico:</strong> <span class="text-muted">Nome do Periódico, v. X, p. Y–Z</span></li>
  <li><strong>Autores:</strong> <span class="text-muted">Sobrenome, A., Nascimento, R. L., Sobrenome, B.</span></li>
  <li><strong>Ano:</strong> <span class="text-muted">2027</span></li>
</ul>

<p class="mt-4"><a href="https://doi.org/10.XXXX/XXXXXX" class="btn btn-outline-primary btn-sm" target="_blank">Acesse o artigo completo</a></p>
```

---

## Campos e boas práticas

- **`title`:** mantenha o título original da publicação (em inglês ou português, conforme publicado).
- **`description`:** escreva um resumo curto e claro em português para facilitar a leitura rápida na página de listagem.
- **`date`:** formato `YYYY-MM-DD` (caso não saiba o dia exato, use `YYYY-MM-01` ou `YYYY-01-01`).
- **`categories`:** use termos consistentes com os demais itens (ex.: `Taxonomia`, `Polychaeta`, `Ecologia Bentônica`, `Diversidade Funcional`, `Preprint`, `Impacto Ambiental`, `Conservação`).
- **`image`:** mantenha `"../../img/publication-placeholder.svg"` até adicionar uma figura ou *graphical abstract* na pasta da publicação (ex.: `image: "fig1.png"`).
- **Preprints:** substitua `Periódico` por `Tipo: Preprint (EcoEvoRxiv)` (ou servidor correspondente) e ajuste o texto do botão para `Acesse o preprint completo`.

---

[&larr; Voltar ao índice principal](../README.md)
