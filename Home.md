# Home - SPEC KIT Framework

Bem-vindo ao wiki modernizado do ModeloProjetoSoftware. Aqui você encontra comandos e práticas para trabalhar com o SPEC KIT (ou, na ausência dele, práticas ágeis consolidadas).

## Por onde começar
1) Leia o [Guia Rápido](Guia-Rapido) e rode `/speckit.init` (ou configure SPECIFY_FEATURE).
2) Crie a primeira spec com `/speckit.specify "<descrição>"`, refine com `/speckit.clarify` e valide com `/speckit.analyze`.
3) Converta para plano/tarefas com `/speckit.plan` e `/speckit.tasks`.
4) Gere issues e siga checklist/implementação com `/speckit.taskstoissues`, `/speckit.checklist`, `/speckit.implement`.

## Diferenças vs PMBOK/RUP
- Enfoque iterativo e enxuto (WHAT/WHY antes de HOW).
- Automação por comandos e templates versionados.
- Rastreabilidade spec → plan → tasks → issues → wiki.
- Observabilidade mínima: logs estruturados + tempos p95 por comando.

## Estrutura
- Comandos detalhados: veja pasta [Comandos](Comandos/).
- Boas práticas ágeis + mapeamento legado: [Boas-Praticas](Boas-Praticas) e [Legacy-Map](Legacy-Map).
- Exercícios guiados: [Exercicios/Modulo-1-Setup](Exercicios/Modulo-1-Setup.md) e [Exercicios/Modulo-2-Planejamento](Exercicios/Modulo-2-Planejamento.md).
