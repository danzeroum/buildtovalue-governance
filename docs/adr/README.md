# ADRs — índice curado (por referência)

Um dono por decisão. Estes ADRs são **lei de portfólio** (ou base dela), mas o
texto canônico vive no repo onde a decisão foi tomada — aqui só o ponteiro, para
não criar cópias que divergem no primeiro edit.

| ADR | Título | Canônico | Relação com o portfólio |
|-----|--------|----------|--------------------------|
| 0006 | HITL como portão, não executor | `danzeroum/mix_btv_code:docs/adr/0006-planejamento-real-e-hitl-como-portao.md` | Base do charter BTV-001 |
| 0007 | Orquestrador: coordenação determinística, avaliador honesto | `danzeroum/mix_btv_code:docs/adr/0007-orquestrador-como-coordenacao-deterministica.md` | Base do charter BTV-001 |
| 0021 | Não wirear `max_autonomy_level` por-tarefa | `danzeroum/mix_btv_code:docs/adr/0021-autonomia-progressiva-escopo-fase-7.md` | Ortogonal ao BTV-001 (outro eixo de autonomia) |

## Promoção

Quando um ADR deixar de ser específico da ferramenta e virar de fato lei do
portfólio, **promova-o**: mova o texto canônico para `docs/adr/` aqui e deixe um
ponteiro no repo de origem. Enquanto isso, referência apenas.

## Novos ADRs de portfólio

Decisões que nascem já como lei de portfólio (não de uma ferramenta) usam o
[`0000-template.md`](0000-template.md) e nascem canônicas aqui.
