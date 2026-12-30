# Site Acadêmico & Blog — Rodolfo L. N. Silva

Repositório do site pessoal e acadêmico de **Rodolfo Leandro Nascimento Silva** (Ecólogo Marinho, Taxonomista de Polychaeta e Cientista de Dados), hospedado em [rodolfoleandro.github.io](https://rodolfoleandro.github.io).

O projeto é construído com [Quarto](https://quarto.org) e publicado automaticamente no GitHub Pages via GitHub Actions.

---

## Estrutura do Repositório

```text
.
├── _quarto.yml          # Configuração global, navbar, rodapé e tema (claro/escuro)
├── styles.css           # Estilos customizados (tema oceânico e cards)
├── index.qmd            # Página inicial (resumo + últimos 3 posts do blog)
├── about/               # Trajetória, formação e destaques (about.qmd)
├── blog/                # Blog e divulgação científica
├── publications/        # Artigos científicos e preprints
├── especies/            # Novas espécies e contribuições taxonômicas
├── palestras/           # Palestras, mesas-redondas e cursos ministrados
├── pesquisas/           # Eixos de pesquisa e projetos financiados
├── ensino/              # Disciplinas ministradas e orientações
├── cv.qmd               # Currículo completo
├── contato.qmd          # Canais de contato e perfis acadêmicos
├── img/                 # Avatar, imagens e placeholders SVG
└── .github/workflows/   # Pipeline de build e deploy (publish.yml)
```

---

## Índice de Guias por Seção

Cada seção baseada em listagens dinâmicas possui seu próprio `README.md` com instruções passo a passo e modelos prontos para copiar:

| Seção | Onde ficam os arquivos | Guia de publicação |
| :--- | :--- | :--- |
| **Blog** | `blog/posts/<slug>/index.qmd` | [Guia do Blog](blog/README.md) |
| **Publicações** | `publications/<slug>/index.qmd` | [Guia de Publicações](publications/README.md) |
| **Novas Espécies** | `especies/entries/<nome>.qmd` | [Guia de Novas Espécies](especies/README.md) |
| **Palestras & Cursos** | `palestras/talks/<slug>/index.qmd` | [Guia de Palestras e Cursos](palestras/README.md) |

> **Páginas estáticas:** alterações em trajetória, projetos, ensino, currículo ou contato devem ser feitas diretamente nos arquivos [about/about.qmd](about/about.qmd), [pesquisas/index.qmd](pesquisas/index.qmd), [ensino/index.qmd](ensino/index.qmd), [cv.qmd](cv.qmd) e [contato.qmd](contato.qmd).

---

## Publicação e Visualização

- **Publicação automática (GitHub Pages):** o workflow em [.github/workflows/publish.yml](.github/workflows/publish.yml) compila o projeto (`quarto render`) e publica a pasta `docs/` automaticamente a cada `push` na branch `main`.
- **Pré-visualização local (opcional):** caso tenha o [Quarto](https://quarto.org/docs/get-started/) instalado na máquina:
  - `quarto preview` — abre um servidor local com recarregamento automático.
  - `quarto render` — gera os arquivos HTML finais na pasta `docs/` (ignorada pelo Git).

---

## Como migrar para o seu próprio GitHub Pages

1. **Criar o repositório independente (sem vínculo de fork):**
   - Faça o **fork** deste repositório para a sua conta (ou crie um repositório novo vazio na sua conta).
   - Para que o site fique no endereço raiz `<seu-usuario>.github.io`, nomeie o repositório como **`<seu-usuario>.github.io`** (ex.: `rodolfolns.github.io`). Caso prefira manter outro nome ou usar domínio próprio, ajuste `site-url` em [_quarto.yml](_quarto.yml).
   - Para desvincular do fork original imediatamente via terminal:
     ```bash
     git clone --bare <url-do-repo-original>
     cd <nome-do-repo>.git
     git push --mirror <url-do-seu-novo-repo>
     ```
2. **Ativar o GitHub Pages:**
   - No seu repositório no GitHub, acesse **Settings → Pages → Build and deployment**.
   - Em **Source**, selecione **GitHub Actions**.
3. **Publicar:**
   - A cada `push` na branch `main` (ou executando manualmente em **Actions → Publish Quarto Website → Run workflow**), o site será compilado e publicado automaticamente.
