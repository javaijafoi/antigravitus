# Changelog da Aplicação Web — Crônicas de Midgaard

> Registro contínuo das melhorias, correções e atualizações aplicadas à aplicação web (`index.html`, `mapa.html`, `ficha.html`, `sobre.html`, `abates.html`, `js/`, `css/`). Todas as próximas entradas devem ser acrescentadas no topo deste mesmo arquivo.

## [2026-12-13] — Consistência, Busca e Correções de Logs (Gemini)

### Resumo das melhorias executadas
1. **Eliminação de erros 404 no console, endurecimento contra XSS e preservação de contexto em URLs limpas (`js/main.js`)**
   - `loadStateForHero()` deixou de disparar `fetch` para `state.json` quando a página não exibe estado (`index.html`, `mapa.html`, `sobre.html`, `abates.html`) ou quando o herói legado não possui `as_of_day` no catálogo (`antigravitus`), zerando os erros `HTTP 404` observados no console do navegador.
   - Aplicado `escapeHtml()` nas interpolações pendentes em `renderChapterContent()`, `renderGridNavigation()`, `renderFeed()` e `loadFichaForHero()`, além de validação de esquema de links Markdown em `renderMarkdownToHtml()` (bloqueando `javascript:` / `data:`).
   - `applyHeroContext()` e `preserveContextLinks()` passaram a preservar `?hero=&season=&day=&chapter=` também para `abates.html` e rotas limpas da Vercel (`cleanUrls: true`: `/mapa`, `/ficha`, `/sobre`, `/abates`), mantendo o `activeTomoNumber` sincronizado ao avançar/voltar entre capítulos de tomos diferentes.

2. **Paridade de acessibilidade, feedback e metadados SEO/OG entre todas as páginas (`mapa.html`, `ficha.html`, `sobre.html`, `abates.html`, `sitemap.xml`)**
   - Corrigido o link de acessibilidade `Pular para o conteúdo` (`#main-content`) em `mapa.html`, que apontava para um ID inexistente no `<main>`.
   - Adicionado o widget `<script src="/feedback.js" data-app="antigravitus" defer></script>` em `mapa.html` e `sobre.html`, completando a cobertura em todo o site.
   - Integrada a barra `.journey-context` e `js/main.js` em `abates.html` (sem sobrescrever o `<title>` específico do relatório).
   - Adicionadas tags `<link rel="canonical">`, Open Graph (`og:*`) e Twitter Card em `mapa.html`, `ficha.html`, `sobre.html` e `abates.html`, e atualizado `<lastmod>` em `sitemap.xml` para `2026-12-13`.
   - Adicionado `/CHANGELOG.md` em `.vercelignore` para manter o deploy estático da Vercel enxuto.

3. **Busca instantânea nas Crônicas, busca enriquecida no Mapa e tabela interativa em Abates (`index.html`, `js/main.js`, `js/mapa_grade.js`, `abates.html`, `css/layout.css`)**
   - **Crônicas (`index.html` + `js/main.js`):** novo campo `#chronicle-search` no índice lateral para filtrar capítulos ou dias da temporada ativa por título, resumo, tags ou trechos do texto (insensível a acentos), com salto direto para o item escolhido.
   - **Mapa (`js/mapa_grade.js`):** busca ampliada para incluir número da sala, apelidos (`aliases`) e NPCs, atalho `Enter` para abrir o primeiro resultado e `Escape` para fechar, e proteção contra `getScreenCTM()` nulo em `mostrarDica()`.
   - **Abates (`abates.html`):** filtro em tempo real por monstro, loot ou local (`#abates-filter`) e ordenação clicável com `aria-sort` por monstro, abates, XP médio e local.

### Verificação
- Chrome headless (CDP) em todas as 5 páginas (`index.html`, `mapa.html`, `ficha.html`, `sobre.html`, `abates.html`) e ambos os heróis (`grebolius` e `antigravitus`): **0 erros de console, 0 erros HTTP 404**.
- `python scripts/check_project.py`: **0 erro(s), 9 aviso(s)** pré-existentes.
- `python -B -m unittest discover -s scripts -p "test_*.py"`: **485 testes OK**.
