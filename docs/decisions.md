# Decisões, hipóteses e riscos

## Já aprovado pelo proprietário

EiDevStatus de Valter da Silva, independente do ecossistema Ei, no repositório público `ValterVS/EiDevStatus`. Desenvolvimento principal em Codex Cloud, validação física em Windows e GitHub Actions como primeira integração.

Na conclusão da Etapa 00, o proprietário aprovou a fundação técnica e a arquitetura, o funcionamento inicial sem OLED, a licença Apache-2.0, o simulador visualmente elaborado e interativo, e a stack proposta condicionada à compatibilidade real das dependências. A transição para o Codex Cloud segue no escopo documental. O início da Etapa 01 requer autorização separada.

## ADRs aprovados na Etapa 00

| ADR | Contexto e decisão | Alternativas e consequências | Quando revisar |
| --- | --- | --- | --- |
| ADR-001 — Monólito modular | Escopo inicial pequeno. Usar um processo backend, módulos internos e PostgreSQL. | Microsserviços aumentariam orquestração e consistência distribuída. Manter fronteiras explícitas permite separar a operação no futuro. | Quando houver escala, equipes ou disponibilidade independentes com evidência. |
| ADR-002 — Fila de entregas | Evento e trabalho de entrega devem sobreviver a falha entre persistência e publish. Persistir entregas na transação original e usar worker com lease. | Publish síncrono pode perder eventos. Broker/CDC e outbox genérica adicionariam infraestrutura. O worker precisa tratar duplicatas, retries e métricas. | Se aparecerem consumidores independentes ou throughput incompatível com o banco. |
| ADR-003 — MQTT verificado pela aplicação | Usar MQTT 3.1.1, QoS 1, ACKs de aplicação e tópico por dispositivo. | QoS 0 exige aceitar perdas. QoS 2 não representa aceitação da aplicação. MQTT 5 traz expiração e controle de sessão e pode ser adotado após provas de clientes. | Se os clientes suportarem MQTT 5 sem dificultar firmware e compatibilidade. |
| ADR-004 — GitHub Actions piloto | Um repositório público piloto. Encaminhador confiável e autenticado para validar a utilidade. | Webhook de repo cobre mais eventos sem job; App reduz operação multirrepositório, mas exige ciclo de instalação. Forks são limite inicial explícito. | Se o piloto incluir forks ou se houver necessidade de instalação multirrepositório/privada. |
| ADR-005 — Operação sem OLED | Modelar saídas, permitir LED e botão isolados e compartilhar casos de comportamento com simulador. | Exigir display adiaria prova principal. Compartilhar binário C++ no navegador adicionaria toolchain; começar com corpus comum. | Se divergências sistemáticas justificarem compartilhar mais código. |
| ADR-006 — Fronteiras de confiança | HTTPS e MQTT TLS remoto, identidade por dispositivo, escopo por projeto e dados mínimos. | Rede ou token compartilhado ampliaria impacto de vazamento. O custo inicial é provisionar e revogar por unidade. | Antes de exposição externa, suporte privado e distribuição física. |
| ADR-007 — Software aberto | Adotar Apache-2.0 para extensibilidade e cláusula explícita de patentes. | MIT é mais curta. GPL e AGPL priorizam reciprocidade. Preservar avisos aplicáveis e revisar licenças de dependências e materiais incorporados. | Se o escopo de distribuição ou a política de contribuição mudar. |

## Hipóteses a validar

| ID | Hipótese | Evidência que resolve |
| --- | --- | --- |
| H01 | ESP32 clássico e placa compatível com perfil candidato; COM pode variar. | Identificação visual, ficha, leitura da ferramenta de gravação e boot com firmware identificado. |
| H02 | Dispositivo com LED e botão entrega valor sem display; reconhecimento por dispositivo atende o piloto. | 20 ciclos de toque na bancada e demonstração piloto com histórico. |
| H03 | Um projeto, dois clientes de teste, TTLs e limites descritos bastam para o piloto. | Medir carga, expiração, reconexões e uso de memória conforme RNFs. |
| H04 | Codex Cloud terá checkout e acesso às dependências necessárias. Docker no Cloud é opcional se CI Linux cobrir testes com containers. | Primeira tarefa Cloud registra ferramentas, acesso a registries, permissões, provisionamento e comandos executados. |
| H05 | Retenção de 30/90 dias e exclusão de dados privados dos dispositivos são adequadas. | Aprovação antes do piloto e verificação de descarte e redaction. |

## Riscos e limitações

| Risco | Impacto | Resposta e momento |
| --- | --- | --- |
| Placa, pinagem e níveis desconhecidos | Alto, dano ou boot inválido | Validar marcações, ficha, cabo e alimentação. Iniciar sem periféricos. |
| OLED sem solda e controlador incerto | Médio, UI física adiada | Desenvolver LED, botão e OLED virtual. Validar módulo isolado depois. |
| Mudança de versão principal do Arduino | Alto antes de rede remota | Verificar compatibilidade da combinação oficial com placa e bibliotecas, suporte de segurança e CAs. Atualizar o ADR se a prova exigir mudança de toolchain. |
| Duplicata e janela de falha | Alto, alertas perdidos ou repetidos | Persistir fila transacional e testar reinício entre publish e update, lease concorrente e lixo expirado. |
| Handoff local → Cloud e registries | Médio, setup não reproduzível | Repositório publicável só sob autorização. Fixar e testar ferramentas em checkout limpo. Usar CI Linux para Docker se necessário. |
| Endpoint remoto indisponível | Alto para integração real | Garantir fixtures para Etapas 01–02, escolher endereço HTTPS e proprietário operacional antes da Etapa 03. |
| Forks e workflow privilegiado | Alto, segredo e dados de origem | Piloto em branch própria, workflow encaminhador confiável; migrar para webhook se cobertura de forks virar requisito. |
| Exposição de metadados privados | Alto | Escopo mínimo, alias, campos permitidos, logs redigidos, teste com dois escopos. |
| Controles de privacidade de ferramentas ainda desconhecidos | Médio | Adiar integrações sem interface documentada. Verificar consentimento e superfície na Etapa 05. |
| Licenças de dependências e recursos externos | Médio para distribuição | Conferir compatibilidade e manter avisos aplicáveis ao incorporar dependências, recursos visuais ou materiais de hardware. |
