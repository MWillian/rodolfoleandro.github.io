# Guia — Palestras e Cursos

Esta seção reúne registros de palestras, mesas-redondas, simpósios e cursos de curta duração ministrados, listados automaticamente em `palestras/index.qmd`.

Cada evento fica em sua própria subpasta dentro de `palestras/talks/<slug>/index.qmd`.

---

## Como adicionar uma nova palestra ou curso

1. **Crie uma pasta** em `palestras/talks/` com um identificador curto e o ano (ex.: `palestras/talks/congresso-zoologia-2027/`).
2. **Crie o arquivo `index.qmd`** dentro dessa pasta usando o modelo:

```markdown
---
title: "Título da palestra, simpósio ou curso"
description: "Resumo curto de 1 a 2 linhas sobre o tema apresentado."
date: "2027-08-15"
categories: [Palestra, Macroecologia, Polychaeta]
image: "../../../img/talk-placeholder.svg"
---

![Espaço reservado para imagem do evento.](../../../img/talk-placeholder.svg){fig-alt="Imagem da palestra em breve" .img-fluid .rounded .mb-4}

### Resumo

Descrição breve do contexto do evento, trabalho apresentado ou objetivos do curso.

### Principais Pontos

- Tópico principal 1.
- Tópico principal 2.
- Tópico principal 3.

### Ficha do Evento

<ul class="list-unstyled mt-3" style="line-height: 1.8;">
  <li><strong>Formato:</strong> <span class="text-muted">Apresentação oral / Mesa-redonda / Curso de curta duração</span></li>
  <li><strong>Evento / Instituição:</strong> <span class="text-muted">Nome do congresso ou universidade</span></li>
  <li><strong>Ano:</strong> <span class="text-muted">2027</span></li>
</ul>
```

---

## Campos e boas práticas

- **`categories`:** utilize categorias que facilitem a filtragem, como `Palestra`, `Curso`, `Simpósio`, `Mesa Redonda`, `Pós-Graduação`, `Divulgação Científica`, `Linguagem R`, `Macroecologia`.
- **`image`:** mantenha `"../../../img/talk-placeholder.svg"` até incluir uma foto do evento ou capa de slides na pasta do item (ex.: `image: "foto.jpg"`).
- **Links externos:** se houver gravação (YouTube) ou slides disponíveis (GitHub/Zenodo), adicione um botão ao final seguindo o padrão:
  ```html
  <p class="mt-4"><a href="https://..." class="btn btn-outline-primary btn-sm" target="_blank">Acessar slides / gravação</a></p>
  ```

---

[&larr; Voltar ao índice principal](../README.md)
