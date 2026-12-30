# Guia — Novas Espécies

Esta seção apresenta espécies descritas, sinopses e contribuições taxonômicas em formato de grade (`grid`), listadas automaticamente em `especies/index.qmd`.

Os arquivos ficam diretamente dentro de `especies/entries/<nome>.qmd`.

---

## Como adicionar uma nova espécie ou revisão taxonômica

1. **Crie um arquivo `.qmd`** dentro de `especies/entries/` (ex.: `especies/entries/haplosyllis-sp-nov.qmd`).
2. **Use o modelo abaixo:**

```markdown
---
title: "Nome do táxon ou estudo"
description: "Resumo curto com o(s) nome(s) da(s) espécie(s) e localidade."
date: "2027-05-20"
categories: [Annelida, Syllidae, Novas Espécies, Taxonomia]
image: "../../img/species-placeholder.svg"
---

![Espaço reservado para fotografia ou ilustração.](../../img/species-placeholder.svg){fig-alt="Imagem da espécie em breve" .img-fluid .rounded .mb-4}

### Resumo do Descobrimento

Breve contextualização do trabalho, periódico e importância taxonômica.

### Espécies Descritas

- ***Genero especie*** Autores, Ano — Localidade

### Ficha Técnica

<ul class="list-unstyled mt-3" style="line-height: 1.8;">
  <li><strong>Localidade-tipo:</strong> <span class="text-muted">Local de coleta</span></li>
  <li><strong>Contribuição:</strong> <span class="text-muted">Descrição de nova espécie / chave de identificação</span></li>
  <li><strong>Publicação:</strong> <span class="text-muted">Nome da revista</span></li>
</ul>

<p class="mt-4"><a href="https://doi.org/10.XXXX/XXXXXX" class="btn btn-outline-primary btn-sm" target="_blank">Acesse o artigo completo</a></p>
```

---

## Campos e boas práticas

- **Nomes científicos:** use itálico em gêneros e epítetos específicos (`*Branchiosyllis belchiori*`).
- **`date`:** informe a data de publicação do trabalho (`YYYY-MM-DD`) para ordenação cronológica correta.
- **`image`:** mantenha `"../../img/species-placeholder.svg"` enquanto não houver fotografia/prancha. Ao adicionar uma imagem em `img/` ou na pasta `especies/entries/`, atualize o caminho no YAML e no corpo do arquivo.
- **Consistência:** sempre que adicionar novas espécies descritas, lembre-se de atualizar o total mencionado em `pesquisas/index.qmd` (e, se aplicável, os destaques em `about/about.qmd`).

---

[&larr; Voltar ao índice principal](../README.md)
