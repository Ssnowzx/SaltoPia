# 07/10/2026 — Desempenho do hub e do modo a pé

| | |
| --- | --- |
| Ferramenta | Claude Code (IA da Anthropic, no terminal) |
| Modelos registrados nos commits | Claude Opus 5.5 |
| Sessão | `4fef3dc8` |
| Demandas | 5 |
| Commits feitos pela IA | 7 |
| Changes OpenSpec (plano escrito antes do código) | [`speed-up-the-hub`](../../openspec/changes/speed-up-the-hub/) |

## O que a IA entregou

- O personagem escolhido depois de outro voltou a mexer as pernas.
- Entrar no modo a pé pela primeira vez deixou de congelar a tela (cerca de 1 s).
- Árvores distantes desenhadas numa forma simples, um esqueleto só por morador e sombras menores nos níveis de qualidade baixos.
- Medido em build de produção: o nível alto passou de 46 para 60 quadros por segundo com vsync, e de 34 para 48 com a CPU limitada a um quarto.

## Demandas e respostas, em ordem

Cada demanda está transcrita **exatamente como foi digitada**, sem correção. `[Image #N]` marca uma captura de tela enviada junto; as imagens não ficam guardadas no histórico. Depois de cada demanda vêm os commits que a IA fez em seguida, que são a parte da resposta que ficou registrada.

**20:32** · _comando `/model`: troca do modelo de IA usado na sessão_

**20:34** · Demanda

> quero que vc otimize o sistema, o modo apé por exemplo quando vc entra a primeira vez ele fica travado o perssonagem nao mexe as pernas, e muito lento. eu tenho que sqir e entrar de novo no modo apé para destravar. e tbm em pc mais fraco fica super lento.

**21:11** · Demanda

> vou ficar sem internet por um momento

**21:29** · Demanda

> pode voltar

**22:31** · Demanda

> certo atualize tudopor aqui entao specs docs, e faca o commit push na main do github

**Resposta registrada — commits feitos pela IA:**

- [`3ebbbe1`](https://github.com/Ssnowzx/SaltoPia/commit/3ebbbe1) docs: specify the speed-up of the hub (speed-up-the-hub)
- [`1234b55`](https://github.com/Ssnowzx/SaltoPia/commit/1234b55) fix: give each walking character its own animation mixer (speed-up-the-hub)
- [`a3ac2d5`](https://github.com/Ssnowzx/SaltoPia/commit/a3ac2d5) fix: prepare the walk world and its route grid in idle slices (speed-up-the-hub)
- [`da816a0`](https://github.com/Ssnowzx/SaltoPia/commit/da816a0) perf: draw distant trees in a simpler form of themselves (speed-up-the-hub)
- [`b7e05e1`](https://github.com/Ssnowzx/SaltoPia/commit/b7e05e1) perf: move each townsperson's parts with one skeleton (speed-up-the-hub)
- [`54dd557`](https://github.com/Ssnowzx/SaltoPia/commit/54dd557) perf: shrink the shadow map and drop multisampling on lower tiers (speed-up-the-hub)
- [`14ff30d`](https://github.com/Ssnowzx/SaltoPia/commit/14ff30d) docs: record the measurements, the decisions and the requirements (speed-up-the-hub)

**22:39** · Demanda

> fiz o deploy [Image #1]
