# antigravity-ios-first-look

A stack-agnostic starter template repository for prototyping and testing new apps.

> When you create a new repository from this template, replace this title and summary with your app's details.

## Quick Start

1. **Create a repo from this template** (or clone it):
   ```bash
   git clone https://github.com/zshgustavo/antigravity-ios-first-look.git
   cd antigravity-ios-first-look
   ```
2. **Configure local environment variables:**
   ```bash
   cp .env.example .env
   ```
   Fill in any required values in `.env`. Never commit `.env` or real credentials.
3. **Add your app stack** (Web, Python, Swift/iOS, Go, etc.) and uncomment the matching job in [`.github/workflows/ci.yml`](.github/workflows/ci.yml).
4. **Update [`AGENTS.md`](AGENTS.md)** with your stack's install, build, and test commands so AI coding agents can verify changes consistently.

## Repository Structure

```text
.
├── .github/
│   ├── ISSUE_TEMPLATE/        # Bug report & feature request forms
│   ├── workflows/ci.yml       # Starter CI workflow (hygiene checks + stack stubs)
│   └── pull_request_template.md
├── docs/                      # Project notes, specs, and architecture docs
├── .editorconfig              # Cross-editor formatting defaults
├── .env.example               # Template for local environment variables
├── .gitignore                 # Stack-agnostic ignore rules
├── AGENTS.md                  # Conventions and instructions for coding agents
├── CONTRIBUTING.md            # Development and pull request workflow
├── LICENSE                    # MIT License
└── README.md
```

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for branch naming, commit guidelines, and the pull request checklist.

## License

This project is licensed under the MIT License — see [`LICENSE`](LICENSE) for details.