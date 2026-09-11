# Adaptadores de Provedores de IA

## Status

Conjunto de serviços privados em desenvolvimento, sem repositório público. Código-fonte, credenciais, sessões e detalhes operacionais permanecem privados. Estado atual: experimental.

## Contexto

Ferramentas e agentes internos precisam consumir diferentes modelos de IA através de uma interface uniforme. Cada provedor expõe seu próprio protocolo e formato, o que prenderia cada automação a um único fornecedor.

## Problema abordado

Diferentes provedores e modelos possuem protocolos e formatos distintos, dificultando seu consumo uniforme por agentes e ferramentas. A solução precisava expor interfaces compatíveis com o formato OpenAI (`/v1/chat/completions`, `/v1/models`, eventos SSE) para que o mesmo cliente atendesse vários provedores.

## Origem da ideia e atribuição

A referência técnica e origem do padrão é o projeto **qwenproxy, de Pedro Farias (licença ISC)** — um proxy OpenAI-compatível para um único provedor. O Qwen proxy **não** é autoria de Davi Monteles: cópias locais do projeto original são usadas como referência e adaptação, e qualquer arquivo derivado mantém o crédito ao autor original.

A partir do conceito aprendido, foram criadas **implementações próprias e separadas** para Kimi, DeepSeek, Gemini e GLM/Z.AI. Não existe um gateway multi-provider único: cada provedor é um serviço independente, e o roteador de agentes apenas os consome como upstreams.

Arquivos com scaffold derivado mantêm a atribuição ao projeto original; arquivos de implementação dos protocolos de cada provedor creditam o autor real. Metadados de autoria herdados do scaffold foram corrigidos onde estavam factualmente errados, sem reescrever histórico.

## Arquitetura simplificada

```mermaid
flowchart LR
    A[Agentes e ferramentas internas] --> B[Formato OpenAI]
    B --> C[Adaptador Kimi]
    B --> D[Adaptador DeepSeek]
    B --> E[Adaptador Gemini]
    B --> F[Adaptador GLM/Z.AI]
    C --> G[Provedor Kimi]
    D --> H[Provedor DeepSeek]
    E --> I[Provedor Gemini]
    F --> J[Provedor Zhipu]
    K[Roteador de agentes] --> C
    K --> D
    K --> E
    K --> F
```

Cada adaptador é um serviço HTTP independente com rotas de chat, listagem de modelos e verificação de saúde, proteção opcional por chave de API e encerramento gracioso.

## Providers

| Provider | Serviço | Engenharia implementada por Davi |
|---|---|---|
| Kimi | `kimi-proxy` | Mapeamento de modelos para cenários, framing de protocolo, threading de conversa por sessão, tradução do stream para SSE com extração de reasoning, emulação de tool-calling com continuação automática de turnos, abort/deadline por requisição, telemetria de tentativas de upstream |
| DeepSeek | `deepseek-proxy` | Payload de chat com encadeamento por mensagem, modos de reasoning, parsing de stream com retentativas e guarda anti-resposta-vazia, mesma emulação de tool-calling, estimativa de context window por uso |
| Gemini | `gemini-proxy` | Integração via protocolo de execução em lote do frontend, tabela de modos por modelo, suporte a imagem como entrada, rotas SSE e não-SSE |
| GLM / Z.AI | `glm-proxy` | Modo duplo (GLM e Z.AI), trava de concorrência por requisição, registro de modelos com limites de contexto, streaming SSE real e simulado |
| Qwen | referência de terceiros | Operado localmente a partir do projeto original creditado; **não é autoria de Davi** |

## Padrões comuns (engenharia reutilizada)

- Servidor HTTP com o mesmo esqueleto em todos os serviços: verificação de saúde, conclusões de chat, listagem de modelos, autenticação opcional por chave.
- Sessões gerenciadas via navegador automatizado, com encerramento gracioso dos recursos.
- Tradução de cada protocolo proprietário para eventos SSE no formato OpenAI.
- Emulação de tool-calling em Kimi e DeepSeek: protocolo de marcações via prompt, parser de stream e retentativas.
- Ciclo de vida de requisição com aborto e prazo, e telemetria de tentativas de upstream.
- Suítes de testes automatizados por serviço (contabilidade de provedor, ciclo de vida, parsing, concorrência).

## Tecnologias comprováveis

- Node.js e TypeScript.
- Hono (servidor HTTP).
- Playwright (gerenciamento de sessão).
- API no formato OpenAI-compatível.
- SSE e streaming.
- Gerenciamento de sessões e parsing/tradução de protocolos.
- Testes automatizados com o runner nativo do Node.js.

## O que foi implementado por Davi

- Os quatro adaptadores (Kimi, DeepSeek, Gemini, GLM/Z.AI): protocolos por provedor, streaming, sessões, ferramentas, telemetria e testes.
- O padrão de scaffold reutilizado entre os serviços.
- A integração dos adaptadores como upstreams do roteador de agentes internos.
- As correções de metadados de autoria nos arquivos próprios.

## O que NÃO é autoria de Davi

- O projeto `qwenproxy` (Pedro Farias, ISC): ideia original, base vendored e todos os seus recursos próprios.
- Os modelos, APIs e aplicações web dos provedores (Kimi, DeepSeek, Google, Zhipu).
- Qualquer técnica de contorno de mecanismos dos provedores: este estudo cobre exclusivamente engenharia de integração e não documenta nem endossa tais técnicas.

## Limitações

- Código privado e experimental, sem validação de execução nesta revisão.
- Dependência de sessões locais e das interfaces públicas dos provedores, sujeitas a mudança sem aviso.
- Sem repositório público, sem métricas de uso e sem disponibilidade operacional declarada.
- Nenhum envio, publicação ou resultado comercial associado.

## Privacidade

Nenhuma credencial, sessão, token, conversa, chave de API ou detalhe operacional dos provedores é publicado.
