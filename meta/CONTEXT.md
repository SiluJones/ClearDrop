# CONTEXT.md — ClearDrop

> Arquivo **estável**. Descreve o que o projeto É; o agora mora no STATUS.

---

## Visão Geral
> **Escopo atual (DEC-004):** só o layout «limbo» — Projetos cujo modal de arquivos ainda não tem «Selecionar». Onde a interface já tem exclusão em lote nativa, o ClearDrop recusa e aponta o recurso nativo.

ClearDrop é uma ferramenta de navegador que **exclui de uma vez todos — e apenas — os arquivos de conhecimento do Projeto do claude.ai aberto na tela**. Existe porque a atualização de layout de out/2026 tirou do painel o «selecionar todos + lixeira» (também nas contas gratuitas): hoje esvaziar um Projeto de 38 ou 123 arquivos são dezenas de cliques (⋮ → Excluir → confirmar, por arquivo). É a ferramenta-irmã do **FlatDrop**: um achata o repositório e sobe; o ClearDrop esvazia antes de subir.

## Stack Tecnológica
- **Linguagem:** JavaScript vanilla, sem dependência e sem build.
- **Entrega:** extensão do Chrome Manifest V3, carregada sem compactação a partir de `extension/` (DEC-006); o mesmo `extension/cleardrop.js` também roda colado no Console.
- **Persistência:** nenhuma. Nada sai do navegador.
- **Testes:** `npm test` — jsdom sobre o outerHTML real do modal, com um "site" simulado (DEC-005); depois, roteiro manual num Projeto descartável da conta Free.
- **Deploy:** nenhum — arquivo único / pasta da extensão distribuídos pelo dono.

## Build e validação (a rede deste projeto)
- **Rede automática:** `npm test` (precisa de `npm install` uma vez). Roda o jsdom sobre os outerHTML medidos em `tests/fixtures/` e termina em `TODOS OK`, com saída 0. A contagem de verificações cresce com a versão e não se fixa aqui: a WO de cada mudança diz a esperada. Caso novo prova que cai sem a mudança, por mutação (DEC-007).
- **Linha de base:** não há snapshot. As fixtures são a medição do site (`tests/fixtures/*.html`), e toda fixture sai de uma medição, nunca de memória (FIX-001).
- **Na tela, pelo dono:** o roteiro num Projeto descartável da conta Free, com o ↻ da extensão em `chrome://extensions`, ícone → janela → Remover → «Pronto». O roteiro vai na WO de cada versão.
- **O que o ambiente do chat não roda:** o Chrome real e o claude.ai. O chat testa o núcleo no jsdom, numa cópia, e o comportamento do site entra só por medição (os guias da pasta-pai). Na VM do chat, o `npm test` leva cerca de 90 s.

## Estrutura do Projeto
```
ClearDrop/                      # pasta-pai, FORA do Git: notas, medições, capturas
├── 261017-GUIA-MEDIR-MENU.md   # como medir o menu ⋮ e a confirmação (F0)
├── 261017-0707.html            # outerHTML do modal «Arquivos» (medição 1)
├── referencia/                 # cascas de página salvas (não ler; não mirar seletor nelas)
└── ClearDrop/                  # o repositório
    ├── INSTRUCOES-DO-PROJETO.md
    ├── CLAUDE.md, .claude/     # arranque do Claude Code (apply-wo, wrap, sondar)
    ├── extension/              # a extensão, carregada «sem compactação» desta pasta (DEC-006)
    │   ├── manifest.json       # MV3; content scripts em claude.ai/*; sem permissões extras
    │   ├── background.js       # service worker: clique no ícone → mensagem à aba
    │   ├── cleardrop.js        # o núcleo (também é o que se cola no Console)
    │   ├── ui.js               # a janela: confirmação, progresso, Parar, resultado (Shadow DOM)
    │   └── icons/              # icon16/32/48/128.png: a gota com «×» (0.4.0)
    ├── tests/                  # jsdom sobre os outerHTML medidos (fixtures/); `npm test`
    ├── meta/                   # contexto (CEREBRO, CONTEXT, STATUS...); workorders/; analises/
    └── logs/                   # diário, um arquivo por dia
```
Nada na pasta `extension/` pode começar com `_` (o Chrome recusa a extensão). O jsdom é só de desenvolvimento — DEC-005.

## Convenções de Código
- **Nomes:** arquivos, funções e variáveis em inglês, camelCase.
- **Comentários:** PT-BR; docstring (JSDoc curto) em função pública.
- **Commits:** PT-BR, imperativo curto, sem acento (CMD do Windows).
- **Estilo:** legibilidade primeiro; sem linter configurado ainda.
- **Seletores:** todos num objeto único (`SELECTORS`), cada um com nome que diz o que procura. Ver DEC-003.

## Como o modal «Arquivos» é feito (CRÍTICO)
Medido em 2026-10-17 sobre `261017-0707.html` (outerHTML real, Projeto com 35 arquivos, interface em pt-BR). Design system próprio (CDS) sobre **Base UI**; classes são utilitárias (Tailwind) e ids são gerados (`base-ui-_r_7i_`) — **nenhum dos dois serve de âncora**.

- **O modal:** `div[role="dialog"]` com `aria-labelledby` apontando para um `h2` «Arquivos». O que o identifica sem depender do idioma: contém `[data-testid="project-doc-upload"]` (o botão Adicionar; o menu dele é `[data-testid="project-doc-uploader-dropdown-trigger"]`).
- **Cada linha:** um `div` com um `button` cobrindo a linha (`aria-label` = nome do arquivo com extensão, ex. `CEREBRO.md`), o nome exibido, um `<time datetime="...">`, e o botão do menu.
- **Menu por linha:** `button[aria-haspopup="menu"]` com `aria-label="Mais opções para <arquivo>"` e `aria-expanded`. Há **um a mais** no modal: o do Adicionar — excluí-lo por `:not([data-testid])`.
- **Contagem de referência:** o rodapé diz «35 arquivos · 8% da capacidade do projeto usada» (há um `role="meter"` com `aria-valuenow`). Com 35, havia 35 linhas no DOM: **sem virtualização nesse tamanho**. Com 123, ainda não medido.
- **Menu ⋮ (medido em 17/10, 174 arquivos):** abre com `.click()`; `[role="menu"]` com **um único** `[role="menuitem"]`, «Remover do projeto»; o Escape fecha. A lista rola, mas **não é virtualizada** até 174.
- **Layout novo em 12/12, conta Pro** (medido pelo diagnóstico da 0.5.0, `../referencia/cleardrop-diagnostico-20261212-0915.md`): o modal «Contexto» virou uma **tabela** (`table`, uma `tr[data-files-dialog-row]` por arquivo, com Nome, Tamanho e Detalhes). O botão «Selecionar» (`aria-pressed`), o `role="region"` «Arquivos de contexto», o `[data-testid="project-doc-upload"]` e o «Mais opções para <arquivo>» continuam lá. O ClearDrop recusa como antes.
- **Layout novo, à noite de 17/10, conta Pro:** o título virou «Contexto», há `role="region"` «Arquivos de contexto» e um botão **«Selecionar»** (`aria-pressed`). Com ele ligado aparecem a caixa «Selecionar tudo» (primeiro `role="checkbox"`), uma caixa por linha, «N selecionado» e `button[aria-label^="Excluir"]` («Excluir 173 itens selecionados»). **A exclusão em lote nativa voltou** — ver a análise `meta/analises/261017-ANALISE-forma-e-seletores.md`.
- **Três estados de interface convivem, por conta (relato do dono, 18/10):**
  - **antigo:** cartões com seleção em massa nativa;
  - **«limbo»:** modal «Arquivos», sem «Selecionar»; é o alvo; medido numa conta Free, com 36 linhas e o mesmo menu ⋮ «Remover do projeto»;
  - **novo:** modal «Contexto» com «Selecionar».
- **Remoção (medida na conta Free em 18/10):**
  - **«Remover do projeto» não pedia confirmação até 05/11:** a linha sumia ~1,3 s depois de o menu abrir. **Desde 06/11 pede.** Medido em 01/12 na conta Free «Catha» (`../referencia/free-261124-observa-confirmacao.md`):
    - o diálogo é um `div[role="alertdialog"]` **aninhado** no modal «Arquivos» (`data-nested`), com `data-cds="ConfirmationDialog"` e sem `aria-modal`; com ele aberto, há 2 diálogos na página;
    - o título vem por `aria-labelledby` → `h2` «Remover teste-cleardrop.txt?», que nomeia o arquivo exato; a descrição vem por `aria-describedby` → `p` «Essa ação não pode ser desfeita.»;
    - os botões são «Cancelar» e «Remover arquivo», nessa ordem, ambos `type="button"`, **sem** `aria-label` e **sem** `data-testid`; o foco inicial (`data-initial-focus`) fica em **Remover arquivo**;
    - depois do clique em «Remover arquivo», o diálogo some e a linha some 7 ms depois; não apareceu `role="status"` nem `role="alert"`. Não medido: quanto tempo o diálogo fica aberto depois do clique.
  - O ClearDrop 0.2.1 trata esse diálogo como inesperado e para. A 0.3.0 o confirma só quando é a confirmação do arquivo da vez (DEC-007).
  - **A lista recarrega ~2 s depois:** aparecia um `[role="status"]` com spinner («Carregando...»; medido em 18/10). É preciso esperar ele sumir antes de conferir. Em 01/12 ele não apareceu nos 45 s observados; o `settle()` aceita isso, porque exige só um período sem spinner.
  - **O menu pode aparecer duas vezes no mesmo instante:** usar só o aberto, `[role="menu"][data-open]`.
- **Botão que abre a lista (medido na conta Free em 19/10):** `<button aria-label="Mostrar arquivos" data-quiet-row="context">` na página do Projeto. A âncora é `button[data-quiet-row="context"]`, que não depende do idioma; a lista abre ~60 ms depois do clique. No layout novo o rótulo é «Mostrar contexto» (não medido se tem o mesmo atributo; lá o ClearDrop recusa de qualquer jeito).

## Arquitetura — pontos-chave
- Forma A (console) prova; forma B (extensão MV3) empacota o mesmo código; forma D (repetir a requisição interna) só depois, e só observada — ver DEC-002.
- Seletores por estrutura e ARIA, nunca por classe, id gerado ou texto localizado quando houver alternativa — ver DEC-003.
- Fluxo obrigatório: identificar Projeto → contar e listar → confirmar → excluir um a um em ritmo humano, esperando cada elemento existir → conferir contagem a cada passo → parar no estranho dizendo onde parou.

## Armadilhas Conhecidas (o que NÃO fazer)
1. **Ler o código-fonte da página** (Ctrl+U / Ctrl+S) para achar seletor — é só a casca do app; o modal é desenhado depois. → Medir o DOM renderizado (outerHTML com o modal aberto, ou trecho de console).
2. **Copiar o menu ⋮ pelo DevTools à mão** — ele fecha quando o foco vai para o DevTools. → Trecho de console que abre, copia e fecha.
3. **Ancorar em texto** («Mais opções para», «Excluir», «arquivos») — muda com o idioma da interface. → Estrutura/ARIA primeiro; texto só onde não houver alternativa, e então centralizado e trocável.
4. **Ancorar em classe ou id** (`group/frow`, `base-ui-_r_7c_`) — utilitárias e geradas; mudam a cada build. → `role`, `aria-*`, `data-testid`.
5. **Esperar tempo fixo** entre cliques — animação e render variam. → Esperar o elemento existir (com teto) e falhar alto ao estourar.
6. **Testar exclusão em Projeto real** — é irreversível. → Projeto descartável com arquivos-cobaia.
7. **Salvar HAR ou cabeçalhos** da aba Rede na pasta — carregam cookie e token. → Só método, caminho e status, em captura de tela.
8. **Esperar «Excluir» no menu** — o item se chama «Remover do projeto», e o layout muda sem aviso (dois layouts num mesmo dia). → Medir de novo antes de codar, nunca seletor de memória.
9. **Comparar `textContent` de botão ou item de menu** — os ícones do site são glifos de fonte de uso privado dentro de `aria-hidden` (ex.: `U+E101` antes de «Remover do projeto»), invisíveis no console e no alerta. → Ler o rótulo sem o `aria-hidden` (`visibleLabel`) e montar fixture de teste a partir do outerHTML medido — FIX-001.
10. **Restringir o content script a `/project/*`** — o claude.ai troca de página sem recarregar, e o Chrome só injeta content script em carregamento de página: quem entra no Projeto pela tela inicial ficaria sem a extensão. → Injetar em `claude.ai/*` e conferir a URL no clique (DEC-006).
11. **Confiar que a lista do site fica aberta** — um clique em qualquer coisa fora dela (inclusive na janela da extensão) pode fechá-la. → Reabrir pelo `button[data-quiet-row="context"]` sempre que ela não estiver na tela (`openList()`).
12. **Medir tetos de espera em tempo de relógio** — com a janela minimizada ou a aba em segundo plano, o Chrome desacelera a página e o site demora mais, e o teto estoura sem nada estar errado. → Medir só o tempo com a aba visível (`visibleClock()`) — FIX-002.

## 📁 Arquivos Críticos (não mexer sem contexto)
- `../261017-0707.html` — a única medição real do modal; base de todos os seletores atuais.
- `meta/CEREBRO.md` — comportamento do assistente; a seção «Técnicas específicas» é deste projeto.

## Contexto de Produto
- **Usuário-alvo:** o dono (vários Projetos no claude.ai, inclusive contas gratuitas, ciclo esvaziar → subir versão nova pelo FlatDrop). Talvez outros, se publicado.
- **Dor que resolve:** esvaziar um Projeto virou dezenas de cliques repetitivos.
- **O que é sucesso:** um botão esvazia o Projeto aberto, mostrando antes o que vai sair, sem tocar em mais nada, e para com mensagem clara quando a tela não é a esperada.
- **Requisitos, em ordem:** (1) escopo exato — só arquivos de conhecimento do Projeto na tela; (2) mostrar e confirmar antes; (3) parar no estranho; (4) funcionar em conta gratuita; (5) sobreviver ou falhar alto à próxima mudança de layout; (6) nada sai do navegador; (7) sem dependência pesada.
- **O que deliberadamente NÃO é:** não contorna limite de conta, não automatiza uso do Claude, não toca conversas, Instruções nem outro Projeto, não roda sozinho ao abrir a página, não dispara em rajada.
