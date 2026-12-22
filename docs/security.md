# Segurança e privacidade

## Fronteiras e dados

HTTPS público recebe só eventos de integrações aprovadas. API do dashboard e administração exigem autenticação e autorização por proprietário e projeto. Broker e banco ficam em rede restrita; o broker autentica dispositivos, o banco é acessível somente aos componentes autorizados. No Compose local, publicar a API em loopback, limitar a interface do broker usada pela bancada a uma LAN controlada com TLS e evitar portas públicas para PostgreSQL. Validar certificados, hostname e relógio. A interface física e o navegador recebem somente metadados necessários.

| Ameaça | Controle inicial e evidência planejada |
| --- | --- |
| Falsificação de evento | HTTPS, assinatura do corpo original, comparação segura, tamanho máximo inicial de 256 KiB, allowlist de integrações, repositórios e tipos. Testar adulteração, segredo errado, rejeição segura de oversize e charset. |
| Replay ou duplicação | Identidade de transporte e semântica, recibos e restrições únicas. Janela assinada no adaptador Actions. Webhook nativo usa dedup, monitoramento e retenção de chaves. Testar disputas concorrentes, redelivery e duplicata que chega por outra origem. |
| Sobrecarga | Rate limit inicial por IP antes de autenticação e por integração depois, orçamento global, timeouts e fila durável sob pressão. Definir limites após medir rajadas. `429` para excesso quando apropriado. |
| Acesso cruzado | ACL MQTT por dispositivo e conta de serviço, vínculo da identidade ao ClientID, TLS, consultas sempre limitadas pelo proprietário e projeto. Testar prefixos, curingas, troca de ClientID e acesso a IDs alheios. |
| Credencial roubada | Credencial aleatória individual, rotação e revogação. Derrubar sessão e bloquear reconexão. Limitar blast radius e registrar auditoria. Chaves de integração e banco ficam em segredo do ambiente/host, com acesso mínimo. |
| Exposição de projeto privado | Alias aprovado, IDs internos e allowlist de campos. Sem corpo bruto por padrão. Redigir cabeçalhos, URLs com nomes privados, tokens e paths. Aplicar mesma política a métricas, traces, crash reports, capturas e fixtures. Proteger backups e expirar dados conforme retenção aprovada. |
| Equipamento perdido ou adulterado | Tratar o segredo local como recuperável por atacante físico. Revogar e reprovisionar. Avaliar secure boot e flash encryption antes de distribuição. Exigir testes, procedimento de recuperação e autorização específica para mudanças irreversíveis de eFuses. |
| Dependência, runner ou ação comprometida | Fixar versões, imagens e Actions por SHA completo quando aplicável, checar origem e licenças, revisar lockfiles, permissões mínimas e separar workflows confiáveis de PRs. Gerar SBOM e registrar resposta antes do release. |
| Sessão web abusada | Backend valida escopo em cada operação. Sessões de dashboard com cookies seguros e proteção CSRF se usadas; CORS restrito quando houver origens separadas. Escapar textos recebidos ao renderizar. |

## Provisionamento e operação

Gerar ID opaco e credencial por dispositivo na administração do backend ou procedimento operacional restrito. Registrar proprietário, projetos autorizados, estado, firmware e data de rotação. Transferir credencial, SSID e âncora de confiança por provisionamento local controlado na bancada, sem eco no serial. Guardar em armazenamento de configuração local com acesso restrito. NVS por si só não oferece proteção robusta contra extração física. O firmware recebe credencial de dispositivo, nunca segredo do GitHub ou credencial administrativa. Usar autenticação individual no broker e testar desprovisionamento, encerramento da sessão ativa e limpeza de presença. Reinscrição exige credencial nova.

Antes do piloto, configurar alertas de falha de assinatura, repetição anormal, excesso de conexão, dívida de fila e falhas de ACL, com logs mínimos por IDs internos. Determinar prazo de retenção, rotina de limpeza e restauração de backup. Produção remota exige TLS, controle de acesso, revogação verificada, procedimento para vazamento, canal privado de relatos e revisão de dependências. [Política pública](../SECURITY.md)

Exemplos públicos usam somente marcadores fictícios ou variáveis sem valor. O `.gitignore` ajuda a evitar acidentes, e revisão, verificação de segredos na CI e rotação imediata em caso de exposição completam a proteção.
