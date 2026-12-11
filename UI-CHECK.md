# UI Check: LCARS System Monitor

Data: 2026-12-11. Branch: `fix/ui-check-a11y`.

Regras usadas: `web-design-guidelines` (Vercel Web Interface Guidelines, commit `434b7f9`),
`ux-laws` (WCAG 2.2 AA), checklist da `frontend-design-deslop` e `ui-ux-pro-max`.

Sobre a estética: o visual LCARS é uma escolha deliberada do projeto. Por isso as regras
anti-genérico da deslop (fontes, paleta, efeitos) não foram aplicadas contra ele.

## Corrigido nesta branch

| Local | Problema | Correção |
|---|---|---|
| `src/client/js/renderers/statusRenderer.js` | Botão de reconectar era `<div>` com clique, sem foco nem teclado (WCAG 2.1.1) | Passa a ser `<button type="button">` |
| `src/client/index.html` e `processRenderer.js` | Botões CPU/MEM sem `type` e sem estado acessível | `type="button"`, `aria-pressed` atualizado no clique, grupo com `aria-label` |
| `src/client/css/lcars.css` | Botão inativo com `opacity: 0.4`: texto em 2,15:1 (MEM) e 3,02:1 (CPU) | Estilo de contorno: 7,63:1 (MEM) e 13,39:1 (CPU) |
| `src/client/css/lcars.css` | Hover reduzia o contraste (`opacity: 0.85`) | Hover clareia (`brightness(1.15)`) |
| `src/client/css/lcars.css` | Sem estilo de `:focus-visible` | Contorno de 2 px na cor sky, com contraste de 11,61:1 |
| `src/client/css/lcars.css` | Pulso, piscar e scanline (loop de 6 s) ignoravam `prefers-reduced-motion` | Animações e transições desligadas quando o usuário pede menos movimento |
| `src/client/css/lcars.css` | Em 320 px a coluna do grid ficava com 414 px e os painéis estouravam a tela | `minmax(0, 1fr)`, painéis empilhados abaixo de 900 px, barras e títulos enxutos abaixo de 600 px |
| `src/client/index.html` | Nenhum título de seção na página | `h1` para o título e `h2` para os títulos dos painéis |
| `src/client/index.html` | Mudança de conexão não era anunciada | `role="status"` no indicador e ponto decorativo com `aria-hidden` |
| `src/client/index.html` | Setas e scanline decorativos lidos pelo leitor de tela | `aria-hidden="true"` |
| `src/client/index.html` | Sem `color-scheme` nem `theme-color` no tema escuro | Meta tags adicionadas |

## Contrastes medidos

| Par | Contraste | Resultado |
|---|---|---|
| Rótulo sky sobre o painel | 11,61:1 | passa |
| Dado tanoi sobre o painel | 13,39:1 | passa |
| Texto escurecido (`--lcars-text-dim`) sobre o painel | 4,71:1 | passa, perto do limite |
| Mars sobre o painel (alertas) | 5,28:1 | passa |
| Texto preto sobre os banners mars e gold | 5,66:1 e 8,17:1 | passa |
| Botão ativo, preto sobre tanoi | 14,35:1 | passa |
| Botões inativos (novo) | 13,39:1 e 7,63:1 | passa |
| Anel de foco | 11,61:1 | passa |

## Testes feitos

- Testes automatizados: `npm test` com 94 de 94 passando, incluindo 2 testes de regressão novos
  (`aria-pressed` e botão de reconectar).
- Teclado: Tab chega em CPU e MEM com foco visível, e Enter alterna a ordenação e o `aria-pressed`.
- 320 px de largura: sem rolagem horizontal (`scrollWidth` igual a 320) e barras de disco com 190 px.
- 640 px (zoom de 200% em 1280 px): nenhum elemento cortado e rolagem só na vertical.

## Sem teste

- `prefers-reduced-motion`: a regra está no CSS compilado, mas não emulei a preferência no navegador.
- Leitor de tela real (NVDA ou VoiceOver): conferi só a árvore de acessibilidade.
- Botão de reconectar: só aparece com o servidor desconectado, e não forcei esse estado.

## Pendências (não corrigidas)

- A lista de processos é feita de `div`. Precisa de semântica de tabela (`table` ou `role="table"`)
  para o leitor de tela anunciar as colunas.
- As barras de uso animam `width`. O ideal é `transform: scaleX()`, o que muda os renderers e os testes.
- Alvos de toque: os botões CPU/MEM têm 24 px de altura. Passam no mínimo da WCAG (24 px),
  mas ficam abaixo dos 44 px recomendados pela `ux-laws`.
- Não há skip link. É de baixo impacto, porque a página tem uma só região principal.
- O status do rodapé e o horário são atualizados a cada métrica e não são anunciados de propósito,
  para não gerar ruído.

## Falhas preexistentes registradas

- `prettier --check src/` já falhava em 38 arquivos na `main`. Não reformatei nada para manter o diff mínimo.
- O projeto não tem `bin/check`. As verificações rodaram com `npm test`, `npm run lint` e `npm run build`.
