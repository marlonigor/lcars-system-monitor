# lcars-system-monitor

![version](https://img.shields.io/badge/version-0.1.0-blue)
![license](https://img.shields.io/badge/license-MIT-green)
![node](https://img.shields.io/badge/node-%3E%3D18-brightgreen)

> LCARS-themed real-time system monitor

A Star Trek LCARS-inspired real-time dashboard that monitors your system's CPU, memory, disk, network, and processes — streamed live via Server-Sent Events.

---

## Getting Started

### Prerequisites

- **Node.js** ≥ 18
- **npm** ≥ 9

### Installation

```bash
# Clone the repository
git clone https://github.com/marlonigor/lcars-system-monitor.git
cd lcars-system-monitor

# Install dependencies
npm install

# Install git hooks (auto-updates README on each commit)
npm run setup

# Start development
npm run dev
```

The client opens at **http://localhost:5173** and the API server runs on **http://localhost:3001**.

---

## Tech Stack

| Layer | Technologies |
|-------|-------------|
| **Runtime** | Node.js (ESM) |
| **Server** | Express, Pino logger |
| **Real-time** | Server-Sent Events (SSE) |
| **Client** | Vanilla JS + Vite |
| **System Data** | systeminformation |

### Dependencies

`cors` ^2.8.5 · `express` ^4.21.0 · `pino` ^9.6.0 · `systeminformation` ^5.23.0

### Dev Dependencies

`concurrently` ^9.1.0 · `eslint` ^9.18.0 · `nodemon` ^3.1.0 · `prettier` ^3.4.0 · `vite` ^6.0.0

---

## Project Structure

```
src/
├── client/
│   ├── css/
│   │   └── lcars.css
│   ├── index.html
│   ├── js/
│   │   ├── main.js
│   │   ├── renderers/
│   │   │   ├── cpuRenderer.js
│   │   │   ├── diskRenderer.js
│   │   │   ├── memoryRenderer.js
│   │   │   ├── networkRenderer.js
│   │   │   ├── processRenderer.js
│   │   │   ├── statusRenderer.js
│   │   │   └── systemInfoRenderer.js
│   │   ├── sseClient.js
│   │   └── utils/
│   │       └── escapeHtml.js
│   └── test/
│       └── FakeDOM.js
└── server/
    ├── adapters/
    │   ├── NodeNativeAdapter.js
    │   ├── SystemInformationAdapter.js
    │   ├── SystemMetricsAdapter.js
    │   ├── withTimeout.js
    │   └── ZabbixAdapter.js
    ├── http/
    │   ├── routes.js
    │   └── sseManager.js
    ├── index.js
    ├── logger.js
    ├── repositories/
    │   └── MetricsRepository.js
    └── services/
        └── SystemMonitorService.js
```

> Test files (`*.test.js`) are co-located with their source files but omitted from the tree for clarity.

---

## Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server (client + backend) |
| `npm run dev:server` | Start backend with auto-reload |
| `npm run dev:client` | Start Vite dev server for the client |
| `npm run build` | Build production client bundle with Vite |
| `npm run start` | Run production server |
| `npm run lint` | Run ESLint on source files |
| `npm run format` | Format code with Prettier |
| `npm run test` | Run unit tests |
| `npm run test:zabbix` | Run automated end-to-end Zabbix integration test |
| `npm run audit` | — |
| `npm run test:all` | Run complete validation pipeline (lint, tests, zabbix, smoke) |
| `npm run verify` | Run smoke tests |
| `npm run readme` | Regenerate README.md manually |
| `npm run changelog` | — |
| `npm run setup` | Install git hooks for auto-README |

---

## Recent Changelog

| Hash | Message |
|------|---------|
| `e474b6c` | docs(ui): add UI check report |
| `3becf85` | fix(ui): fix contrast, focus, motion and narrow layouts |
| `a56f28e` | fix(a11y): make status and sort controls accessible |
| `20707e7` | ci(release): add automated tag-triggered release workflow, changelog parser, and packaging script |
| `6273b8c` | fix(metrics): prevent timeout cascades with adaptive timeouts, process caching and anti-overlapping guard |
| `2e74756` | fix(ci): make test script compatible with node 20 by using native test discovery |
| `a1a2890` | ci(docker): add automated docker image build and caching job |
| `2951c4a` | feat(docker): add production dockerfile, static asset serving, and compose integration |
| `5e48912` | test(zabbix): add automated e2e test script and fallback telemetry methods |
| `5ed5135` | feat(zabbix): add memory and filesystem telemetry collection |
| `0ed82d0` | docs(zabbix): add architecture guide, mock server and docker compose |
| `2ab18a9` | feat(ui): add red alert and yellow alert visual themes and incident banner |
| `ef6f3e0` | feat(alerts): integrate zabbix alert processing and dynamic adapter injection |
| `b3b42a0` | feat(zabbix): implement zabbix adapter for telemetry and active problems |
| `d9dabec` | ci(workflow): add github actions pipeline and operational test script |
| `b2dc209` | test(frontend): add unit tests for client renderers with fake dom |
| `a2435c2` | chore(cleanup): remove emojis and fix eslint unused variable warnings |
| `d751924` | feat(network): add dual-line bandwidth history chart |
| `1380bf6` | test(backend): add unit tests for all backend layers using node:test |
| `9565931` | feat(core): implement full LCARS system monitor with SSE streaming |

---

## License

This project is licensed under the **MIT** license.

---

<sub>Auto-generated by <code>scripts/generate-readme.js</code> — last update: 2026-12-11 04:36 UTC</sub>
