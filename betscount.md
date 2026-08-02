# BetsCount

## Status

Ferramenta privada funcional, hospedada na Northflank, com usuários reais. O código-fonte permanece privado.

## Problema abordado

Um agente multiusuário precisa atender solicitações em tempo real sem misturar o contexto de pessoas diferentes. Também precisa manter persistência suficiente para continuar cada interação de forma coerente.

## Solução

O BetsCount foi estruturado com isolamento de contexto por usuário e persistência. O sistema foi testado com cinco operadores simultâneos e possui usuários reais.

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
- Persistência para continuidade das interações.
- Hospedagem na Northflank.
- Fluxo multiusuário validado com cinco operadores simultâneos.

## Tecnologias

- Python.
- PostgreSQL e Supabase.
- APIs e mensageria.
- Northflank.

## Limitações

- Este documento não apresenta dados de desempenho além do teste informado.
- Não são publicados números de usuários, mensagens ou detalhes operacionais.
- O código e as integrações permanecem privados.

## Privacidade

Nenhum nome, identificador, mensagem, estatística individual, token ou dado de usuário foi incluído.
