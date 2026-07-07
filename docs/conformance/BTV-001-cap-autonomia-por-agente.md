# Conformance BTV-001 — Capar autonomia por-agente

- Charter: [BTV-001](../charter/BTV-001-autonomia-aprovacao.md)
- Status: **pendente / NÃO conforme** (gap aberto)

## O gap (verificado em `mix_btv_code:forge_squad/hitl.py`, 2026-07-07)

`ProgressiveAutonomyManager` decide autonomia por **AGENTE** via trust score:

- Níveis (`hitl.py:38-45`): `0=full_human_control, 1=human_approval_critical,
  2=human_notification, 3=full_autonomy`.
- `_needs_human_approval` retorna `False` no **nível 3** (`hitl.py:118-124`): o
  agente passa o portão **sem** humano.
- Score inicial `0.5` → **nível 1** (`hitl.py:53-61`: `<0.4→0, <0.6→1, <0.8→2,
  senão 3`) — um agente novo **sempre** pede humano. Nível 3 exige score `≥ 0.8`,
  o que leva **~15 sucessos** consecutivos (`+0.02` por sucesso, `-0.1` por
  falha; `hitl.py:109-116`). Alcançável — logo o charter é **lei nova**, não
  "manter o ADR 0021".
- Nuance (ADR 0006): `execute_with_autonomy` é só o **portão** de aprovação do
  plano, não um executor. "Auto" no nível 3 = **auto-aprovação do gate sem
  humano**, que é exatamente o que o BTV-001 proíbe.

> Correção de honestidade: uma iteração anterior (chat) disse "0.5 → nível 2".
> A leitura do código corrige para **nível 1**. Registrado para que o número
> errado não cristalize.

## Critério de conformidade (o que fecha o gap)

Para ações classe **aprovar/executar**, `_needs_human_approval` deve retornar
`True` **INDEPENDENTEMENTE** do nível/trust — um **piso irredutível** que o
nível 3 nunca perfura. Só então este arquivo pode mudar para "conforme" — e
**somente após verificação no código real**, nunca a partir de relato.

## Status atual

**NÃO conforme** — o nível 3 ainda dispensa humano. Charter BTV-001 vale como
norma organizacional até este gap fechar.
