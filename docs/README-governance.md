# BuildToValue Governance — Índice organizacional

Governança do **portfólio** BuildToValue. Distingue três coisas que a governança
séria não pode misturar:

- **Registro** (ADRs) — decisões técnicas, com um dono canônico por decisão.
- **Política** (charters) — lei de portfólio que o CEO cria.
- **Prova** (conformance) — evidência de que o código cumpre a política, com o
  gap explícito enquanto não cumpre.

Complementa o `GOVERNANCE.md` (middleware de governança de runtime, na raiz);
aqui mora a governança **organizacional**, não a de execução.

## Charters (política)

| Id | Tema | Status |
|----|------|--------|
| [BTV-001](charter/BTV-001-autonomia-aprovacao.md) | Autonomia e aprovação | intenção declarada |

## Conformance (prova de que o código cumpre a política)

| Charter | Gap técnico | Status |
|---------|-------------|--------|
| [BTV-001](conformance/BTV-001-cap-autonomia-por-agente.md) | Capar autonomia por-agente (`ProgressiveAutonomyManager`) | pendente / não conforme |

## Métricas

| Id | O que mede | Status |
|----|-----------|--------|
| [M-001](metrics/M-001-evidencia-verificavel.md) | % de PRs mergeados com evidência verificável | baseline medido (80% / 100%) |

## ADRs (referenciados, não copiados)

Ver [`adr/README.md`](adr/README.md). Regra: **um dono por decisão.** O ADR
canônico vive no repo onde a decisão foi tomada; aqui guardamos só o índice
curado dos que são (ou viram) lei de portfólio, apontando para o canônico.
Promoção — mover o canônico para cá — só quando o ADR deixar de ser específico
da ferramenta e virar lei do portfólio.

## Regra de origem

Nenhum arquivo aqui carimba um fato de código como "verificado" sem que alguém
o tenha lido no repo real. Conformance só vira "conforme" após prova no código,
nunca por relato. Esta é a régua "Nada Fake" aplicada à própria governança.
