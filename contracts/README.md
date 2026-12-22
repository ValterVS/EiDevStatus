# Contratos conceituais v1

A Etapa 00 descreve a semântica e os exemplos. A Etapa 01 fixa schemas JSON e vetores de conformidade com o mesmo corpus consumido em C++, Java e TypeScript conforme os componentes entrarem. Payload UTF-8, objetos JSON, IDs opacos, horários UTC RFC 3339, sem campos livres de provedores externos. Os IDs dos exemplos são fictícios.

## Evento normalizado

```json
{
  "schemaVersion": 1,
  "eventId": "evt-demo-01",
  "projectId": "prj-demo",
  "source": "github",
  "type": "workflow.failed",
  "sourceEventKey": "workflow:42:2:completed",
  "aggregateKey": "workflow:42",
  "occurredAt": "2026-12-22T17:00:00Z",
  "acceptedAt": "2026-12-22T17:00:01Z",
  "priority": "urgent"
}
```

Tipos iniciais: `workflow.started`, `workflow.succeeded`, `workflow.failed`, `workflow.completed_other`, `pull_request.opened`, `pull_request.ready`, `pull_request.review_approved`. Eventos de simulação usam o mesmo catálogo com origem `synthetic`. Conclusão cancelada, ignorada ou neutra permanece distinta de falha e sucesso. Armazenar o identificador externo mínimo sob a autorização do projeto. O dispositivo recebe alias aprovado e código de exibição, sem nomes de branch, URLs ou payload bruto.

## Mensagens no dispositivo

```json
{
  "schemaVersion": 1,
  "kind": "notification",
  "deliveryId": "del-demo-01",
  "notificationId": "ntf-demo-01",
  "eventId": "evt-demo-01",
  "presentationKey": "prj-demo:workflow:42",
  "presentationRevision": 2,
  "projectAlias": "Demo",
  "code": "workflow.failed",
  "priority": "urgent",
  "issuedAt": "2026-12-22T17:00:01Z",
  "expiresAt": "2026-12-22T18:00:01Z"
}
```

| `kind` | Campos além da versão e tipo | Semântica |
| --- | --- | --- |
| `notification` | Os campos do exemplo | Mesmo corpo imutável a cada retry. `presentationRevision` aumenta por chave e permite descartar projeção anterior, mesmo se já publicada. Firmware traduz código para texto local. |
| `receipt` | `deliveryId`, `status` | `accepted` após enfileirar e nas duplicatas já aceitas. `busy` permite retentar. `expired`, `superseded` ou `unsupported` encerram tentativas para o dispositivo. |
| `human_ack` | `deliveryId`, `actionId`, `actedAt` opcional | `actionId` estável enquanto a confirmação estiver pendente. O timestamp local só é reportado com relógio confiável. |
| `ack_result` | `deliveryId`, `actionId`, `status` | `recorded` ou `already_recorded` encerra sincronização local. `rejected` é definitivo, por exemplo após a janela de sincronização. Repetir ACK enquanto houver falha transitória. |
| `presence` | `status`, para `online` também `bootId`, `sessionId`, `firmwareVersion` | LWT publica `offline`. `online` é sinal de transporte e não prova que há subscrições prontas. |
| `ready` | `bootId`, `sessionId`, `clockReady` | Publicar após SUBACK e relógio confiável para solicitar replay. Usar novo `sessionId` a cada conexão MQTT e manter `bootId` durante o boot. Anunciar periodicamente como heartbeat, sem refazer replay inteiro se a sessão já tiver sido reconciliada. |

Valores iniciais a medir: corpo MQTT até 2 KiB considerando memória e overhead do cliente, alias até 32 bytes, TTL de 15 min para info/normal e 60 min para urgente, presença a cada 30 s e status degradado após 90 s sem heartbeat. O dispositivo só sinaliza alertas após obter hora confiável e calcula prazos locais com relógio monotônico. Revalidar expiração após SNTP e reboot. `issuedAt` indica criação e permanece estável. Para ACK enfileirado offline, janela de sincronização de até 24 h após `expiresAt`. Cache local de dedup/revisões e ACKs tem capacidade finita; o firmware deve expor saturação.

## Tópicos e permissões

Prefixo `eidevstatus/v1/devices/{deviceId}/`. O dispositivo só acessa os tópicos literais da identidade registrada. Sem nomes de projetos no namespace, publicação anônima ou wildcards para clientes. O backend tem conta de serviço com regras inversas. A identidade é derivada da autorização do broker e do tópico validado. Identificadores em corpos nunca autorizam acesso.

| Sufixo | Publica → consome | QoS / retained |
| --- | --- | --- |
| `down/notifications` | Backend → dispositivo | 1 / não |
| `down/ack-results` | Backend → dispositivo | 1 / não |
| `up/receipts` | Dispositivo → backend | 1 / não |
| `up/acks` | Dispositivo → backend | 1 / não |
| `up/ready` | Dispositivo → backend | 1 / não |
| `up/presence` | Dispositivo e LWT → backend | 1 / sim |

Sessões limpas inicialmente. A recuperação depende de `ready` e PostgreSQL, com retries do ACK até `ack_result`. Use ID de cliente estável vinculado à credencial por configuração ou plugin do broker, com teste contra tomada de sessão. Presença retida é indício histórico. Combinar heartbeat recente, LWT e observação do backend, e expurgar entrada retida no desprovisionamento. Reinscrever antes de anunciar `ready`.

Usar MQTT 3.1.1 como base de compatibilidade e TLS para qualquer trânsito fora do loopback, inclusive bancada Wi‑Fi. MQTT 5 pode acrescentar expiração no broker e parâmetros de sessão após validação de ambos os clientes. QoS 1 implica possível repetição. Toda operação de domínio é idempotente. A confirmação MQTT e a confirmação da aplicação são eventos distintos. [MQTT 3.1.1](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html) · [MQTT 5](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html)

## Evolução

Campos adicionais opcionais são compatíveis se os consumidores ignorarem desconhecidos e preservarem os limites. Tipos, códigos ou valores desconhecidos recebem tratamento explícito, sem acionar hardware. Mudança incompatível cria v2, tópicos próprios, janela de migração e testes de coexistência. Documentar unidades, limites e enums junto aos futuros schemas.
