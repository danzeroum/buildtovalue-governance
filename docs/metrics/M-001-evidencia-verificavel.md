# Métrica M-001 — Evidência verificável em PRs

- **Tipo:** métrica de integridade (meta-métrica / âncora)
- **Status:** baseline medido
- **Data:** 2026-07-07

## O que mede

Percentual de PRs mergeados que carregam **evidência verificável** do que afirmam:

- **(a)** run de CI verde vinculado, **e**
- **(b)** ao menos um teste que **asserta** o comportamento alegado — não apenas
  compila ou roda.

Um PR mergeado com base só em afirmação ("o agente disse que passou") conta como
**sem evidência**.

## Por que é a métrica-âncora

Todo outro número da governança (autonomia, maturidade, adoção) só é confiável se
os PRs que os sustentam tiverem evidência. Sem M-001, os demais baselines herdam o
risco de teatro. No WSJF: maior custo de atraso pelo menor tamanho de job — por
isso vem primeiro.

## Como medir o baseline *(procedimento — quem roda é o dev)*

1. Listar os PRs mergeados no período.
2. Para cada um, classificar: tem run de CI verde vinculado? tem teste que asserta
   o comportamento?
3. `baseline = (PRs com (a) E (b)) / (total)`. Registrar o valor e a data abaixo.

## Key Result

De baseline → **80%** dos PRs com evidência verificável.
(KR quantitativo e orientado a resultado — não a volume de PRs entregues.)

## Baseline medido

- **Valor: 80% (4/5)** contando PRs docs-only no denominador; **100% (4/4)**
  excluindo-os (não têm comportamento de runtime a assertar).
- **Data:** 2026-07-07 · **Período:** PRs #43–#47 (`danzeroum/mix_btv_code`,
  sessão de incorporação BuildToValue).
- **Evidência por PR** (run de CI + teste que asserta):

  | PR | CI run | Teste que asserta | (a)∧(b) |
  |----|--------|-------------------|:---:|
  | #43 chat | `28888257602` | `push_user_message_ecoa_chat_no_stream_e_enfileira`; `test_chat_message_atravessa_o_mapeamento_proto` | ✅ |
  | #44 docs | `28888270573` | — (docs; sem runtime) | ❌ |
  | #45 contratos | `28888716704` | `persona_fixture_*`; `plan_fixture_*`; `galeria_de_personas_valida_contra_persona_v1` | ✅ |
  | #46 kill-switch | `28889045246` | `emergency_stop_marca_para_publica_erro_e_encerra` (+2) | ✅ |
  | #47 prompt integrity | `28889865015` | `padrao_perigoso_reprova_em_enterprise_mas_so_avisa_em_vitrine` (+4) | ✅ |

- **Caveats (honestidade da métrica-âncora):**
  1. **Categoria:** PRs docs-only não têm comportamento a assertar — decisão de
     portfólio pendente: entram no denominador? (muda 80% ↔ 100%).
  2. **Viés de auto-medição:** os PRs foram autorados e medidos pelo mesmo agente.
     A classificação é auditável (caminho de teste + id de run acima), mas uma
     M-001 rigorosa exige **verificador independente**; e "contém assert" ≠
     "asserta *a* alegação" no rigor máximo (o check estrito relê cada teste).
