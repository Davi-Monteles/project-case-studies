# Lead Intelligence OS

## Status

Ferramenta interna funcional executada localmente. O código, os dados e as integrações operacionais permanecem privados.

## Problema abordado

A prospecção B2B exige pesquisa, validação, classificação e organização. Quando essas etapas ficam separadas, o processo perde consistência e rastreabilidade.

## Solução

O Lead Intelligence OS organiza o fluxo em um pipeline local que:

1. pesquisa potenciais leads;
2. normaliza e valida os registros;
3. aplica critérios de scoring;
4. organiza os resultados para revisão;
5. prepara a próxima etapa do fluxo sem expor dados.

O fluxo atual trabalha com lotes de aproximadamente 20 leads, dependendo da pesquisa e da configuração utilizada.

## Arquitetura simplificada

```mermaid
flowchart LR
    A[Fontes autorizadas] --> B[Pesquisa]
    B --> C[Normalização e validação]
    C --> D[Deduplicação]
    D --> E[Scoring]
    E --> F[Organização e revisão]
```

## Decisões técnicas

- Execução local para manter controle sobre dados e credenciais.
- Separação entre coleta, validação, scoring e organização.
- Persistência estruturada para rastreabilidade.
- Uso de automação e APIs de LLM como apoio, mantendo revisão humana.

## Tecnologias

- Python.
- PostgreSQL e Supabase.
- APIs de LLM.
- Web scraping.
- Automação de fluxos.

## Limitações

- O volume depende das fontes, do tempo de pesquisa e da configuração.
- Resultados precisam de revisão antes de qualquer uso operacional.
- Este estudo de caso não demonstra integrações privadas nem dados reais.

## Privacidade

Nenhum lead, contato, banco, conversa, credencial ou URL privada é publicado. O código-fonte permanece privado.
