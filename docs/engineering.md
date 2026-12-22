# Stack, testes e CI/CD

## Versões de referência

Consulta a fontes oficiais e metadados publicados em 22 de dezembro de 2026. São candidatas estáveis conforme a documentação, sem build integrado nesta etapa. Fixar patches, hashes e imagens nas etapas de implementação após repetir o levantamento e executar o smoke de compatibilidade.

| Área | Referência e compatibilidade documentada |
| --- | --- |
| Firmware | PlatformIO Core **6.2.0**, plataforma `espressif32` **9.0.0** e Arduino-ESP32 **4.0.0** sobre ESP-IDF **6.1.1**, conforme conjunto oficial. Perfil `esp32dev` apenas candidato para placa clássica identificada. [Core](https://github.com/platformio/platformio-core/releases/tag/v6.2.0) · [Plataforma](https://github.com/platformio/platform-espressif32/releases/tag/v9.0.0) · [Arduino](https://github.com/espressif/arduino-esp32/releases/tag/4.0.0) |
| Cliente firmware | Avaliar `256dpi/arduino-mqtt` com transporte TLS do Arduino. Documenta publish QoS 1 e limites de buffers. A versão e a compatibilidade com Arduino-ESP32 4 ficam pendentes de build, memória e teste Wi-Fi/TLS no ESP32. [Biblioteca](https://github.com/256dpi/arduino-mqtt) |
| Backend | Java **25 LTS**, preferencialmente Temurin, e Spring Boot **4.2.1**. A linha 4.2 suporta Java 17–27 e Maven a partir de 3.6.3. Escolher Maven **3.10.3** por Maven Wrapper com distribuição e checksum fixados. [Temurin](https://adoptium.net/temurin/releases/?version=25) · [Boot 4.2.1](https://github.com/spring-projects/spring-boot/releases/tag/v4.2.1) · [Requisitos](https://docs.spring.io/spring-boot/system-requirements.html) · [Maven](https://maven.apache.org/download.cgi) · [Wrapper](https://maven.apache.org/tools/wrapper/) |
| Dependências Java | BOM da **4.2.1** gerencia Flyway **12.11.0**, Hibernate Validator **9.1.6.Final**, JUnit Jupiter **6.1.3**, Testcontainers **2.0.5**, Micrometer **1.18.1**, Spring Security **7.2.1** e JDBC PostgreSQL **42.7.15**. Usar também o módulo PostgreSQL do Flyway. OpenAPI com springdoc **3.3.0**, compatível com Boot 4.2.x. Cliente MQTT Java a selecionar na Etapa 02 por suporte mantido a TLS, QoS 1, reconexão e operação com Mosquitto. [BOM publicado](https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-dependencies/4.2.1/spring-boot-dependencies-4.2.1.pom) · [Flyway](https://documentation.red-gate.com/flyway/reference/database-driver-reference/postgresql-database) · [springdoc](https://springdoc.org/) |
| Dados e broker | PostgreSQL **17.12**, linha 17 com suporte até novembro de 2029. Mosquitto **2.1.4** como candidato, com MQTT **3.1.1** no caminho principal. Conferir imagens oficiais, persistência, TLS e ACL no ambiente alvo. [Suporte PostgreSQL](https://www.postgresql.org/support/versioning/) · [Mosquitto](https://mosquitto.org/download/) |
| Web | Node.js **24 LTS** (host com **24.19.0**, usar último patch aprovado na implementação), React **19.3.1**, TypeScript **7.1.2**, Vite **8.4.5**, Vitest **5.1.2** e Playwright **1.66.1**. Metadados publicados de Vite, Vitest e Playwright aceitam Node 24, e Vitest aceita Vite 8. Validar React, JSX e TypeScript juntos com o template e tipo de compilação escolhidos. [Node](https://nodejs.org/en/about/previous-releases) · [React](https://react.dev/versions) · [TypeScript](https://github.com/microsoft/TypeScript/releases/tag/v7.1.2) · [Vite](https://github.com/vitejs/vite/releases/tag/v8.4.5) · [Vitest](https://github.com/vitest-dev/vitest/releases/tag/v5.1.2) · [Playwright](https://github.com/microsoft/playwright/releases/tag/v1.66.1) |
| Infraestrutura | Docker Engine e Compose v5. Host com Docker CLI **29.8.0** e Compose **5.5.1**. Compose **5.8.1** consta como release oficial candidata. Fixar ferramenta e imagens após smoke no runner com Testcontainers. Git local **2.52.0.windows.1**, workflows GitHub Actions e Conventional Commits. [Compose](https://github.com/docker/compose/releases/tag/v5.8.1) · [Docker Engine](https://docs.docker.com/engine/release-notes/) · [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) |

Documentar a API inicialmente em [OpenAPI 3.1.1](https://spec.openapis.org/oas/v3.1.1.html) e validar na Etapa 02 a saída do springdoc contra o contrato escolhido.

## Ambientes e condições reais

A Etapa 00 foi preparada em Windows com PowerShell. Foram observados executáveis Git, Java 25.0.4, Node.js, Python 3.12.10 e Docker CLI/Compose. PlatformIO não foi localizado no PATH. Daemon Docker, execução no Cloud e hardware seguem sem validação. A transição usa o repositório público [ValterVS/EiDevStatus](https://github.com/ValterVS/EiDevStatus), com revisão da fundação em pull request para `main`.

## Transição para o Codex Cloud

1. Para revisão documental, selecionar o repositório e a branch `docs/foundation-architecture` no ambiente Cloud disponível. Após incorporação do pull request, usar `main` como base canônica. Verificar branch, SHA, árvore limpa e [instruções dos agentes](../AGENTS.md). A Etapa 00 não requer setup de runtime nem segredos.
2. Após autorização explícita da Etapa 01, validar acesso ao npm e aos registries de Python e PlatformIO, disponível nas configurações do ambiente. Confirmar versão do Node, C++ nativo, PlatformIO e a resolução das dependências da placa em checkout limpo. Fixar versões após passar build, testes nativos e execução do simulador. Se o cross-compile depender de downloads bloqueados, preparar caches permitidos ou executar o build em CI.
3. Na Etapa 02, validar Maven Central, imagens e disponibilidade do daemon para executar Testcontainers. Se Docker não estiver disponível no Cloud, manter os testes puros nele e executar os testes de containers em runner Linux com Docker.
4. Vincular evidências automatizadas ao commit. Encaminhar artefatos com SHA para a bancada Windows, onde serão registrados gravação, COM, boot e resultados físicos.

[Ambientes Codex Cloud](https://learn.chatgpt.com/docs/environments/cloud-environments)

## Estratégia de testes

| Camada | Verificações mínimas e evidência |
| --- | --- |
| Documentação da Etapa 00 | Markdown, links, renderização Mermaid, JSON de exemplo, higiene do Git, cobertura e revisão dos dois READMEs. |
| Firmware nativo | Domínio e estados com relógio/sink falsos, estabilidade do contrato, expiração, duplicação, debounce, fronteiras de memória, reinício e perda de rede simulada. |
| Firmware build | Cross-compile reproduzível com ambiente e placa fixados, tamanho e dependências do binário. |
| Simulador web | Vitest para modelo, contrato compartilhado, casos de prioridade/ACK/reconexão e Playwright para fluxo de ponta a ponta sem rede externa. |
| Backend | JUnit para transformação, política e domínio; Testcontainers para Flyway, SQL, agendamento, lease, corrida, queda de worker e broker MQTT real. |
| Adaptador GitHub | Fixtures próprias e validadas, assinatura, duplicata, conclusão fora de ordem, políticas de fork, escopo e inspeção de logs. Smoke real somente no piloto autorizado. |
| Segurança e fluxo integrado | ACLs negativas, credenciais revogadas, sessão roubada/ID incompatível, isolamento de projetos, erro TLS, payload excedente, exportação sanitizada e medição dos RNFs. |
| Windows físico | Identificação da placa, COM, build/upload, mensagem de boot e ação de LED/botão; Wi-Fi/TLS, ressincronização e, quando disponível, I²C/OLED verificados separadamente. |

## CI/CD e revisão

- Ao introduzir workflows, obrigar em PR as checagens de documento e contrato. Acionar jobs por áreas alteradas, com efeito cruzado para mudanças em `contracts/`. Garantir status estável para branch protection, inclusive quando um job por área é pulado.
- Linux para build e testes automatizados; Windows para smoke de toolchain quando disponível. Gravação e bancada têm evidência manual vinculada ao SHA. Sem tratar um job pulado como aprovação física.
- Usar scripts e wrappers fixados, lockfiles versionados, runners suportados, actions pinadas por SHA completo, permissão `contents: read` como base e jobs privilegiados isolados. Cache baseado em plataforma e lockfile, sem segredos.
- Publicar artefatos de build e logs sanitizados sob revisão. Etapa 03 separa CI normal da entrega de eventos e do ambiente piloto. Release exige tag, testes, versão de contrato, inventário/SBOM, checksums, aprovação de publicação, instruções de instalação e procedimento de recuperação. Produção e deploy automático dependem de decisão futura.
