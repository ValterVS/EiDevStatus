# EiDevStatus

[Leia em português](README.pt-BR.md)

EiDevStatus is a desk device for following software development activity. It connects development tools to an ESP32 and presents actionable updates through lights, a button and, when available, an OLED display. The first real integration covers GitHub Actions workflow states and selected pull request events.

Valter da Silva maintains the project. EiDevStatus is designed to run independently of the other Ei projects and to be reproducible by contributors.

## Project status

Stage 00 defines the approved documentation baseline for [ValterVS/EiDevStatus](https://github.com/ValterVS/EiDevStatus). The firmware, backend, dashboard and interactive visual simulator are planned. The Windows host reportedly enumerated the USB-to-serial interface as COM3. Firmware execution on the board is unverified. The OLED still needs soldered headers.

## Start here

- [Product, MVP and requirements](docs/product.md)
- [Architecture, domain and event lifecycle](docs/architecture.md)
- [Message contracts and MQTT](contracts/README.md)
- [GitHub and future tool integrations](docs/integrations.md)
- [Hardware and Windows preparation](hardware/README.md)
- [Firmware and simulator plans](docs/firmware-simulator.md)
- [Dashboard and device experience](docs/experience.md)
- [Security and privacy](docs/security.md)
- [Technology versions, testing and CI/CD](docs/engineering.md)
- [Roadmap and release gates](docs/roadmap.md)
- [ADRs, hypotheses and risks](docs/decisions.md)
- [Repository organization](docs/repository.md)

## Contribute

See [Contributing](CONTRIBUTING.md), [repository instructions](AGENTS.md) and the [security policy](SECURITY.md). The detailed foundation documents are in Brazilian Portuguese. The project is licensed under the [Apache License 2.0](LICENSE). See the [license decision](docs/licensing.md).
