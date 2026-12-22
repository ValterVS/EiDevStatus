# EiDevStatus

[Read in English](README.md)

O EiDevStatus é um dispositivo de mesa para acompanhar atividades de desenvolvimento de software. Conecta ferramentas de desenvolvimento a um ESP32 e apresenta atualizações que podem exigir atenção por meio de luzes, um botão e, quando disponível, um display OLED. A primeira integração real cobre estados de workflows do GitHub Actions e eventos selecionados de pull requests.

Valter da Silva mantém o projeto. O EiDevStatus foi planejado para funcionar de forma independente dos demais projetos Ei e para ser reproduzível por quem quiser contribuir.

## Estado do projeto

A Etapa 00 define a fundação documental aprovada para [ValterVS/EiDevStatus](https://github.com/ValterVS/EiDevStatus). O firmware, o backend, o dashboard e o simulador visual interativo estão no planejamento. Segundo o proprietário, o Windows enumerou a interface USB–serial como COM3. A execução de firmware na placa ainda não foi verificada. O OLED ainda precisa de pinos soldados.

## Por onde começar

- [Produto, MVP e requisitos](docs/product.md)
- [Arquitetura, domínio e ciclo de vida do evento](docs/architecture.md)
- [Contratos de mensagens e MQTT](contracts/README.md)
- [GitHub e futuras integrações](docs/integrations.md)
- [Hardware e preparação do Windows](hardware/README.md)
- [Planos de firmware e simulador](docs/firmware-simulator.md)
- [Experiência no dashboard e no dispositivo](docs/experience.md)
- [Segurança e privacidade](docs/security.md)
- [Versões da stack, testes e CI/CD](docs/engineering.md)
- [Roadmap e critérios de avanço](docs/roadmap.md)
- [ADRs, hipóteses e riscos](docs/decisions.md)
- [Organização do repositório](docs/repository.md)

## Contribuição

Consulte o [guia de contribuição](CONTRIBUTING.md), as [instruções do repositório](AGENTS.md) e a [política de segurança](SECURITY.md). Os documentos detalhados da fundação estão em português do Brasil. O projeto adota a [Licença Apache 2.0](LICENSE). Consulte a [decisão de licenciamento](docs/licensing.md).
