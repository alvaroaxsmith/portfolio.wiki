# Releases

Cada PR que muda o site gera uma versão. Quem decide qual é o prefixo do título do PR, que vira o commit na `main` no squash merge.

| Prefixo | O que é | Versão |
|---|---|---|
| `feat:` | Algo novo e visível (uma página, um controle) | minor (2.**4**.0) |
| `fix:`, `perf:`, `refactor:`, `build(deps):` | Correção, desempenho, código do site, dependências | patch (2.4.**1**) |
| `test:`, `ci:`, `docs:`, `chore:` | Testes, CI, documentação, manutenção | nenhuma; entra na próxima release |
| `feat!:` ou `fix!:` | Redesenho ou mudança que quebra | major, só com aprovação do dono |

## Do merge à release publicada

```mermaid
sequenceDiagram
    actor Dono as Dono do repositório
    participant M as main
    participant RP as release-please (Actions)
    participant Ag as Agente
    participant R as GitHub Releases

    Dono->>M: Squash merge do PR (feat:/fix:…)
    M->>RP: Workflow release-please
    RP->>M: Abre ou atualiza o PR de release<br/>(versão no package.json + CHANGELOG)
    RP->>RP: Dispara o Quality gate no PR de release
    Dono->>M: Merge do PR de release
    M->>RP: Workflow release-please
    RP->>R: Cria a tag vX.Y.Z e a release em rascunho
    Ag->>R: Reescreve as notas em português, para visitantes
    Dono->>R: Publica a release
```

- **PR de release.** Fica aberto acumulando as mudanças até o dono decidir lançar. O PR é aberto pelo `GITHUB_TOKEN`, que não dispara workflows; por isso o próprio workflow chama o `Quality gate` no branch dele.
- **Duas camadas de texto.** O `CHANGELOG.md` é técnico, gerado dos títulos dos PRs. As notas da release são escritas para quem visita o site, em português, e agrupadas pelo efeito (mais rápido, correções, segurança, visual, por dentro).
- **Versão no site.** A versão em produção aparece na tag `<meta name="version">` e no console do navegador (`portfolio vX.Y.Z`).
- **Configuração.** `release-please-config.json` (seções do changelog, rascunho) e `.release-please-manifest.json` (versão atual).
