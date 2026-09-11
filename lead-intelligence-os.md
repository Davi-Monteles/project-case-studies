# Lead Intelligence OS

## Status

Sistema privado de IA aplicada e automação B2B, executado localmente. Componentes funcionais coexistem com uma worktree em desenvolvimento cujo typecheck não está verde nesta revisão. Código, dados e integrações operacionais permanecem privados.

## Problema abordado

A prospecção B2B exige pesquisa, validação, classificação e organização. Quando essas etapas ficam separadas, o processo perde consistência e rastreabilidade.

## Solução

O Lead Intelligence OS organiza o fluxo em componentes locais que:

1. pesquisa potenciais leads;
2. normaliza e valida os registros;
3. aplica critérios de scoring;
4. organiza os resultados para revisão;
5. disponibilizam resultados para revisão e para o dashboard;
6. integram mensageria em módulo separado.

## Arquitetura simplificada

```mermaid
flowchart LR
    A[Fontes autorizadas] --> B[Pesquisa]
    B --> C[Normalização e validação]
    C --> D[Deduplicação]
    D --> E[Scoring]
    E --> F[Organização e revisão]
    F --> G[Dashboard React]
    F --> H[Módulo de mensageria]
```

## Decisões técnicas

- Núcleo atual em TypeScript/Node.js.
- Servidor Express para os fluxos locais e dados do dashboard.
- Dashboard separado em React, TypeScript e Vite.
- Separação entre coleta, validação, scoring, deduplicação e organização.
- Módulo de mensageria separado em Node.js/Baileys, com integração de API compatível com OpenAI.

## Tecnologias

- Núcleo: TypeScript e Node.js.
- Servidor: Express.
- Interface: React, TypeScript e Vite.
- Coleta e automação: coletores próprios, Playwright/Apify onde configurados e APIs.
- Mensageria: Node.js e Baileys em módulo separado.
- Python: somente scripts auxiliares ou históricos disponíveis no workspace; não define a stack do sistema inteiro.

## Limitações

- O volume depende das fontes, do tempo de pesquisa e da configuração; nenhuma escala diária é declarada.
- Resultados precisam de revisão antes de qualquer uso operacional.
- Este estudo de caso não demonstra integrações privadas nem dados reais.
- O typecheck executado em 10 de setembro de 2026 encontrou erros na worktree já alterada; este documento não afirma build integralmente validado.

## Privacidade

Nenhum lead, contato, banco, conversa, credencial ou URL privada é publicado. O código-fonte permanece privado.
