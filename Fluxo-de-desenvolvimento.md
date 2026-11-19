# Fluxo de desenvolvimento

## Quem faz o quê

```mermaid
sequenceDiagram
    actor Dono as Dono do repositório
    participant GH as GitHub (issue/PR)
    participant Ag as Agente (Claude Code)
    participant CI as GitHub Actions
    participant V as Vercel

    Dono->>GH: Abre ou aprova a issue
    Dono->>Ag: Aciona (sessão local ou @claude na issue)
    Ag->>Ag: Lê a issue, cria a branch, TDD (teste falha → código → passa)
    Ag->>Ag: lint, unit e build (hook pre-push)
    Ag->>GH: Abre o PR com "Closes #N" e as evidências
    GH->>CI: Quality gate (lint, unit, build, e2e…)
    GH->>V: Build de preview
    CI-->>GH: Checks obrigatórios
    V-->>GH: Link do preview
    Dono->>V: Valida o funcional no preview
    Dono->>GH: Aprova e faz o merge
    GH->>V: Deploy de produção (main)
```

## Etapas

1. **Issue.** Cada fase de trabalho é uma issue, com contexto, checklist de tarefas e critérios de aceite. Uma issue corresponde a um PR.
2. **Implementação.** O agente trabalha numa branch própria, com TDD: escreve o teste que reproduz o problema, vê o teste falhar, corrige, vê passar. Antes de qualquer `push`, o hook `.githooks/pre-push` roda lint, unit e build; quando a mudança afeta a tela, o agente roda também `npm run verify` (E2E e visual), que o CI exige de qualquer forma.
3. **Pull request.** O PR cita `Closes #N` e traz as evidências: testes novos, antes e depois de métricas, screenshots quando houver mudança visual aprovada.
4. **CI.** O workflow `Quality gate` roda os gates. Os jobs `lint`, `unit`, `build`, `e2e` e `visual` são checks obrigatórios da `main`: sem eles verdes, o merge fica bloqueado.
5. **Preview.** A Vercel publica cada PR numa URL própria. O dono do repositório confere o funcional ali.
6. **Merge.** Squash, feito por uma pessoa, nunca automaticamente. A `main` exige PR e não aceita force push, nem de administradores.
7. **Deploy.** A Vercel publica a `main` a cada merge.
8. **Release.** O release-please acumula as mudanças num PR de release; ao mergeá-lo, a versão vira tag e release (ver [Releases](Releases)).

## Duas formas de acionar o agente

```mermaid
flowchart TB
    subgraph Local [Sessão local do Claude Code]
        L1[Dono pede a fase] --> L2[Agente implementa e roda o gate local]
        L2 --> L3[Abre o PR pelo gh]
    end
    subgraph Remoto [GitHub Action]
        R1["Comentário @claude na issue<br/>(só quem tem escrita)"] --> R2[Agente roda no Actions]
        R2 --> R3[Abre o PR]
    end
    L3 --> G[Mesmos gates e mesma aprovação humana]
    R3 --> G
```

As duas formas passam pelos mesmos gates e pela mesma aprovação. A segunda depende do workflow `@claude` (issue da Fase 7c).

## Merge e versão

Todo PR entra por **squash merge**, a única opção ligada no repositório: o PR vira um commit na `main` cujo texto é o título do PR. Por isso o título segue o padrão de commits, e o prefixo decide a versão (ver [Releases](Releases)).

```mermaid
flowchart LR
    PR["PR: fix(a11y): foco no conteúdo"] -- squash --> C["Commit na main:<br/>fix(a11y): foco no conteúdo (#101)"]
    C --> RP[release-please lê o prefixo]
    RP --> V[Próxima versão: patch]
```

- Um PR por vez, sempre a partir da `main`. O branch é apagado pelo GitHub no merge.
- Os commits intermediários continuam visíveis no PR; na `main` fica um commit por mudança, e o changelog ganha uma entrada por PR.
