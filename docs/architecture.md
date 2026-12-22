# Arquitetura do sistema

## Contexto e limites

```mermaid
flowchart LR
  G["GitHub / GitHub Actions"] -->|HTTPS| I["Entrada de integrações"]
  S["Fixtures e simulador local"] -. "mesmos contratos" .-> I
  subgraph B["Backend Spring Boot"]
    I --> N["Ingestão e normalização"]
    N --> J["Notificações e worker"]
    J --> A["Registro de dispositivos e API"]
    J --> M["Adaptador MQTT"]
  end
  J <--> P[("PostgreSQL")]
  N --> P
  A <--> P
  D["Dashboard"] <-->|HTTPS| A
  M <-->|MQTT| Q["Mosquitto"]
  Q <-->|MQTT| E["ESP32 ou simulador conectado"]
```

Um deploy do Spring Boot e um PostgreSQL atendem o backend inicialmente. Mosquitto é o broker de borda. Postergar microsserviços, Kafka e Redis. Cada módulo Java organiza domínio, aplicação, infraestrutura e interfaces conforme sua necessidade. O domínio contém IDs, tipos e invariantes; políticas de roteamento e de entrega ficam na aplicação; HTTP, MQTT, autenticação, repositórios e Flyway ficam nos adaptadores. Dependências apontam para dentro. Módulos acessam portas e casos de uso públicos dos vizinhos, inclusive quando compartilham uma transação.

| Módulo | Responsabilidade |
| --- | --- |
| Integrações | Verificar identidade, ação e escopo da fonte, normalizar metadados mínimos, derivar chaves estáveis. |
| Eventos | Persistir fatos e projeções por agregado, consultar feed e filtrar por proprietário/projeto. |
| Notificações | Resolver prioridade, destinatários e validade, criar entregas e gerir transições e retries. |
| Dispositivos | Provisionar ID e associação, manter presença e escopo, autorizar receipts e ACKs. |
| Interfaces | Adaptar API HTTP/OpenAPI e MQTT. Servir o dashboard na mesma origem quando viável. |

API futura: leitura paginada com cursor estável `(acceptedAt, id)` de eventos e entregas, presença por dispositivo, configurações e integração sob escopo do proprietário. Começar com polling do dashboard. Introduzir SSE se a latência ou carga observadas justificarem.

## Modelo de domínio

```mermaid
erDiagram
  OWNER ||--o{ PROJECT : owns
  OWNER ||--o{ DEVICE : owns
  PROJECT ||--o{ INTEGRATION : connects
  PROJECT ||--o{ DEVICE_BINDING : routes
  DEVICE ||--o{ DEVICE_BINDING : receives
  INTEGRATION ||--o{ INGRESS_RECEIPT : authenticates
  INGRESS_RECEIPT }o--o| DEV_EVENT : resolves
  PROJECT ||--o{ DEV_EVENT : records
  DEV_EVENT ||--o| NOTIFICATION : creates
  NOTIFICATION ||--o{ DELIVERY : targets
  DEVICE ||--o{ DELIVERY : receives
  DELIVERY ||--o| HUMAN_ACK : has
```

`Owner` delimita autorização, mesmo com um único usuário. `Project` tem ID interno, visibilidade e alias público opcional. `Integration` associa credencial e origem autorizada. `IngressReceipt` mantém chave de entrega, resultado e metadados mínimos. `DevEvent` é fato imutável, com tipo, ocorrido, aceito, identidade semântica e chave de agregado. `Notification` define prioridade e validade. `Delivery` é o trabalho durável por dispositivo, com lease, tentativas e evidências temporais. `HumanAck` preserva ação autenticada pela identidade do dispositivo e hora de ingestão, distinta da hora local opcional. `DeviceBinding` tem unicidade por dispositivo e projeto dentro do proprietário.

## Recebimento, processamento, entrega e ação

```mermaid
sequenceDiagram
    participant G as GitHub ou fixture
    participant A as Entrada
    participant D as PostgreSQL
    participant W as Worker
    participant M as Mosquitto
    participant E as Dispositivo
    G->>A: Evento autenticado
    A->>D: Recibo, evento e entregas em uma transação
    D-->>A: Commit
    A-->>G: 202 ou sucesso de duplicata
    W->>D: Reclama entrega elegível com lease
    W->>M: Notificação QoS 1
    M-->>W: PUBACK do broker
    M->>E: Notificação QoS 1
    E->>M: Receipt da aplicação
    M->>W: Receipt da aplicação
    W->>D: Registra aceitação pelo dispositivo
    Note over E: Usuário pressiona botão
    E->>M: ACK humano
    M->>W: ACK humano
    W->>D: Commit do ACK e efeito monotônico
    W->>M: Confirmação de sincronização
    M->>E: Confirmação de sincronização
```

1. **Recebido** — bytes chegaram. Limitar corpo, autenticar e validar antes de aceitar. Devolver erro quando o registro falhar. Tipos autenticados e fora do catálogo podem receber sucesso sem gerar alerta.
2. **Processado e aceito** — fazer mapeamento puro e roteamento inicial limitados; salvar recibo, evento, alerta e entregas na mesma transação; responder depois do commit. Duplicata do mesmo recibo retorna sucesso. Unicidade de recibo por vigência da integração e ID externo, e de evento por projeto, provedor e chave semântica. Projeção obsoleta pode ficar no histórico sem reativar alerta.
3. **Publicado** — o worker reclama lotes pequenos por lease persistente e publica fora da transação. PUBACK confirma a troca com o broker; a entrega segue retentável até receipt/ACK humano válido. Usar token de lease no update para impedir que uma tentativa antiga reverta a atual. Ações do equipamento e métricas de falhas são assíncronas.
4. **Recebido pelo dispositivo** — relatório da aplicação após validar e enfileirar na unidade física. Isso registra aceitação local, sem afirmar exibição ou ação humana.
5. **Reconhecido** — a pessoa aceita a notificação pelo botão. O backend grava uma vez por entrega, confirma a sincronização e aceita repetição idempotente. Se o ACK humano válido chegar antes do receipt, registra entrega inferida e preserva essa origem. Reconhecimento é por dispositivo no MVP.

Campos de evidência como `brokerAckAt`, `deviceReceivedAt` e `humanAckAt` progridem independentemente sob updates idempotentes. A expiração encerra a apresentação e as novas tentativas. ACK tardio só é aceito dentro da janela de sincronização de 24 h, para entrega previamente aceita ou com evidência local plausível de um cliente autenticado; nesse caso a entrega inferida é registrada. Ele não torna o alerta elegível novamente. Guardar métricas de descartes, expiração e conflitos.

## Consistência, ordem e recuperação

- **Outbox** — publicar logo após o commit pode perder trabalho se o processo parar no intervalo. A tabela `Delivery` é a fila durável do caso de uso e cobre o papel mínimo de uma outbox transacional. Evitar tabela genérica adicional, CDC e fila externa nesta fase. Se outros consumidores precisarem de publicação independente e replay próprio, avaliar uma outbox específica. Se a DB cair antes do commit, o emissor precisa reenviar. Se publicar e cair antes de gravar, o lease vence e a tentativa repete o mesmo `deliveryId`.
- **Ordem** — sem ordem global. Sequência de negócio é por agregado, usando tentativa e a progressão de estado do provedor, ou estado e tempo de origem quando aplicável. Desempatar ordenação de apresentação por `occurredAt` e ID, sem tratá-los como causalidade. Resultado terminal de uma tentativa não volta para iniciado e tentativas anteriores não sobrescrevem novas. Para eventos de revisão, guardar cada revisão aprovada como fato.
- **Prioridade** — urgente, normal e informativa, com FIFO por aceite dentro da classe. Urgente pretere a apresentação atual, que pode voltar se válida. Aplicar cooldown a sinal sonoro e impedir que mensagens informativas vencidas permaneçam na fila.
- **Retentativas** — backoff exponencial com jitter, teto inicial de 30 s, respeitando `expiresAt`; lease de 30 s e timeout de publish menor que o lease, a validar. Pausar tentativas regulares para offline. `ready` após reinscrição antecipa tentativas elegíveis. Expiração e erro irrecuperável ficam disponíveis para diagnóstico.
- **Recuperação** — após `receipt: accepted` ou ACK humano válido, parar retries regulares. Um receipt terminal também encerra tentativas com o motivo correspondente. Em novo boot ou reconexão, reconciliar entregas elegíveis ainda sem ACK humano, inclusive já recebidas, usando o mesmo ID e excluindo as encerradas por receipt terminal. O firmware restaura um cache limitado de ACKs e deduplicação. Se a fila saturar, responde `busy` e deixa o servidor retentar. Após reboot com armazenamento local perdido, pode reapresentar alerta elegível.
- **Telemetria** — contar aceites, duplicatas, backlog, lease vencido, latência por marco, expiração, reconnects e respostas negativas. Dashboard informa última presença observada e motivo conhecido. Métricas sem nomes privados ou IDs de alta cardinalidade como labels.

Veja [contratos e tópicos](../contracts/README.md) e [ameaças e controles](security.md).
