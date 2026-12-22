# Contributing

Review the [roadmap](docs/roadmap.md) and [architecture decisions](docs/decisions.md) before proposing a change. The owner approved the Stage 00 foundation. Contributions are subject to the [Apache License 2.0](LICENSE).

1. Discuss scope and acceptance criteria with the maintainer. Use a short-lived branch based on the approved baseline.
2. Keep changes focused. Update the relevant requirements, diagrams, synthetic fixtures and both READMEs when their content changes.
3. Review Markdown, relative links and Mermaid diagrams for documentation changes. Once implementation starts, run the checks assigned to the component in the [test strategy](docs/engineering.md).
4. Describe the reason for the change, validation performed and remaining limits in the review. For hardware, record board identification, revision, environment and reproducible observations with private identifiers removed.
5. Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), for example `docs: document the MQTT delivery lifecycle`. Route security reports through the [security policy](SECURITY.md).
