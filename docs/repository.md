# Organização do repositório

## Etapa 00

```text
EiDevStatus/
├── .gitattributes
├── .gitignore
├── AGENTS.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
├── README.pt-BR.md
├── SECURITY.md
├── contracts/README.md
├── docs/
│   ├── architecture.md
│   ├── decisions.md
│   ├── engineering.md
│   ├── experience.md
│   ├── firmware-simulator.md
│   ├── integrations.md
│   ├── licensing.md
│   ├── product.md
│   ├── repository.md
│   ├── roadmap.md
│   └── security.md
└── hardware/
    ├── README.md
    └── windows.md
```

`contracts/` guarda a especificação compartilhada. `hardware/` guarda a documentação de bancada. Os demais planos estão em `docs/`. O repositório público é [ValterVS/EiDevStatus](https://github.com/ValterVS/EiDevStatus). A branch `docs/foundation-architecture` parte do commit inicial de `main` e leva a fundação aprovada para revisão por pull request.

## Inclusão por etapa

| Quando | Diretórios e arquivos |
| --- | --- |
| Etapa 01 | `firmware/`, `simulator/`, schemas e fixtures em `contracts/` e workflows reais em `.github/` |
| Etapa 02 | `backend/`, `infra/` para Compose, Mosquitto e PostgreSQL |
| Etapa 04 | `frontend/` para o dashboard |

A árvore cresce com os primeiros consumidores reais de cada diretório. O simulador é independente do dashboard para poder executar localmente desde a Etapa 01. O protocolo e os vetores compartilhados pertencem a `contracts/`. A regra de licença está em [licenciamento](licensing.md).
