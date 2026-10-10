# Portfolio — wiki de desenvolvimento

Este portfólio é desenvolvido com **agentes de IA (Claude Code)** trabalhando sob regras fixas: toda mudança nasce de uma issue, passa por gates automáticos no CI, é conferida por uma pessoa no preview da Vercel e só então entra na `main`, que é publicada sozinha.

```mermaid
flowchart LR
    I[Issue] --> A[Agente implementa]
    A --> PR[Pull request]
    PR --> CI{Gates no CI}
    CI -- vermelho --> A
    CI -- verde --> P[Preview da Vercel]
    P --> H{Aprovação humana}
    H -- ajustes --> A
    H -- aprovado --> M[Merge na main]
    M --> D[Deploy automático<br/>na Vercel]
```

## Páginas

| Página | O que explica |
|---|---|
| [Fluxo de desenvolvimento](Fluxo-de-desenvolvimento) | Cada etapa do caminho da issue até produção, e quem faz o quê |
| [Spec-Driven Development](Spec-Driven-Development) | Como uma revisão vira requisitos, achados, tarefas e PRs |
| [Skills](Skills) | As skills que o agente usa e o papel de cada uma |
| [Gates de qualidade](Gates-de-qualidade) | O que cada verificação do CI prova |
| [Como abrir uma tarefa](Como-abrir-uma-tarefa) | Modelo de issue e como acionar o agente |
| [Regras do projeto](Regras-do-projeto) | O que nunca muda: zero colateral visual, humano no merge, squash merge |
| [Releases](Releases) | Como as mudanças viram versão, tag e notas de release |
| [Dívidas técnicas](Dividas-tecnicas) | O que ficou registrado para rodadas futuras |

## Stack em uma linha

Angular 22 (standalone, OnPush, signals), Angular Material, ngx-translate (PT-BR/EN), Karma/Jasmine, Playwright, ESLint (angular-eslint), deploy na Vercel.
