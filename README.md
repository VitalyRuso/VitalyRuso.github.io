# Vitaly Solovyev

Software developer and Computer Engineering student specializing in AI. Based in Madrid, Spain.

I work with local LLMs, RAG and AI agents, and I'm studying machine learning. I'm particularly interested in making AI applications faster and less resource-intensive.

[Portfolio](https://vitalyruso.github.io/) · [GitHub](https://github.com/VitalyRuso) · [LinkedIn](https://www.linkedin.com/in/vitaly-solovyev-515568426/) · [Email](mailto:vitalijsolovev837@gmail.com)

## Tech stack

| Area | Technologies |
| --- | --- |
| AI | Local LLMs, RAG, AI agents, prompt engineering |
| Backend | Python, Node.js, Rust, Axum, REST APIs |
| Databases | PostgreSQL, SQLite, Qdrant, Firestore |
| Frontend | TypeScript, React, Vite, HTML, CSS |
| Tools | Git, GitHub, Docker, Google Cloud Run |

## Projects

- [ActionPilot](https://github.com/VitalyRuso/actionpilot) — browser agent with human approval.
- [AI Workspace Control Center](https://github.com/VitalyRuso/ai-workspace-control-center) — local-first AI-assisted project workflows.
- [Spain Helper](https://github.com/VitalyRuso/helper) — RAG-based information assistant.
- Visual Foundry — experiments with generative 2D and 3D workflows.

The portfolio includes interactive client-side simulations of these workflows. The simulations do not require API keys or live AI services.

## About this site

Built with React 19, TypeScript, Vite, CSS and Lucide icons. Available in English, Spanish and Russian.

### Run locally

Node.js 22.12+ (or a compatible newer version) and npm are required.

```bash
npm ci
npm run dev
```

### Build

```bash
npm run lint
npm run build
npm run preview
```

The [GitHub Actions workflow](.github/workflows/deploy.yml) builds and publishes `dist/` to GitHub Pages on pushes to `main`.
