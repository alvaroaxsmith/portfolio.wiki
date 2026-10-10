# Como abrir uma tarefa

## Modelo de issue

```markdown
## Contexto
Por que isto importa e como o problema foi observado (passos, evidência).

## Tarefas
- [ ] Mudança 1
- [ ] Mudança 2

## Critérios de aceite
- [ ] Teste que falha antes e passa depois
- [ ] Gate completo verde e diff visual zero (ou exceção visual aprovada, descrita aqui)
- [ ] Preview da Vercel aprovado
```

- **Labels:** `bug`, `a11y`, `modern-angular`, `infra`, `deps`, `documentation`, `tech-debt`, e `agent` quando a tarefa está pronta para o agente.
- **Milestone:** a rodada de revisão a que a issue pertence, quando houver.
- Uma issue deve caber num PR. Se não couber, divida.

## Acionar o agente

```mermaid
flowchart LR
    I[Issue com label agent] --> Q{Como?}
    Q -- sessão local --> S["Pedir no Claude Code:<br/>'implementa a issue #N'"]
    Q -- no GitHub --> C["Comentar na issue:<br/>@claude implementa"]
    S --> PR[PR com Closes #N]
    C --> PR
```

- Na sessão local, o agente segue as regras do projeto e roda o gate antes de subir.
- No GitHub, `@claude` só responde a quem tem permissão de escrita no repositório. Ele abre o PR, mas nunca faz merge.

## Revisar o PR

1. Conferir que os checks obrigatórios estão verdes.
2. Abrir o link do preview da Vercel e testar o que a issue descreve.
3. Se houver exceção visual, conferir o antes e depois no PR.
4. Conferir que o título do PR segue o padrão de commits (`feat:`, `fix:`…): ele vira o commit na `main` e decide a versão.
5. Aprovar e fazer o merge (squash).
