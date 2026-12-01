# WO 0008 — Versionar o ClearDrop 0.3.0 (F2.2: confirmação do site, DEC-007)

> **Tipo:** código e docs gravados pelo chat, com hashes conferidos. Não há edição de texto para o Code.
> **Config sugerida:** modelo mais leve · `/effort` baixo (só confere, instala, testa e commita).
> **Pré-requisito:** HEAD `fb08cf3` (docs: registra a medicao da confirmacao do site (F2.2)).
> **Base:** DEC-007 em `meta/DECISIONS.md`; medição em `../referencia/free-261124-observa-confirmacao.md`.
> **Canal dos meta:** CHAT — já escritos; esta WO só versiona.
> **Âncoras lidas em:** não se aplica — não edita arquivo existente.

**Arquivos que o chat gravou e esta WO versiona** (`sha1sum` ao gravar):

```
2767312db672b2cd07513e76b37267d4387fafac  extension/cleardrop.js
0b2a92196b88ed532ab4f3b47c259ebfbeac33d7  extension/ui.js
780d5cecb9c599092db02fb98a31622d99858e9d  extension/manifest.json
d7e7a3753498195c6feaa6edfd694f27ad557d0d  tests/cleardrop.test.js
6a3ebe0c73e813e1410721ddf2d0dd737c9fca9e  tests/fixtures/confirm-limbo.html
646c3287fd2f2dfb779e5ce0e48ee8b5db725e98  package.json
fee1e2a60cee72208be7f7f8b83f1358709ce69d  README.md
6d616360980ecfb117f0c3964589fa9f70641009  meta/DECISIONS.md
cf6420b4457f0bb9bf944fa7f1b4fa46fc4cee6f  meta/CHANGELOG.md
ae7ddce27d6f8a25775d3459e6d1d9f9394f0b12  meta/STATUS.md
a9faacf13f6376f55ee930dbb7804422d10a7e7b  meta/ROADMAP.md
9eeb5280ffef50ba982742512249e59078c2644c  meta/CONTEXT.md
7b2fe4b41440c04c165cac82137f8f685abe62f2  logs/2026-12-01.md
```

## 1. Por que
Desde 06/11 o site pede confirmação a cada remoção, e a 0.2.1 para no primeiro arquivo. A 0.3.0 dá essa confirmação, mas só quando o diálogo é a confirmação do site para o arquivo da vez: um só diálogo novo, `alertdialog`, título exato «Remover <nome>?» e um só botão «Remover arquivo». Qualquer outro diálogo continua parando tudo (DEC-007). A fixture nova é o outerHTML medido em 01/12, sem `class` e `style`. O chat rodou 40 verificações numa cópia, e 7 mutações caíram, cada uma no seu caso: 7b, 7c, 7d, 7e, 7f, 7g e 4.

## Edição 0 — conferir os hashes
`sha1sum` nos arquivos acima. Diferente: **PARE e reporte**.

## Edição 1 — sincronizar o lock e validar (sem edição de texto)
1. `npm install`.
2. `node -p "require('./package-lock.json').packages[''].version"` → `0.3.0`.
3. `node --check extension/cleardrop.js` e `node -e "JSON.parse(require('fs').readFileSync('extension/manifest.json','utf8'));console.log('MANIFEST_OK')"` → `MANIFEST_OK`.
4. `npm test` — esperado: **40 linhas `OK`**, a última `TODOS OK`, saída 0. Conte com `npm test | grep -c '^OK'`. Falha só no 8a, 16a, 11c ou 11e (casos com tempo): rode uma segunda vez e reporte as duas saídas. Outra falha: **PARE**.

## Fora de escopo
- Não alterar `extension/`, `tests/`, `README.md`, `meta/` nem `logs/`.
- `extension/Terra.pdf` (não rastreado) fica de fora do commit e intocado.

## Depois de aplicar — conferência antes do commit
- [ ] `git status --short` mostra:
  - **modificados:** `README.md`, `extension/cleardrop.js`, `extension/manifest.json`, `extension/ui.js`, `package.json`, `package-lock.json`, `tests/cleardrop.test.js`, `meta/CHANGELOG.md`, `meta/CONTEXT.md`, `meta/DECISIONS.md`, `meta/ROADMAP.md`, `meta/STATUS.md`, `logs/2026-12-01.md`;
  - **novos:** `tests/fixtures/confirm-limbo.html` e esta WO;
  - **não rastreado, fora do commit:** `extension/Terra.pdf`.
- [ ] `npm test | grep -c '^OK'` → `40`.

## Commit — blocos separados, mensagem SEM acento
```
git add README.md extension/cleardrop.js extension/ui.js extension/manifest.json tests package.json package-lock.json meta logs
```
```
git commit -m "fix: confirma a confirmacao do site so para o arquivo da vez (DEC-007)" -m "ClearDrop 0.3.0. Desde 06/11 o site pede confirmacao a cada remocao e a 0.2.1 parava no primeiro arquivo. Fixture da confirmacao medida em 01/12; 40 verificacoes."
```
```
git push
```

## Roteiro no site (do dono, depois do push)
1. Em `chrome://extensions`, clique no ↻ do ClearDrop e confira **0.3.0**. Recarregue (F5) as abas do claude.ai.
2. Na conta Free «Catha», crie um Projeto descartável e suba 3 cobaias: `teste-cleardrop.txt` e mais dois arquivos quaisquer. **Nunca um Projeto real.**
3. Clique no ícone → a janela lista 3 → **Remover**. Esperado: a caixa «Remover <arquivo>?» do site pisca e fecha sozinha a cada arquivo, e a janela termina em **Pronto**, com 3 removidos e o rodapé em 0.
4. Se parar: anote a mensagem inteira da janela (é ela que diz qual conferência falhou) e tire um print.
