# Regras do projeto

| Regra | Por quê |
|---|---|
| **Zero colateral visual.** Nenhuma mudança altera o visual em repouso, a menos que seja uma exceção aprovada pelo dono do repositório e descrita na issue. | O site está em produção e o design é decisão do dono. A regressão visual com tolerância zero garante isso. |
| **Nenhuma quebra de funcionalidade em produção.** Mudanças de comportamento intencionais (cabeçalhos HTTP, cache) são validadas no preview antes do merge. | Produção é o portfólio público. |
| **Humano no merge para a `main`.** O agente nunca faz merge; não há auto-merge. | O merge é a única etapa que publica sem volta automática. |
| **Uma issue = um PR**, com `Closes #N`. | Rastreabilidade e revisão de tamanho humano. |
| **TDD.** Todo bug ganha um teste que falha antes da correção. | Prova que o teste pega o problema e impede que ele volte. |
| **Squash merge com título de PR no padrão de commits**, branch apagado pelo GitHub. | Um commit e uma entrada de changelog por PR; o prefixo decide a versão. Ver [Releases](Releases). |
| **Specs ficam locais.** Os documentos de revisão não vão para o Git; as issues carregam o contexto. | Decisão do dono do repositório. |
| **Mudança visual aprovada atualiza a referência no mesmo PR**, com antes e depois. | Mantém a referência visual sempre igual à produção. |

## Exceções visuais já aprovadas

| Exceção | Onde |
|---|---|
| Contorno de foco visível na navegação por teclado (só aparece com teclado) | Todos os botões e links |
| Ícone de pausa sempre visível ao lado da palavra que alterna na Home | Home |
