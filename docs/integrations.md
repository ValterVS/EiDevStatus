# Integrações

## GitHub e GitHub Actions

| Abordagem | Alcance e operação | Segurança e adoção |
| --- | --- | --- |
| Workflow GitHub Actions dedicado | Emite POST HTTPS a partir de um repositório por vez. Eventos de runs via `workflow_run`, PRs via gatilhos selecionados. Depende de workflow na branch padrão e das regras dos gatilhos e forks. Gasta execuções. | Configuração pequena para um piloto público. Credencial dedicada de integração, com escopo de repositório, ou OIDC após prova de configuração. Função do job é apenas encaminhar campos permitidos. |
| Webhook de repositório | Push direto sem rodar job para cada evento. Configurado por quem administra o repositório. Pode cobrir Actions e PR. | Requer HTTPS público, segredo por integração ou rota segura, fluxo de redelivery e manutenção por repo. Boa alternativa para piloto que exige cobertura de eventos de forks sem jobs privilegiados. |
| GitHub App | Uma instalação associa repositórios públicos e privados selecionados e entrega eventos por webhook. REST com token de instalação quando necessário. | Melhor experiência multirrepositório e permissões explícitas. Requer gerenciar instalação, chaves, revogação, seleção de repositórios e políticas de organização. |

**Proposta de MVP** — piloto com workflow dedicado no repositório público controlado pelo proprietário. Encaminhar `workflow_run.in_progress` e `.completed` para workflows allowlisted e `pull_request.opened`, `.ready_for_review` e `pull_request_review.submitted` quando houver aprovação. Registrar aprovação como fato de uma revisão, sem inferir aprovação total do PR. Para PRs com origem em fork, a disponibilidade de segredos, token e execução depende do gatilho e das políticas. Limitar a aceitação inicial a PRs de branch do próprio repo. Migrar para webhook de repositório se cobertura de forks for aprovada no piloto. Monitorar o job encaminhador sem deixar que ele monitore a si próprio. [Gatilhos oficiais](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)

O encaminhador usa apenas código confiável da branch padrão, sem checkout de código do PR/execução de origem, sem acionar artefatos ou caches dessa origem e sem interpolar campos externos em shell. Usar permissões vazias para o `GITHUB_TOKEN` se só postar e o runner oferecer esse caminho. Assinar corpo e timestamp na origem com biblioteca padrão e segredo dedicado. Backend exige HTTPS, escopo, janela inicial de 5 min, assinatura, limite de corpo e identidade do evento. Alternativa futura: OIDC com audiência exclusiva, issuer oficial, verificação por biblioteca de JWT, claims de repo e workflow permitido e validação de tempo. O job então precisa de `id-token: write` e das permissões mínimas para o restante. [OIDC no Actions](https://docs.github.com/en/actions/concepts/security/openid-connect)

### Mapeamento e idempotência

O encaminhador repete timeout, 429 ou falha 5xx com backoff limitado e `Retry-After` quando fornecido. Falhas definitivas encerram o job com diagnóstico sanitizado. Quando a janela de retry acabar, o operador pode reexecutar o job preservando a identidade de domínio.

| Fonte | Identidade de domínio e sinal |
| --- | --- |
| Run em andamento | ID do run, `run_attempt`, fase iniciada. Associa somente workflows autorizados. |
| Run concluído | Mesmo run e tentativa, fase concluída. Mapeia `success`, falhas e conclusões restantes separadamente. |
| PR aberto ou pronto | ID numérico do PR, ação e timestamp de transição da origem quando confiável. Abertura é única por PR. Para prontidão, preferir ID específico se fornecido e manter histórico de transições cuja identidade for distinguível. |
| Review submetida aprovada | ID da review e ação. Filtrar pelo estado normalizado da review. |

A chave de transporte do encaminhador identifica a tentativa e o item enviado. Reenvios do mesmo POST conservam esse ID e a identidade de domínio, mesmo se o timestamp for renovado. Para webhook, usar `X-GitHub-Delivery` como chave de transporte com escopo de integração. O ID de entrega tem de ser validado e associado ao corpo autenticado registrado. Conflito de mesmo ID com corpo diferente gera alerta e rejeição. Durante migração, a deduplicação semântica cruza origens para runs, abertura e reviews. Para transições de prontidão sem identidade estável entre adaptadores, operar um único adaptador ativo por repositório e categoria. [Cabeçalhos e catálogo oficial](https://docs.github.com/en/webhooks/webhook-events-and-payloads)

### Webhook nativo e evolução para App

1. Expor somente rota HTTPS de ingresso com verificação TLS, controle de tamanho e tempo limitados. Validar `X-Hub-Signature-256` com HMAC-SHA256 e comparação em tempo constante sobre bytes originais, antes do parse. Usar bibliotecas padronizadas. Validar tipo, ação e IDs permitidos, detectar repetições pelo recibo persistido e pela identidade de negócio. O webhook nativo não traz timestamp de assinatura para exigir janela curta indistintamente; atrasos legítimos e redeliveries requerem política própria.
2. Responder em até 10 s e observar a meta interna de 2 s p95 no perfil do MVP. O GitHub não reenvia automaticamente entregas com falha. Monitorar entregas e planejar reenvio manual no prazo da plataforma ou reconciliação autorizada via API. Duplicatas legítimas voltam com sucesso após confirmar o aceite anterior. [Assinatura](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries) · [Práticas oficiais](https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks) · [Reenvio](https://docs.github.com/en/webhooks/testing-and-troubleshooting-webhooks/redelivering-webhooks)
3. Para o App, começar com repositórios selecionados, permissões de repositório Actions e Pull requests em leitura e Metadata no nível fornecido pelo GitHub. Confirmar os eventos e permissões no registro do App antes do piloto, incluindo review. Mapear instalação a proprietário e IDs permitidos. Invalidar escopo em remoção de repositório, suspensão ou desinstalação. Proteger chave privada e segredo de webhook separadamente. [Permissões do App](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app)
4. REST fica reservado para reconciliação seletiva, enriquecimento aprovado e operações de entrega. Usar token de instalação de curta duração e versão de API confirmada na Etapa 03. GitHub documenta limite primário de 60 requisições/h sem autenticação e mínimo geral de 5.000/h para instalação de App, com exceções e limites secundários. Ler `X-RateLimit-Remaining`, `X-RateLimit-Reset` e `Retry-After`, respeitar 403/429, serializar reconciliação e aplicar backoff e teto de tentativas. [Limites oficiais](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)
5. Para repositórios privados, exigir autorização do mantenedor e organização, revisar ACL de projeto, guardar IDs internos e alias aprovado, desabilitar payload bruto, deep links e exportação pública. Validar remoção e revogação antes de liberar.

O desenvolvimento local usa POST sintético em loopback, fixtures próprias para ações duplicadas e fora de ordem e staging futuro com HTTPS. O runner do GitHub precisa alcançar o receptor aprovado. A configuração da integração real pertence à Etapa 03.

## Adaptadores futuros para agentes

Porta de aplicações proposta: `normalize(verifiedEnvelope)` devolve lotes pequenos de fatos com tipo permitido, identidade estável, horário, projeto, prioridade e origem verificada. Autenticação e autorização ficam no adaptador de ingresso. Candidatos iniciais são `agent.turn_finished` e `agent.attention_requested` após validação da semântica. Contrato só de escuta, com consentimento e configuração local quando o fornecedor oferecer suporte.

| Ferramenta | Mecanismo documentado ou estado |
| --- | --- |
| OpenAI Codex | Hooks documentados, incluindo `Stop`. Explorar mapeamento opt-in de fim de turno; distinguir fim de turno de sucesso de tarefa. Confirmar quais hooks estão disponíveis no modo local/Cloud escolhido. [Hooks](https://learn.chatgpt.com/docs/hooks) |
| Claude Code | Hooks documentados, incluindo `Stop` e `Notification`. Avaliar handlers via comando local ou HTTP conforme a configuração suportada, filtrando tipos de notificação e minimizando campos. [Referência](https://code.claude.com/docs/en/hooks) |
| AiPulse e EiFlow | Contratos, URLs canônicas e mecanismos públicos atribuíveis ao projeto não confirmados. Solicitar documentação oficial quando a Etapa 05 for aprovada. |
| Outros agentes | Usar somente API autorizada, hook ou evento com documentação e consentimento. Fixture sintética primeiro. |

Excluir prompts, transcrições, comandos, diffs, nomes privados e credenciais dos payloads. O adaptador pode encaminhar IDs opacos locais e sinais de estado declarados. Casos de uso e controle de ações do agente ficam fora deste MVP.
