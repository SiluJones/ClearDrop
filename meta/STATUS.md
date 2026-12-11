# STATUS.md — Estado Atual

> Arquivo **rolante**: só o AGORA. Resolvido sai daqui; médio prazo mora no ROADMAP.

---

## Versão Atual
**0.3.0** — 2026-12-01 (`7dc49b8`) — confirma a confirmação do site só para o arquivo da vez (DEC-007). **Validada em 10/12** na conta Free: «asehub» 7/7.

**Método C (DEC-008) — alarme:** erros que chegaram a commit: 0 · WOs seguidas paradas por conteúdo: 0.

## ✅ Funcionando
- Extensão 0.3.0 [prints de 10/12 vistos pelo chat]:
  - ícone → janela com a lista e Cancelar/Remover → confirma no site arquivo a arquivo → progresso → «Pronto»;
  - continua com a janela minimizada, só mais devagar (validado na 0.2.1; não refeito na 0.3.0);
  - recusa no layout com «Selecionar».
- `npm test`: 40 OK na 0.3.0, com 7 mutações derrubadas (medido pelo chat em 01/12).

## 🔧 Em Progresso
- **Merge do KCM v1.172.0:** fusão gravada pelo chat em 11/12 e versionada pela wo0010. **Só fecha quando o dono colar o `INSTRUCOES-DO-PROJETO.md` fundido no painel** (ver Backlog). Depois disso, a pasta do pacote vai para `../notas-arquivadas/`.
- **Ícone próprio:** pedido do dono em 06/11 (o «C» genérico colide com outra extensão dele); desenho em aberto.

## ❌ Quebrado / Com Problema
- `extension/Terra.pdf` (4,8 MB) está não rastreado DENTRO da pasta que o Chrome carrega, desde 21/10; o dono decide (recomendação do chat: tirar de `extension/`).

## 📋 Backlog (curto prazo — itens acionáveis)
- [ ] Dono decide `extension/Terra.pdf`.
- [ ] Dono decide sobre a pausa mais curta entre arquivos (IDEAS, 21/10; sem resposta até 24/11).
- [ ] **Dono cola o `INSTRUCOES-DO-PROJETO.md` fundido no painel do Projeto** (Projeto → Instruções) e confirma. Até lá, o chat lê o texto velho (o painel ainda diz «# Projeto: [NOME]»).

## 💬 Última conversa
**2026-12-11** — Merge do KCM v1.172.0 (o projeto estava na v1.126.0). CEREBRO e Instruções fundidos com o pacote de base; GUIA-DO-KIT novo; skills, molde de WO, modelo de análise e LOG-TEMPLATE do pacote. Método C adotado (DEC-008); licença MIT (DEC-009). Vai pela wo0010; fecha quando o painel for recolado.

**2026-12-10** — wo0008 aplicada (`7dc49b8`, empurrada, 40 OK). 0.3.0 validada na conta «Catha»: o «asehub» esvaziou 7/7 passando pela confirmação do site, até «Pronto» e «0 arquivo» [5 prints de 10/12]. Falta o ícone para fechar a F2.2.

**2026-12-01** — Confirmação do site medida (conta «Catha»). O dono decidiu que o ClearDrop confirma só o arquivo da vez (DEC-007). Núcleo 0.3.0 com fixture medida, 40 verificações e 7 mutações; vai pela wo0008.

**2026-11-24** — Fecho da conversa longa (17/10–24/11), com handoff em `../261124-HANDOFF-BRIEF.md`. Registrados: a confirmação do site que parou o ClearDrop (06/11), o pedido de ícone, o `Terra.pdf`, o template-update do KCM e as decisões do dono de 21/10 — os prints do README ficam no GitHub; o projeto estava em manutenção [relatado pelo dono].

**2026-10-21** — wo0006 aplicada pelo Code (`b7514ca`, empurrada): 6 hashes conferidos, registro da 0.2.1 versionado. Sobrou `extension/Terra.pdf` não rastreado (fora da WO, intocado); dono decide se fica ou sai.

**2026-10-20 (4ª)** — wo0005 aplicada (`2f2c968`) e `/wrap` do Code (`e0dc674`). Roteiro minimizado no «asehub»: 3/3, terminou os 14 arquivos. 0.2.1 cortada no CHANGELOG. O projeto cumpre o objetivo; próximos passos em aberto.

**2026-10-20 (3ª)** — wo0005 aplicada pelo Code (`2f2c968`, empurrada): 14 hashes conferidos, lock 0.2.1, 32 OK.
