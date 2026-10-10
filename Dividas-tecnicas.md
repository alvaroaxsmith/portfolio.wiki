# Dívidas técnicas

Itens conhecidos, deixados de propósito para uma rodada futura. Cada um tem uma issue com a label `tech-debt`.

| Item | Issue | Situação atual | Direção |
|---|---|---|---|
| Cursos gerenciados por CMS | #67 | A lista vem de um json-server externo; incluir curso exige editar outro repositório, e a API é um ponto único de falha | CMS num módulo externo, com cache para o site continuar funcionando se ele cair |
| CV em PDF, PT e EN | #68 | O download é um `.txt` sem acentos, só em português | PDFs nos dois idiomas, escolhidos pelo idioma da página |
| Página 404 com status HTTP 404 real | #79 | A página 404 do app é exibida, mas a hospedagem responde 200 | `vercel.json` (Fase 13) |
| Testes unitários em Vitest | #102 | Karma (descontinuado) e Jasmine 3.10; a 3.99 quebra 9 testes e é ignorada pelo Dependabot | Vitest, o padrão atual do Angular, mantendo o piso de cobertura |
| Angular sem zone.js | — | `provideZoneChangeDetection()` explícito | Avaliar zoneless |
