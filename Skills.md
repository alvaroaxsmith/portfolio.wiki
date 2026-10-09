# Skills

Skills são pacotes de instruções que o agente carrega para um tipo de tarefa. Cada uma traz regras de uma fonte diferente; o catálogo de regras de uma revisão cita a skill de origem pelo prefixo.

```mermaid
flowchart TB
    subgraph Revisão
        CR[code-review] --> F[Achados]
        AD[angular-developer] --> F
        AN[angular-new-app] --> F
        CDT[claude-dev-toolkit] --> F
    end
    subgraph Processo
        GR[grilling] --> DEC[Decisões fechadas com o dono]
        SDD[Spec-Driven Development] --> TK[Tarefas]
    end
    subgraph Execução
        TDD[test-driven-development] --> CODE[Código]
        DBG[systematic-debugging] --> CODE
        VER[verification-before-completion] --> PR[PR]
    end
    F --> SDD
    DEC --> SDD
    TK --> TDD
    CODE --> VER
```

| Skill | Prefixo das regras | Papel |
|---|---|---|
| `code-review` | `CR` | Bugs de correção, segurança, simplificação e eficiência (estilo Sonar) |
| `angular-developer` | `NGD`, `A11Y`, `NAV` | Práticas do Angular 22: signals, `computed`, `afterRenderEffect`, `inject()`, rotas, ARIA, testes |
| `angular-new-app` | `NGA` | Referência de um app moderno gerado pela CLI (APIs funcionais, prefixo, testes obrigatórios) |
| `claude-dev-toolkit` | `CDT`, `GATE` | Estrutura `core/shared/features`, convenções, spec para cada artefato, qualidade verificável |
| `grilling` | — | Entrevista o dono do repositório até todas as decisões estarem fechadas, antes de agir |
| `test-driven-development` | — | Nenhum código de produção sem um teste que falhou antes |
| `systematic-debugging` | — | Causa raiz antes de qualquer correção |
| `verification-before-completion` | — | Nada é dado como pronto sem a saída do comando que prova |

As skills `angular-developer` e `angular-new-app` ficam no projeto (pasta local do agente, fora do Git); as demais vêm de plugins do Claude Code.
