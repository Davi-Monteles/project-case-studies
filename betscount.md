# BetsCount

## Status

Ferramenta privada de IA e mensageria. A implementação local disponível usa Node.js/Express e Supabase/PostgreSQL. Há evidência histórica de hospedagem na Northflank; disponibilidade atual não foi confirmada. O código-fonte permanece privado.

## Problema abordado

Um agente multiusuário precisa atender solicitações em tempo real sem misturar o contexto de pessoas diferentes. Também precisa manter persistência suficiente para continuar cada interação de forma coerente.

## Solução

O BetsCount foi estruturado com isolamento de contexto por usuário e persistência. Há registro histórico de teste com cinco operadores simultâneos. Esse teste valida o fluxo relatado, não escala ou disponibilidade atual.

## Arquitetura simplificada

```mermaid
flowchart LR
    A[Operadores] --> B[Camada de mensageria]
    B --> C[Roteamento por usuário]
    C --> D[Contexto isolado]
    D --> E[Persistência]
    E --> F[Serviços e APIs]
    F --> B
```

## Decisões técnicas

- Identificação e separação de contexto por usuário.
- Persistência no Supabase/PostgreSQL para continuidade das interações.
- API de IA integrada ao fluxo conversacional.
- Hospedagem histórica na Northflank.
- Teste histórico com cinco operadores simultâneos.

## Tecnologias

- Node.js e Express na implementação local disponível.
- PostgreSQL e Supabase.
- API de IA e mensageria.
- Northflank somente como infraestrutura histórica relatada.

## Limitações

- Este documento não apresenta dados de desempenho além do teste informado.
- Não são publicados números de usuários, mensagens ou detalhes operacionais.
- Disponibilidade atual e escala operacional não foram verificadas nesta revisão.
- O código e as integrações permanecem privados.

## Privacidade

Nenhum nome, identificador, mensagem, estatística individual, token ou dado de usuário foi incluído.
