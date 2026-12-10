# WO 0009 — Registrar a 0.3.0 validada no site

> **Tipo:** só doc, gravada pelo chat, com hashes conferidos. Não há edição de texto para o Code.
> **Config sugerida:** modelo mais leve · `/effort` baixo.
> **Pré-requisito:** HEAD `7dc49b8` (fix: confirma a confirmacao do site so para o arquivo da vez (DEC-007)).
> **Base:** 5 prints de 10/12 na pasta-pai (conta «Catha», «asehub» 7/7), vistos pelo chat.
> **Canal dos meta:** CHAT — já escritos; esta WO só versiona.
> **Âncoras lidas em:** não se aplica — não edita arquivo existente.

**Arquivos que o chat gravou e esta WO versiona** (`sha1sum` ao gravar):

```
34983bec611d25320d237d14a5c63f1c04ddb44e  meta/STATUS.md
507eb9e827e808b9856a2ee17de35daefc640ead  meta/CHANGELOG.md
2d09c0859fd7a0594ec9f813b8555e565f777510  meta/ROADMAP.md
ab7f2450707ba73c17bea4ecf71cd5d8e4774567  logs/2026-12-10.md
```

## 1. Por que
A 0.3.0 esvaziou o «asehub» (7/7) na conta Free, passando pela confirmação do site. Esta WO registra a validação: CHANGELOG, STATUS (o «Quebrado» da 0.2.1 sai) e ROADMAP (roteiro da F2.2 marcado; a fase segue aberta por causa do ícone). Também registra o log do dia.

## Edição 0 — conferir os hashes
`sha1sum` nos arquivos acima. Diferente: **PARE e reporte**.

## Fora de escopo
- Não alterar código, testes nem outros `meta/`. WO só de doc: sem `npm test`; a rede é o `git diff`.
- `extension/Terra.pdf` (não rastreado) fica de fora e intocado.

## Depois de aplicar — conferência antes do commit
- [ ] `git status --short` mostra:
  - **modificados:** `meta/CHANGELOG.md`, `meta/ROADMAP.md`, `meta/STATUS.md`;
  - **novos:** `logs/2026-12-10.md` e esta WO;
  - **não rastreado, fora do commit:** `extension/Terra.pdf`.
- [ ] `git diff --stat` → 3 arquivos, cerca de 9 inserções e 10 remoções.

## Commit — blocos separados, mensagem SEM acento
```
git add meta logs
```
```
git commit -m "docs: registra o ClearDrop 0.3.0 validado no site (7/7 no asehub)"
```
```
git push
```
