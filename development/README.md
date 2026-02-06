# Development Guide

Welcome to MIZAN Core development. This guide helps you get started contributing to the project.

---

## Prerequisites

- **Rust** 1.75+ (for core services)
- **Node.js** 20+ (for frontend tooling)
- **PostgreSQL** 16+
- **Docker** & Docker Compose
- **Git**

---

## Quick Start

```bash
# Clone the repository
git clone https://github.com/reterra/mizan-core.git
cd mizan-core

# Start local infrastructure
docker-compose up -d

# Build Rust services
cd services
cargo build

# Start frontend dev server
cd ../frontend
npm install
npm run dev
```

---

## Project Structure

```
mizan-core/
├── services/           # Rust MCP services
│   ├── account/        # Account Management
│   ├── transaction/    # Transaction Processing
│   ├── ledger/         # Ledger Service
│   └── shared/         # Shared libraries
├── frontend/           # Svelte application
├── agents/             # Agent configurations
├── docs/               # This documentation (GitBook)
├── infra/              # Kubernetes manifests
└── scripts/            # Development utilities
```

---

## Development Workflow

1. **Pick an issue** from GitHub
2. **Create branch** from `main`
3. **Implement** with tests
4. **Submit PR** for review
5. **Address feedback**
6. **Merge** after approval

---

## Further Reading

- [Local Environment Setup](local-setup.md)
- [Technology Stack](tech-stack.md)
- [Contributing Guidelines](contributing.md)
- [Architecture Overview](../architecture/README.md)
