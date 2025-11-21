# Guia Rápido

## Setup (5 min)
- Verificar `gh auth status`; instalar gh se faltar.
- Exportar `SPECIFY_FEATURE="1-speckit-framework"` se não estiver em branch git.
- Rodar `/speckit.init` (ou scripts locais) para criar `.specify/` e `specs/`.

## Primeira spec (15 min)
- `/speckit.specify "Sistema de login"`
- Refinar com `/speckit.clarify 1` e remover ambiguidades.
- Checar qualidade com `/speckit.analyze 1`.

## Plano e tarefas (10 min)
- `/speckit.plan 1` → gera plan/research/data-model/quickstart/contracts.
- `/speckit.tasks 1` → gera tasks.md/json; validar contra tasks.schema.
- `/speckit.taskstoissues 1` (opcional) para criar issues.

## Implementação (opcional neste fluxo)
- `/speckit.checklist 1` e `/speckit.implement 1` para guiar execução.

## Dicas
- Use dry-run/help nos scripts bash/ps.
- Mantenha spec < 5.000 linhas; tasks.json <= 500 tasks.
