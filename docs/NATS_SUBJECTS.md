# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-oms-core.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-oms-core.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-oms-core.state.mcp.create` - Criação de novo MCP
- `mcp-oms-core.state.mcp.update` - Atualização de MCP existente
- `mcp-oms-core.state.mcp.delete` - Exclusão de MCP
- `mcp-oms-core.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-oms-core.state.events.>` - Todos os eventos de estado
- `mcp-oms-core.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-oms-core.state.events.template` - Eventos relacionados a templates
- `mcp-oms-core.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-oms-core.state.cache.invalidate` - Invalidação de cache
- `mcp-oms-core.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-oms-core.mcp.generate` - Geração de projeto MCP
- `mcp-oms-core.mcp.validate` - Validação de projeto MCP
- `mcp-oms-core.mcp.deploy` - Deploy de projeto MCP
- `mcp-oms-core.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-oms-core.mcp.handlers.>` - Todos os handlers MCP
- `mcp-oms-core.mcp.handlers.tools` - Handlers de tools
- `mcp-oms-core.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-oms-core.ai.chat` - Requisições de chat
- `mcp-oms-core.ai.rag` - Operações de RAG
- `mcp-oms-core.ai.memory` - Operações de memória
- `mcp-oms-core.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-oms-core.ai.models.>` - Operações com modelos
- `mcp-oms-core.ai.models.load` - Carregamento de modelo
- `mcp-oms-core.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-oms-core.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-oms-core.infrastructure.storage.>` - Operações de storage
- `mcp-oms-core.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-oms-core.services.orchestration.>` - Operações de orquestração
- `mcp-oms-core.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-oms-core.monitoring.metrics.>` - Publicação de métricas
- `mcp-oms-core.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-oms-core.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-oms-core.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-oms-core.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-oms-core.<componente>.<evento>` ou `mcp-oms-core.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-oms-core-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-oms-core.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-oms-core.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-oms-core.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-oms-core.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

