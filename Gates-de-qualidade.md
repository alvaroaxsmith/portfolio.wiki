# Gates de qualidade

O gate completo roda no CI, no workflow `Quality gate`, e seus jobs são os checks obrigatórios da `main`. Localmente, o hook `pre-push` roda só as checagens rápidas (`npm run verify:fast`: lint, unit e build, em segundos); `npm run verify` roda tudo, inclusive E2E e visual, quando a mudança afeta o que o navegador mostra.

O gate pula o que não tem o que verificar: um PR que só muda Markdown ou o `LICENSE`, ou um draft, tem os jobs pulados (pulado conta como aprovado). O `node_modules` fica em cache pelo hash do `package-lock.json`, e E2E e visual rodam na imagem do Playwright, com o Chromium já instalado.

```mermaid
flowchart LR
    L[lint] --> U[unit]
    U --> B[build]
    B --> E[e2e]
    E --> A[a11y]
    E --> K[teclado]
    B --> V[regressão visual]
```

`a11y` e `teclado` rodam dentro do job `e2e`; a regressão visual é o job `visual`, na imagem Linux do Playwright.

| Gate | Ferramenta | O que prova | Falha quando |
|---|---|---|---|
| `lint` | angular-eslint (TS e templates, inclusive regras de acessibilidade estáticas) | Código e templates seguem as regras do projeto | Qualquer erro ou aviso |
| `unit` | Karma/Jasmine, ordem aleatória | Comportamento de componentes e services | Qualquer teste falhando, ou cobertura abaixo do piso (statements 96%, branches 82%, functions 95%, lines 97%) |
| `build` | `ng build` de produção | O app compila e cabe nos budgets | Bundle inicial acima de 1 MB, ou estilo de componente acima de 8 KB |
| `e2e` | Playwright contra o build, com as APIs externas simuladas | Os fluxos principais funcionam no navegador | Qualquer cenário falhando |
| `a11y` | axe-core em todas as páginas e estados abertos, desktop e mobile | Sem violação WCAG 2.x A/AA séria ou crítica | Violação nova fora do ratchet, ou entrada do ratchet que já foi corrigida |
| `teclado` | Playwright | Skip link, ordem de foco sem elementos invisíveis, foco após trocar de página | Qualquer caso falhando (casos ainda abertos são `test.fixme` com a issue que os corrige) |
| `regressão visual` | `toHaveScreenshot` em 6 páginas, desktop e mobile, e nos estados abertos (jornada, certificado, menu, consentimento) | O visual não mudou | Qualquer pixel diferente da referência |

## Ratchet

Quando uma regra nova entra e o código ainda não cumpre, as violações existentes ficam numa lista, cada uma com a issue que a corrige. Uma violação **nova** falha na hora; cada correção remove sua entrada da lista. Assim a regra protege o código desde o primeiro dia, sem exigir que tudo seja corrigido de uma vez.

```mermaid
flowchart LR
    N[Regra nova] --> K[Violações atuais na lista,<br/>cada uma com sua issue]
    K --> G{Gate}
    G -- violação fora da lista --> X[Falha]
    G -- só as da lista --> OK[Passa]
    FIX[PR que corrige] --> R[Remove a entrada] --> K
```

## Regressão visual

A referência é gerada a partir da `main`, só na imagem Docker do Playwright (`npm run test:visual:update`), para que os pixels sejam os mesmos do CI. Tolerância zero: só um PR com **exceção visual aprovada** pelo dono do repositório pode atualizar a referência, e ele mostra o antes e depois.
