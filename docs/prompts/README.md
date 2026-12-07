# Registro dos prompts de IA

Esta pasta guarda **todas as demandas feitas à IA** no desenvolvimento do Saltopia e **o que
a IA entregou em resposta**, como pedido na orientação de entrega: o que foi pedido à IA para
gerar funcionalidades, corrigir defeitos e verificar o código, com a pergunta e a resposta.

A IA foi a ferramenta. As demandas definem o que foi feito: em cada sessão está o que se
pediu, as correções apontadas em capturas de tela e as decisões ("não é praia, é rio",
"remova o trem", "não quero as mesmas cores do site referência").

## Sessões

| Data | Sessão | Demandas | Commits | Changes OpenSpec |
| --- | --- | ---: | ---: | --- |
| 14–15/09/2026 | [Criação do hub 3D, das páginas e da primeira documentação](2026-09-14-build-the-hub.md) | 53 | 40 | `add-serranopolis-experience` |
| 17/09/2026 | [Rodar o app na máquina local](2026-09-17-run-locally.md) | 1 | 0 | — |
| 24/09/2026 | [Realismo do cenário, modo a pé e moradores](2026-09-24-realism-and-walk-mode.md) | 10 | 7 | `elevate-world-realism`, `add-walking-character`, `add-living-townsfolk` |
| 28/09/2026 | [Páginas dos lugares, paleta própria, concurso e documentação nos padrões](2026-09-28-place-pages-and-docs.md) | 10 | 21 | `elevate-place-pages`, `adopt-night-palette`, `add-contest-invitation`, `document-the-product` |
| 07/10/2026 | [Desempenho do hub e do modo a pé](2026-10-07-speed-up-the-hub.md) | 5 | 7 | `speed-up-the-hub` |
| 07/12/2026 | [Conferência da entrega contra as regras do professor](2026-12-07-delivery-check.md) | 1 | — | — |

Os 75 commits do projeto até 07/10/2026 aparecem nessas sessões, cada um depois da demanda
que o precedeu.

## Ferramentas de IA usadas

| Ferramenta | Para quê | Onde está o registro |
| --- | --- | --- |
| **Claude Code** (Anthropic), modelos Claude Opus 5, Opus 5.5 e Fable 5.1 | Planejar (specs OpenSpec), programar, corrigir, documentar e fazer os commits | Esta pasta |
| **Grok** (xAI) | Gerar as fotografias das páginas: heróis, experiências, galerias, cardápios e concurso | Os prompts estão em [`../image-prompts.md`](../image-prompts.md) e o processo em [`../grok/README.md`](../grok/README.md). As respostas são as imagens em `web/public/images/` |

## Como ler a resposta da IA

Cada sessão tem três partes que respondem à demanda:

1. **O que a IA entregou**: o resumo, conferido contra o [`CHANGELOG.md`](../../CHANGELOG.md).
2. **Os commits** listados logo depois de cada demanda, com link para o diff no GitHub.
3. **As changes OpenSpec** em [`openspec/changes/`](../../openspec/changes/): a proposta, as
   specs, o design e as tarefas que a IA escreveu **antes** de programar, a partir da demanda.

## Como foi coletado, e o que ficou de fora

- As demandas saem do histórico de prompts do Claude Code (`~/.claude/history.jsonl`) e estão
  transcritas **sem nenhuma correção**, com erros de digitação e tudo.
- Os commits saem do `git log` e ficam com a sessão em que foram feitos.
- **O texto das respostas da IA na conversa não foi preservado.** O Claude Code apaga as
  conversas da máquina depois de 30 dias, e as sessões de setembro e outubro já tinham sido
  apagadas quando este registro foi montado. O que a IA produziu continua registrado nos
  commits, nas changes OpenSpec e no changelog.
- As capturas de tela enviadas junto com as demandas aparecem como `[Image #N]`. O histórico
  guarda só o texto.
- Os comandos `/model` aparecem porque mostram a troca do modelo de IA usado na sessão.
