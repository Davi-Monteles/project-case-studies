# Opportunity OS

## Status

Projeto privado em desenvolvimento, distinto do Lead Intelligence OS. Opera localmente com políticas SHADOW e aprovação humana. Nenhuma receita, autonomia operacional ou disponibilidade contínua é declarada.

## Problema abordado

Informações sobre vagas, trabalhos e outras oportunidades digitais ficam dispersas entre fontes, projetos e decisões. Sem rastreabilidade, fica difícil separar fatos, estimativas, ações possíveis e decisões que dependem do responsável.

## Implementado

- Consolidação de perfil e links oficiais.
- Leitura controlada de informações do Hunter Jobs e Lead Intelligence OS.
- Auditoria de divergências factuais.
- Relatórios locais.
- Persistência local com SQLite em componentes do sistema.
- Fila de aprovação humana para mensagens, candidaturas, publicações, deploys e gastos.
- Preparação de rascunhos em modo SHADOW, sem envio externo.
- Componentes de agentes e radar sob desenvolvimento.

## Testado nesta revisão

Em 10 de setembro de 2026, `npm test` executou 640 testes: 639 passaram e 1 falhou. A falha está no contrato de métricas econômicas, onde a implementação atual retorna `llmSpendCents: 0` e o teste ainda espera a estrutura anterior.

Esse resultado comprova cobertura automatizada ampla, mas também impede classificar a versão atual como integralmente estabilizada.

## Em validação

- Contratos de métricas econômicas.
- Integração consistente entre componentes novos e estado persistido.
- Operação contínua e saúde dos provedores.

## Falta

- Resolver a falha atual da suíte.
- Validar execução contínua fora do ambiente local.
- Confirmar provedores e integrações antes de qualquer dependência operacional.
- Manter ações externas bloqueadas até política e aprovação explícitas.

## Tecnologias verificadas

- Node.js.
- SQLite.
- Playwright.
- Testes com o runner nativo do Node.js.
- Componentes de agentes, radar e filas de aprovação.

## Limites

- Código, estado, credenciais e dados permanecem privados.
- Rascunho não equivale a envio.
- Oportunidade identificada não equivale a receita.
- Aprovação registrada não equivale a execução externa.
