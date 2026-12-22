# Produto, MVP e requisitos

O EiDevStatus ajuda desenvolvedores a acompanhar o andamento de pipelines e revisões enquanto trabalham. A caixa de mesa dá um sinal breve e acionável. O histórico e o contexto ficam no dashboard. A demonstração reproduzível com dados fictícios é parte do valor para a comunidade.

## Escopo de entrega

- **MVP integrado, ao final da Etapa 03** — um proprietário, um repositório público piloto, um dispositivo registrado e simulação local. Estados de workflow iniciado e concluído, com destaque para falha, e PR aberto, pronto ou com revisão aprovada. Backend com histórico consultável por API, roteamento para o dispositivo, LED, reconhecimento por botão e recuperação após perda de conexão. O simulador demonstra OLED, som opcional, botões e falhas.
- **Etapa 04** — dashboard operacional, histórico navegável, alternância de projetos, gerenciamento de dispositivos e configurações, evolução do controle físico. OLED e buzzer são opcionais, condicionados à validação.
- **Depois do MVP** — GitHub App multirrepositório, repositórios privados após controles específicos, agentes de IA, disponibilidade de serviços e sensores exploratórios. Testes concluídos como evento próprio dependem de fonte de resultado distinta. Relé fora do escopo do produto inicial.

## Requisitos funcionais

| ID | Comportamento observável | Etapa |
| --- | --- | --- |
| RF01 | Simular eventos e falhas com dados locais e visualizar o efeito físico previsto. | 01 |
| RF02 | Validar e deduplicar entrada, normalizar origem e registrar eventos consultáveis por cursor. | 02 |
| RF03 | Rotear por projeto e dispositivo, apresentar prioridade e expirar alertas vencidos. | 02 |
| RF04 | Apresentar alertas e conectividade por LED, confirmar pelo botão e distinguir confirmação local de sincronização. | 01–02 |
| RF05 | Reconectar automaticamente e recuperar pendências após reinício ou queda de rede. | 02 |
| RF06 | Ingerir estados de workflows e revisões selecionadas de um repositório GitHub piloto. | 03 |
| RF07 | Exibir feed, entregas, reconhecimentos e conectividade no dashboard, com filtros. | 04 |
| RF08 | Configurar projetos, dispositivos, prioridades e modo silencioso dentro do escopo autorizado. | 04 |

## Requisitos não funcionais propostos

| ID | Meta inicial e verificação |
| --- | --- |
| RNF01 | Reproduzir a demo em checkout limpo com fixtures e sem conta externa. Verificar em CI e Windows. |
| RNF02 | Responder pela ingestão após gravação durável. Meta p95 de até 2 s em teste com 1 evento/s durante 5 min e rajadas de 10 eventos/s por 10 s; endpoint de webhook sujeito à janela oficial do GitHub. |
| RNF03 | Em LAN estável e nessa carga, meta p95 de até 5 s entre aceite durável e receipt da aplicação de dois clientes de teste. Separar conectividade e latência do GitHub da medição. |
| RNF04 | Após restabelecer LAN e sessão, meta de ressincronização em até 60 s sob o perfil de teste, com janela de retry e relógio válidos. |
| RNF05 | Mantenedores conseguem mapear uma entrega por IDs internos sem logar payloads privados. Egress, ingress, armazenamento e isolamento verificados na [estratégia de segurança](security.md). |
| RNF06 | Um fluxo completo de recepção e reconhecimento funciona sem OLED, sem som e sem depender de cor isolada no dashboard. |
| RNF07 | Metas de partida: 30 dias de histórico e 90 dias de recibos mínimos de deduplicação. Validar retenção, volume e descarte antes de habilitar piloto. |

As metas de desempenho, volume e retenção são hipóteses mensuráveis. Consulte [ADRs, riscos e hipóteses](decisions.md).
