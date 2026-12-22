# Roadmap e critérios de avanço

## Etapa 00 — Fundação técnica

- **Objetivo e escopo.** Consolidar requisitos, arquitetura, riscos, contratos, planos e organização.
- **Dependências.** Briefing do proprietário, Git local e fontes primárias.
- **Entregáveis.** Base documental, READMEs equivalentes e commit Conventional Commits.
- **Aceitação.** Links internos resolvem, Mermaid renderiza em verificador local, exemplos JSON conceituais são válidos e escopo permanece documental.
- **Testes obrigatórios.** Revisão de cobertura, consistência, fontes, Git e higiene.
- **Riscos.** Repositório remoto, hardware e Cloud não confirmados.
- **Avanço.** Fundação aprovada. Transição documental para o GitHub por pull request. O início da Etapa 01 tem liberação separada.

## Etapa 01 — Firmware inicial, simulador e placa

- **Objetivo e escopo.** Validar apresentação e reconhecimento local com eventos fictícios; iniciar bancada USB, LED e botão. OLED em paralelo.
- **Dependências.** Etapa 00 liberada; checkout Cloud ou ambiente equivalente; identificação da placa antes do upload.
- **Entregáveis.** Firmware mínimo, CLI/IDE reproduzível, simulador local, schemas e vetores v1, guia e evidência de bancada.
- **Aceitação.** Simulador executa sem rede externa; firmware nativo passa corpus comum de prioridade, expiração, dedup e ACK offline; build ESP32 reproduzível; placa identificada executa firmware após dois resets e botão reconhece sem duplicata em 20 toques, sem OLED.
- **Testes obrigatórios.** C++ nativo, build cruzado, Vitest, smoke de navegador e bancada registrada.
- **Riscos.** Driver, pinout e suporte Arduino.
- **Avanço.** Contratos e comportamento revisados, com evidência física. O trabalho automatizado pode acontecer enquanto a bancada é preparada.

## Etapa 02 — Backend, persistência, MQTT e API

- **Objetivo e escopo.** Completar fluxo sintético até o dispositivo e ACK persistido.
- **Dependências.** Contratos e fixtures da Etapa 01; runner com Docker em CI; LAN isolada para prova física.
- **Entregáveis.** Monólito modular, Maven Wrapper, Flyway, Compose, Mosquitto, ACLs, API OpenAPI, métricas e adaptador do dispositivo.
- **Aceitação.** Checkout limpo sobe stack documentada; duplicatas e crash do worker não reapresentam indevidamente; boot/reconexão recuperam pendências; dois clientes isolados por ACL; p95 e recuperação verificados no perfil definido.
- **Testes obrigatórios.** JUnit, Testcontainers (PostgreSQL real, broker real), contratos em três runtimes, concorrência, replay, expiração, rotação, crash e teste físico básico com Wi-Fi.
- **Riscos.** QoS do cliente, TLS/relógio e disponibilidade do Docker.
- **Avanço.** Fluxo sintético auditável e transporte revogável antes de expor ingresso.

## Etapa 03 — GitHub real

- **Objetivo e escopo.** Pilotar workflow de encaminhamento para runs e PR/review do próprio repositório.
- **Dependências.** Etapa 02, autorização para repo e configuração, HTTPS acessível e credencial de escopo limitado.
- **Entregáveis.** Adaptador, rotina confiável, configuração do receptor e instruções de recuperação.
- **Aceitação.** Início, sucesso, falha e revisão aprovada chegam a histórico e dispositivo; duplicata/reexecução seguem regras do contrato e falhas de entrada ficam diagnosticáveis.
- **Testes obrigatórios.** Fixtures com assinatura, casos fora de ordem, tipos inválidos, limites, redaction e smoke real autorizado no piloto público.
- **Riscos.** Forks, eventos perdidos durante indisponibilidade, rede e consumo de minutos.
- **Avanço.** Aceitar objetivamente o MVP integrado. Migrar para App em entrega específica após gatilho de necessidade.

## Etapa 04 — Dashboard e gerenciamento

- **Objetivo e escopo.** Completar a operação diária no navegador e expandir configurações físicas.
- **Dependências.** API, autenticação e piloto integrado aprovados.
- **Entregáveis.** Dashboard React responsivo, histórico, filtros, dispositivos, integrações, configurações e modo silencioso.
- **Aceitação.** Fluxos essenciais com teclado, em desktop e largura móvel, indicam defasagem, ausência de conexão, prioridade e ACK. Configuração indevida recebe resposta segura.
- **Testes obrigatórios.** Vitest, Playwright, verificação de acessibilidade, testes de dois escopos e smoke físico, incluindo variante sem OLED.
- **Riscos.** Rótulos ambíguos e vazamento de metadados no cliente.
- **Avanço.** Fluxos principais aprovados pelo proprietário.

## Etapa 05 — Ferramentas e agentes

- **Objetivo e escopo.** Pilotar adaptadores autorizados de fim de turno e solicitação de atenção.
- **Dependências.** Contrato de integração estável, consentimento e documentação oficial por fornecedor.
- **Entregáveis.** Um primeiro adaptador documentado, fixtures e configuração opt-in.
- **Aceitação.** Cenários normalizados reproduzíveis, com desligamento fácil e testes demonstrando exclusão de conteúdo privado. A avaliação de AiPulse/EiFlow pode continuar pendente sem impedir adaptador documentado.
- **Testes obrigatórios.** Contrato, consentimento, redaction, duplicata, indisponibilidade e desativação.
- **Riscos.** Diferença de suporte por ambiente e fim de turno sem resultado conclusivo.
- **Avanço.** Integrações habilitadas passam validação documentada; conectores pendentes têm escopo explícito.

## Etapa 06 — Refinamento e lançamento

- **Objetivo e escopo.** Publicar uma versão reproduzível com segurança, pacote e documentação operacional.
- **Dependências.** Baseline funcional aprovada, licença escolhida, autorização de publicação e acesso aos ambientes.
- **Entregáveis.** Release versionado, SBOM, firmware/API verificáveis, guias de montagem, upgrade, backup/recuperação e suporte.
- **Aceitação.** Um segundo ambiente reproduz demo e build; restauração, revogação, ACL e instalação de bancada comprovadas; política de segurança ativa; artefatos correspondem ao commit.
- **Testes obrigatórios.** Regressão completa, smoke Windows, teste de atualização/rollback, revisão de dependências/segredos e backup restaurado.
- **Riscos.** Deriva de dependências, cadeia de suprimentos e custo operacional.
- **Avanço.** Lançamento somente após aceite explícito do proprietário. A Etapa 05 pode ser postergada pela decisão de escopo do release.

## Liberação da Etapa 01

1. A fundação, a estratégia sem OLED e a licença Apache-2.0 estão aprovadas. Verificar a incorporação da fundação em `main` para o desenvolvimento no Cloud.
2. Obter autorização explícita do proprietário para iniciar a Etapa 01.
3. Para a frente Windows, identificar placa e módulo e reservar acesso à bancada antes de upload ou montagem dependente de pinagem. Simulador e testes nativos podem começar em paralelo após a autorização.
