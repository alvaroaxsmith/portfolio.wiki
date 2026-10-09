# Spec-Driven Development

As revisões de código deste projeto seguem Spec-Driven Development: primeiro se define o que é qualidade, depois como medir, depois onde o código está, e só então o que fazer.

```mermaid
flowchart LR
    R["Requisitos<br/>(o que cumprir)"] --> D["Design<br/>(regras, ferramentas, gates)"]
    D --> F["Baseline de achados<br/>(onde o código está)"]
    F --> T["Tarefas<br/>(ordem e verificação)"]
    T --> I[Issues]
    I --> P[PRs]
```

## Rastreabilidade

```mermaid
flowchart LR
    REQ["Requisito<br/>ex.: foco nunca em elemento invisível"] --> RG["Regra<br/>ex.: A11Y-04"]
    RG --> AC["Achado<br/>com evidência e linha"]
    AC --> TK["Tarefa<br/>com teste de verificação"]
    TK --> PR["PR<br/>Closes #N"]
```

- Todo achado cita a regra que viola e a **evidência** de que foi reproduzido: uma ferramenta (axe, lint, build), um teste com Playwright ou a linha exata do código. Achado sem evidência não entra.
- Toda tarefa diz como provar que o achado foi fechado. Um achado só fecha quando essa verificação passa.
- Os documentos de spec ficam **locais** (fora do Git). O que vai para o repositório são as issues, que carregam o contexto necessário para implementar.

## Rodadas já feitas

| Rodada | Foco | Resultado |
|---|---|---|
| 1 | Bugs, segurança, arquitetura, Angular moderno, testes | PRs #60–#66: standalone, signals, OnPush, bundle inicial de 1,16 MB → 726 KB, 217 testes unitários, 15 cenários E2E, lint sem avisos |
| 2 | Boas práticas, Angular moderno, acessibilidade (WCAG 2.2 AA) e pontas soltas do repositório | Milestone "Code review — rodada 2" (Fases 7–14) |

## Severidades

| Severidade | Significado |
|---|---|
| Blocker | Quebra o uso do site para alguém, agora |
| Critical | Bug ou barreira grave, com caso real de falha |
| Major | Viola uma regra com impacto concreto |
| Minor | Melhoria de qualidade sem impacto imediato |
| Info | Registrado, sem ação |
