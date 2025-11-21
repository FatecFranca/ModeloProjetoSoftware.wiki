# Boas Práticas (SPEC KIT + Ágil)

## Escopo
- Quebre por user stories independentes (P0/P1/P2) com testes próprios.
- Evite specs > 5.000 linhas; divida features.

## Tempo/Kanban
- Limite WIP; visualize fases (Setup/Fundação/US/Polish).
- Checkpoints claros ao fim de cada fase (tasks.md).

## Custos/Valor
- Priorize P0 com maior impacto (US1). Documente trade-offs.

## Riscos
- Liste riscos e mitigação em spec; revise por fase.

## Comunicação
- Use clarifications e issues para decisões; referencie spec/plan/tasks.

## RH/Colaboração
- Tarefas paralelas marcadas [P]; evitar conflito no mesmo arquivo.

## Aquisições
- Para dependências externas (gh CLI, ajv), documente fallback e skips seguros.

## Qualidade
- Testabilidade: requisitos claros, NFR mensuráveis; analyze score ≥7/10.
- Observabilidade: logs estruturados + tempos p95 por comando.

## Legado
- Conteúdo PMBOK/RUP referenciado no [Legacy-Map](Legacy-Map) e [Apendice-PMBOK](Apendice-PMBOK).
