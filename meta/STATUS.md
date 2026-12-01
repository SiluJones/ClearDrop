# STATUS.md — Estado Atual

> Arquivo **rolante**: só o AGORA. Resolvido sai daqui; médio prazo mora no ROADMAP.

---

## Versão Atual
**0.3.0** — 2026-12-01 (wo0008) — confirma a confirmação do site só para o arquivo da vez (DEC-007). **Falta validar no site** (roteiro da wo0008). A 0.2.1 está parada desde 06/11.

## ✅ Funcionando
- Extensão 0.2.1, **até 05/11**; a 0.3.0 trata a confirmação nova, mas ainda não rodou no site:
  - ícone → abre a lista sozinho → janela com Cancelar/Remover → progresso com Parar → «Pronto»;
  - continua com a janela minimizada, só mais devagar;
  - recusa no layout com «Selecionar».
- `npm test`: 40 OK na 0.3.0, com 7 mutações derrubadas (medido pelo chat em 01/12).

## 🔧 Em Progresso
- **F2.2 — confirmação do site:** medida em 01/12 e tratada na 0.3.0 (DEC-007). Falta o roteiro na conta Free.
- **Ícone próprio:** pedido do dono em 06/11 (o «C» genérico colide com outra extensão dele); desenho em aberto.

## ❌ Quebrado / Com Problema
- **0.2.1 não remove nada desde 06/11:** o site abre «Remover <arquivo>? / Essa ação não pode ser desfeita.» e o ClearDrop para. A correção é a 0.3.0, ainda não validada no site.
- `extension/Terra.pdf` (4,8 MB) está não rastreado DENTRO da pasta que o Chrome carrega, desde 21/10; o dono decide (recomendação do chat: tirar de `extension/`).

## 📋 Backlog (curto prazo — itens acionáveis)
- [ ] Dono roda o roteiro da 0.3.0 na conta Free (wo0008, «Depois de aplicar»).
- [ ] Dono decide `extension/Terra.pdf`.
- [ ] Dono decide sobre a pausa mais curta entre arquivos (IDEAS, 21/10; sem resposta até 24/11).
- [ ] Template-update do KCM v1.162.1 chegou em 24/11 (`../261124-kcm-update-dev-v1.162.1/`): merge pendente. O pacote fica na pasta-pai até o merge fechar.

## 💬 Última conversa
**2026-12-01** — Confirmação do site medida (conta «Catha»). O dono decidiu que o ClearDrop confirma só o arquivo da vez (DEC-007). Núcleo 0.3.0 com fixture medida, 40 verificações e 7 mutações; vai pela wo0008.

**2026-11-24** — Fecho da conversa longa (17/10–24/11), com handoff em `../261124-HANDOFF-BRIEF.md`. Registrados: a confirmação do site que parou o ClearDrop (06/11), o pedido de ícone, o `Terra.pdf`, o template-update do KCM e as decisões do dono de 21/10 — os prints do README ficam no GitHub; o projeto estava em manutenção [relatado pelo dono].

**2026-10-21** — wo0006 aplicada pelo Code (`b7514ca`, empurrada): 6 hashes conferidos, registro da 0.2.1 versionado. Sobrou `extension/Terra.pdf` não rastreado (fora da WO, intocado); dono decide se fica ou sai.

**2026-10-20 (4ª)** — wo0005 aplicada (`2f2c968`) e `/wrap` do Code (`e0dc674`). Roteiro minimizado no «asehub»: 3/3, terminou os 14 arquivos. 0.2.1 cortada no CHANGELOG. O projeto cumpre o objetivo; próximos passos em aberto.

**2026-10-20 (3ª)** — wo0005 aplicada pelo Code (`2f2c968`, empurrada): 14 hashes conferidos, lock 0.2.1, 32 OK.
