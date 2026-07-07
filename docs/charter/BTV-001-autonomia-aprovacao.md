# Charter BTV-001 — Autonomia e aprovação

- Status: **intenção declarada** (NÃO garantia imposta pelo código)
- Data: 2026-07-07
- Autoridade: decisão de portfólio (CEO)

## Política

Autonomia é permitida para **PROPOR** e **REVISAR**. **APROVAR** e **EXECUTAR**
(merge, deploy, escrita em produção) exigem um humano. Nenhum agente do
portfólio auto-aprova ou auto-executa.

## Conformidade pendente

Ver [`../conformance/BTV-001-cap-autonomia-por-agente.md`](../conformance/BTV-001-cap-autonomia-por-agente.md).
Até o gap fechar no código, este charter é **norma organizacional, não garantia
técnica**. Não afirmar que já está imposto.

## Relação com ADRs (verificado no repo `mix_btv_code` em 2026-07-07)

- **ADR 0006** ("HITL como portão, não executor") e **ADR 0007** ("coordenação
  determinística") são a base: a autonomia real do squad é **por-agente**, e o
  HITL é um portão de aprovação, não um executor.
- **ADR 0021** (não wirear `max_autonomy_level` por-tarefa) permanece válido e
  **ORTOGONAL** — trata de outro eixo (teto por-tarefa, nunca ligado). Este
  charter passa a limitar a autonomia por-agente do ADR 0006/0007.

## Herança

Todo agente do portfólio (Forge/`mix_btv_code`, executagent, orquestradores
futuros) herda este charter em vez de definir seu próprio limite de autonomia.
