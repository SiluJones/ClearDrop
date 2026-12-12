# ANALISE — F3: robustez diante da próxima mudança do site

> **Status:** Implementada em 2026-12-12 (0.5.0, validada no site) — decidida no mesmo dia → DEC-010
> **Data:** 2026-12-11

> Análise é para quando a pergunta ainda é do dono. Se ele já decidiu o QUÊ, isto não é análise:
> é decisão registrada + ordem de trabalho. E se a leitura derrubar a premissa que disparou tudo,
> PARE — o achado técnico vai para as armadilhas da ordem de trabalho, não volta como pergunta.

## Problema

O objetivo da F3 no ROADMAP é «sobreviver à próxima mudança de layout ou falhar alto». A metade «falhar alto» **já existe**: em todas as mudanças do site, o ClearDrop parou sem remover às cegas. O que dói é o **tempo entre a parada e a correção**. Hoje, cada mudança exige:
1. o dono perceber, tirar print e contar ao chat;
2. o chat escrever um guia de medição sob medida, com um trecho de console;
3. o dono rodar o guia num Projeto descartável e trazer o `.md`;
4. o chat corrigir o núcleo, testar e entregar a WO;
5. o dono validar no site.

Na quebra de 06/11, o ciclo levou **34 dias** até a 0.3.0 ser validada (06/11 → 10/12). Nesse período o ClearDrop ficou inútil. Parte da demora foi a pausa do próprio projeto, mas os passos 2 e 3 custam um ida-e-volta inteiro a cada mudança. Se nada for feito, a próxima mudança repete o ciclo.

## Restricoes / o que foi medido

- **Mudanças do site desde 17/10** [CONTEXT, seção crítica; HISTORY §3; DECISIONS]:
  - 17/10: layout novo com «Selecionar», no mesmo dia do primeiro (DEC-004);
  - 18/10: três estados de interface convivendo, um por conta;
  - 19/10: o glifo `U+E101` no rótulo do menu (FIX-001);
  - 06/11: a confirmação «Remover <arquivo>?» (DEC-007).

  São quatro em menos de dois meses, e nenhuma foi anunciada.
- **Guias de medição escritos sob medida:** 4 [listagem da pasta-pai: `261017-GUIA-MEDIR-MENU`, `261018-GUIA-OBSERVAR-REMOCAO`, `261019-GUIA-MEDIR-ABRIR-LISTA`, `261124-GUIA-OBSERVAR-CONFIRMACAO`]. Cada um trazia um trecho de console que baixava um `.md` com o outerHTML do que apareceu.
- **Paradas previstas no núcleo:** 22 chamadas a `fail(` em `extension/cleardrop.js` [`grep -c 'fail(' extension/cleardrop.js`]. Cada uma diz em português o que falhou, mas **nenhuma guarda o DOM** que a fez parar.
- **O ensaio (`scan()`) já existe**, mas só no Console: confere a lista e o rodapé, não o menu nem a confirmação, e a janela da extensão não o oferece.
- **Forma D** (repetir a requisição interna): o gatilho do IDEAS («volta quando A/B quebrarem por layout duas vezes») **foi atingido** (19/10 e 06/11). Mas os dois motivos do adiamento continuam de pé: a interface é interna e não documentada, e os termos de uso não foram lidos. A F4, que lê os termos, foi adiada pelo dono em 11/12.
- **Sem permissão extra:** a extensão só roda em `claude.ai/*`, e nada sai do navegador (requisito 6, DEC-006).

## Opcoes consideradas

**A. Diagnóstico embutido na parada.** Quando o núcleo para, ele guarda o que viu naquele instante: o outerHTML do menu, do diálogo novo ou do modal, sem `class` e sem `style`, como as fixtures. A janela de erro ganha um botão «Baixar diagnóstico», que gera um `.md` com a mensagem, o passo, a versão e o HTML. Esse arquivo **substitui os passos 2 e 3**: a medição sai da própria parada, no instante certo, que é o que os observadores tentavam capturar. Custo: médio (guardar o nó em cada `fail` relevante; o botão na `ui.js`; testes). Risco: o `.md` contém nomes de arquivos do Projeto. É um download local que o dono escolhe fazer, e nada sai sozinho.

**B. Autodiagnóstico antes de remover.** Expandir o ensaio para conferir cada âncora de `SELECTORS` e relatar qual falhou («achei o modal, não achei o menu do arquivo 1»), e expô-lo na janela como «Conferir». Abrir o menu do primeiro arquivo e fechá-lo com Escape não remove nada. Isso é a ideia de 17/10 do IDEAS. Custo: baixo a médio. Limite: não enxerga a confirmação, que só aparece depois de «Remover do projeto», e foi justamente ela que quebrou em 06/11.

**C. Tolerar variantes conhecidas.** Por exemplo, aceitar a confirmação também com `role="dialog"`, ou rótulos em inglês. **Descartada:** cada tolerância é um palpite sobre uma mudança que ainda não aconteceu, e afrouxa justamente a guarda que impediu o clique às cegas. O teste 7f existe para barrar isso.

**D. Forma D (requisição interna).** **Descartada para a F3:** depende de uma interface interna que também muda sem aviso, troca uma quebra visível por uma silenciosa e exige ler os termos de uso, que ficaram para a F4, adiada pelo dono. O gatilho foi atingido; a decisão é manter adiada, com outro gatilho (abaixo).

**E. Não fazer nada.** O ClearDrop já falha alto. Mas o ciclo de 34 dias mostra que «falhar alto» sem «medir na hora» deixa a ferramenta inútil por semanas.

## Recomendacao

**A, e B no que for barato.** A ataca o custo real, que é o ida-e-volta da medição. A parada já acontece no instante certo, e só falta ela guardar o que viu. B complementa, mas só pela metade, porque não vê a confirmação; vale a parte que reaproveita o `scan()` e a põe na janela. C e D ficam de fora pelos motivos acima. Para D, o gatilho novo no IDEAS fica assim: «volta quando A não bastar para corrigir uma quebra em um dia».

Forma de entrega sugerida: uma versão 0.5.0, com:
- o diagnóstico na parada (A) e o botão na janela;
- o «Conferir» na janela (B);
- testes que provam que cada parada relevante produz o diagnóstico com o HTML certo, com mutação.

## Riscos

- **Privacidade:** o diagnóstico leva nomes de arquivos e o nome do Projeto. Mitigação: só por clique do dono, só download local, e o arquivo diz isso no topo.
- **Tamanho:** o outerHTML do modal com 100+ arquivos passa de 100 KB. Mitigação: guardar o modal só quando ele é o problema; nos outros casos, só o nó novo.
- **Falso conforto do «Conferir»:** passar no B não garante que a remoção passe, porque a confirmação não é vista. A janela precisa dizer isso.
- **Sinal cedo de que A não basta:** se o próximo diagnóstico não trouxer o nó que mudou (por exemplo, a mudança está num passo sem `fail` próprio), revisar onde o núcleo guarda o DOM.

## Ponto de decisao

Seguimos com **A (diagnóstico na parada) + B (botão «Conferir»)** numa 0.5.0, mantendo a forma D adiada com o gatilho novo?
