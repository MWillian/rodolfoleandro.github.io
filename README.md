# Site Acadêmico & Blog — Rodolfo L. N. Silva

Site pessoal construído com [Quarto](https://quarto.org) e hospedado no GitHub Pages.

---

## Como criar um novo post no Blog

1. Crie uma nova pasta dentro de `blog/posts/` usando um nome curto sem espaços ou acentos (ex.: `blog/posts/expedicao-abrolhos-2027/`).
2. Dentro dessa pasta, crie o arquivo `index.qmd` com o modelo abaixo:

```markdown
---
title: "Título do seu post"
description: "Um resumo curto de 1 ou 2 linhas que aparece na listagem."
date: "2027-01-15"
categories: [Biodiversidade Marinha, Linguagem R]
# image: capa.jpg  # (Opcional) Descomente se colocar uma imagem na mesma pasta
---

Escreva aqui o conteúdo do seu post em Markdown.

## Subtítulo

Você pode usar listas, links, citações e até blocos de código em R!
```

3. Salve o arquivo e faça o commit/push na branch `main` (você pode inclusive criar o arquivo diretamente pela interface web do GitHub clicando em **Add file → Create new file** dentro de `blog/posts/`).

> As configurações padrão (`author`, idioma `pt-BR`, sumário lateral e banner) já são herdadas automaticamente de `blog/posts/_metadata.yml`.

---

## Como adicionar novas Publicações, Palestras ou Espécies

- **Nova Publicação:** crie uma pasta em `publications/<slug>/index.qmd` seguindo o padrão dos arquivos existentes (com `title`, `description`, `date`, `categories` e link do DOI).
- **Nova Palestra/Curso:** crie uma pasta em `palestras/talks/<slug>/index.qmd`.
- **Nova Espécie:** crie um arquivo `especies/entries/<nome>.qmd`.

---

## Publicação Automática (GitHub Pages)

Este repositório conta com um workflow em `.github/workflows/publish.yml`.
- **No GitHub:** em **Settings → Pages → Build and deployment**, selecione **GitHub Actions** como *Source*. A cada `push` na branch `main`, o Quarto compila e publica o site automaticamente.
- **Localmente (opcional):** caso tenha o Quarto instalado na máquina, execute `quarto preview` para visualizar em tempo real ou `quarto render` para gerar a pasta `docs/`.
