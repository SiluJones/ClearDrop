# CHANGELOG

> Formato [Keep a Changelog](https://keepachangelog.com/pt-BR/) + [SemVer](https://semver.org/lang/pt-BR/). Entradas novas no topo.

## [0.5.0] — 2026-12-12
> Validada no site em 12/12. O «Conferir» passou no «asehub» (conta Free «Catha», 4/4). A recusa no layout com «Selecionar» (conta Pro «João», Projeto «Aevum») baixou um diagnóstico de 25 KB com o modal, sem `class` nem `style`.

### Adicionado
- Diagnóstico na parada (F3, DEC-010): cada parada guarda uma foto do nó que a explica (menu, diálogo, modal ou linha), sem `class`, `style` nem o desenho dos SVG, tirada na hora. A janela oferece **Baixar diagnóstico** (`.md`), e o Console tem `ClearDrop.diagnostic()`. Parada a pedido não gera diagnóstico.
- **Conferir** na janela (`ClearDrop.check()`): confere a lista, o layout, o rodapé e o menu ⋮ do primeiro arquivo, que é aberto e fechado com Escape. Não remove nada.
- Testes 21–24: 55 verificações. Seis mutações derrubadas, uma por garantia nova.

## [0.4.0] — 2026-12-11
> Conferida na barra do Chrome em 11/12 (print): a gota coral aparece no lugar do «C» genérico.

### Adicionado
- Ícone próprio: uma gota coral com «×» branco, em PNG de 16, 32, 48 e 128 px em `extension/icons/`. O `manifest.json` ganha `icons` e `action.default_icon`. Na barra, o ClearDrop deixa de ser o «C» genérico que se confundia com outra extensão do dono.

## [0.3.0] — 2026-12-01
> Validada na conta Free em 10/12: o «asehub» (conta «Catha») esvaziou 7/7, passando pela confirmação do site.

### Corrigido
- 0.3.0: desde 06/11 o site pede confirmação a cada remoção, e a 0.2.1 parava no primeiro arquivo com «Apareceu um diálogo inesperado». O ClearDrop agora confirma, mas só quando o diálogo é a confirmação do site para o arquivo da vez: título «Remover <nome>?» e botão «Remover arquivo». Qualquer outro diálogo continua parando tudo (DEC-007).
### Adicionado
- Fixture da confirmação medida em 01/12 (`tests/fixtures/confirm-limbo.html`). Casos novos: 4b (o site sem confirmação) e 7a–7g (fixture, outro arquivo, outro botão, outro `role`, dois diálogos, confirmação que não fecha, diálogo depois de confirmar). São 40 verificações.
### Modificado
- Os textos da janela, do Console e do README dizem que o ClearDrop confirma no site.

## [0.2.1] — 2026-10-20
> Validada na conta Free: o «asehub» terminou (14 arquivos) com a janela minimizada por um tempo.

### Corrigido
- 0.2.1: com a janela minimizada (ou a aba em segundo plano), a remoção parava com «A lista não terminou de recarregar em 20000 ms» — os tempos de espera agora só contam com a aba visível (FIX-002).
### Adicionado
- Testes 11c/11e (aba oculta) e 11d (arquivo do Projeto com nome começando por «_»): 32 verificações.
- Prints da janela no README (`docs/img/`).

## [0.2.0] — 2026-10-20
> Validada na conta Free: roteiro 5/5.

### Adicionado
- 0.2.0: extensão do Chrome (`extension/`). Clique no ícone → a lista abre sozinha → janela com nome, contagem e lista → Cancelar/Remover → progresso com Parar → resultado (DEC-006).
- O núcleo abre a lista de arquivos se estiver fechada e a reabre se fechar no meio.
- `README.md` com instalação e uso.
- Testes: 20 casos, 29 verificações — janela, abrir/reabrir, Projeto vazio, execução dupla, nome com HTML, caractere invisível literal.
### Modificado
- O núcleo mudou de `src/cleardrop.js` para `extension/cleardrop.js`; `run()` aceita `confirm`, `onProgress` e `notify` e devolve um resultado; `scan()` ficou assíncrono.
### Removido
- `src/` (o núcleo vive em `extension/`).

## [0.1.1] — 2026-10-19
> Primeira versão que funciona no site real: esvaziou um Projeto de 6 arquivos na conta Free. O 0.1.0 nunca removeu nada (FIX-001).

### Corrigido
- 0.1.1: o item «Remover do projeto» era recusado por causa do glifo do ícone (`U+E101`) no texto do menu; rótulos agora são lidos sem o que é `aria-hidden` — FIX-001.
- Testes montam o menu a partir do outerHTML medido (`tests/fixtures/menu-limbo.html`) e cobrem o glifo (caso 1b).
### Adicionado
- `src/cleardrop.js` 0.1.0: `scan()` (ensaio), `run()` (remoção com confirmação digitada, paradas de segurança, retomada) e `stop()`; recusa no layout com «Selecionar».
- `tests/cleardrop.test.js` + fixture do modal real; `npm test` com jsdom (DEC-005).
- Documentação de contexto preenchida (CONTEXT, SPEC, STATUS, DECISIONS DEC-001..003, IDEAS, ROADMAP, GLOSSARY, HISTORY) e log de 2026-10-17.
- Mapeamento do modal «Arquivos» a partir do outerHTML real (CONTEXT, seção crítica).
- Análise `meta/analises/261017-ANALISE-forma-e-seletores.md` e o modelo `_TEMPLATE.md`: menu ⋮ medido, exclusão em lote nativa redescoberta, seletores tabelados.
- DEC-004: escopo restrito ao layout «limbo», em trecho de console; DEC-002 superada.
### Modificado
- Placeholders do kit trocados por ClearDrop (README, Instruções, CLAUDE.md); `.gitignore` passa a ignorar HAR, `.env` e zips.
