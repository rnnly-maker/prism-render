<h1 align="center">prism-render</h1>

<p align="center">
  <a href="https://github.com/rnnly-maker/prism-render"><img src="https://img.shields.io/github/stars/rnnly-maker/prism-render?style=social" alt="GitHub stars"></a>
  <a href="https://github.com/rnnly-maker/prism-render"><img src="https://img.shields.io/github/last-commit/rnnly-maker/prism-render" alt="Last commit"></a>
  <a href="https://github.com/rnnly-maker/prism-render/issues"><img src="https://img.shields.io/github/issues/rnnly-maker/prism-render" alt="Open issues"></a>
  <a href="https://github.com/rnnly-maker/prism-render"><img src="https://img.shields.io/github/languages/top/rnnly-maker/prism-render" alt="Top language"></a>
</p>

<p align="center">
  A 3D virtual office where you can watch your self-hosted AI agents work in real time.
</p>

<p align="center">
  <img src="assets/branding/hermes3d-hero.png" alt="Hermes3D hero image" width="700">
</p>

## Table of Contents

- [Introduction](#introduction)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start](#quick-start)
- [Usage](#usage)
- [Configuration](#configuration)
- [How it connects](#how-it-connects)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## Introduction

prism-render is a self-hosted, 3D virtual office for AI agents. Instead of following automation through dashboards and logs, you can walk through a live 3D office where your agents collaborate, review code, run standups, ship pull requests, and execute tasks side by side.

The gateway is the control plane; the office is the product. The app is a frontend, a Studio server, and an adapter/proxy layer. It does not build or install the agent runtimes it connects to.

Supported runtimes include:

- Hermes, through the bundled gateway adapter
- A direct HTTP `custom` runtime provider for orchestrator-backed stacks
- A built-in demo gateway for exploring the office without a real agent framework

## What it does

- Shows agents as workers moving through a shared 3D world at `/office`.
- Lets you edit and publish office layouts at `/office/builder`.
- Provides a 2D pixel-art office view of the same live agents for low-power machines.
- Runs standups with agents connected to GitHub and Jira.
- Supports pull request review from inside the office.
- Surfaces QA pipelines and logs without leaving the workspace.
- Includes a gym for training agents and a janitor system for resetting sessions and cleaning context.

## Features

| Area | What is included |
| --- | --- |
| Fleet and chat | Fleet management and agent chat, with runtime updates streamed from the gateway |
| Agent management | Agent creation, settings, session controls, approvals, and gateway-backed configuration editing |
| 3D office | Desks, rooms, navigation, animations, and event-driven activity cues |
| 2D office | Gather-style pixel-art view, selectable in Settings or with the `2D` toolbar button |
| Operational spaces | Standups, GitHub review flows, analytics, and system monitoring |
| Local persistence | Gateway connection details, focused-agent preferences, desk assignments, office state, and UI settings stored by Studio |
| Connection proxy | Same-origin WebSocket proxy so the browser talks to Studio, and Studio talks to the upstream gateway |
| Backend seam | A backend-neutral runtime layer so additional providers can be added without rewriting the UI |
| Office bridge | Optional plugin that makes the office react to chats held in other clients |

## Quick start

### Requirements

- Node.js 20 or newer (recommended)
- npm 10 or newer (recommended)
- One of:
  - a running Hermes API server plus the bundled gateway adapter, or
  - the built-in demo gateway for local exploration

> prism-render does not install or build Hermes for you. Start your chosen runtime first and know the gateway URL and token Studio should use.

### Install and run from source

```bash
git clone https://github.com/rnnly-maker/prism-render.git
cd prism-render
npm install
cp .env.example .env
npm run dev
```

Open `http://localhost:3000` and configure the gateway URL and token in Studio. Studio also stores the selected backend mode (`Hermes`, `Demo`, `Local`, `Hermes3D`, or `Custom`) and shows the active backend reported by the connected gateway.

For a full cross-machine setup, see [TUTORIAL.md](TUTORIAL.md). To connect to a remote `hermes-agent` backend without an adapter process, see [docs/hermes-agent-tailscale.md](docs/hermes-agent-tailscale.md).

## Usage

### Hermes adapter (default backend)

Hermes is reached through the bundled gateway adapter. The adapter speaks the gateway WebSocket protocol on one side and the Hermes HTTP API (`http://localhost:8642` by default) on the other.

```bash
npm run hermes-adapter
npm run dev
```

For a gateway on the same machine, the usual upstream URL is:

```text
ws://localhost:18789
```

In the connect screen, choose `Hermes backend`, then connect. See [docs/hermes-gateway.md](docs/hermes-gateway.md) for setup details and current scope.

### Demo mode

To explore the office without installing Hermes:

```bash
npm run demo-gateway
npm run dev
```

Connect Studio to `ws://localhost:18789`, choose `Demo backend`, then connect. The mock gateway provides demo agents, streaming chat, session previews, and office presence.

### Direct HTTP runtime (custom provider)

For orchestrator-backed runtimes, start your runtime first, then start prism-render with `npm run dev`. Open `http://localhost:3000`, choose `Local runtime`, `Hermes3D runtime`, or `Custom backend`, and point the upstream URL at your runtime boundary, for example:

```text
http://127.0.0.1:7770
```

The runtime is expected to serve:

- `GET /health`
- `GET /state`
- `GET /registry`
- `POST /v1/chat/completions`

The browser never calls the runtime directly. Studio proxies the `custom` provider through `/api/runtime/custom`, which avoids CORS problems and keeps this transport separate from the Hermes gateway path. See [docs/runtime-profiles.md](docs/runtime-profiles.md).

### Office bridge (optional)

To make the office react to chats you have in other clients (desktop app, TUI, or CLI), install the bridge plugin in `plugins/hermes3d-office-bridge/`. Setup is covered in [docs/office-conversation-bridge.md](docs/office-conversation-bridge.md).

## Configuration

Settings are read from `.env` (created from `.env.example`) and from Studio's connect screen.

| Setting | Where | Notes |
| --- | --- | --- |
| Gateway URL | Studio connect screen | Resolved from the Studio host, not necessarily the browser device |
| Gateway token | Studio connect screen | Required to connect to a real backend |
| Backend mode | Studio connect screen | `Hermes`, `Demo`, `Local`, `Hermes3D`, or `Custom` |
| Renderer | Settings → Office renderer | Switch between the 3D office and the 2D pixel office |
| Custom runtime URL | Studio connect screen | Upstream runtime boundary for the `custom` provider |

Studio stores these values locally on the Studio host.

## How it connects

prism-render uses two separate network hops:

1. Browser to Studio, over HTTP and a same-origin WebSocket at `/api/gateway/ws`.
2. Studio to the gateway, over a second WebSocket opened by the Studio server.

This means `ws://localhost:18789` refers to the gateway as reachable from the Studio host, not necessarily from the browser device. Keeping the upstream connection server-side lets gateway settings persist on the Studio host.

Architecture details are in [ARCHITECTURE.md](ARCHITECTURE.md).

## Project structure

The top level of the repository is organized as follows:

| Path | Contents |
| --- | --- |
| `src/app/` | Next.js app routes, including `/office`, `/office/builder`, and `/api/*` handlers |
| `src/features/` | Feature modules: agents, office, onboarding, retro-office (3D), pixel-office (2D), spotify-jukebox |
| `src/lib/` | Shared libraries for gateway clients, office logic, cron, avatars, and Hermes paths |
| `server/` | Studio server: gateway proxy, Hermes adapter, demo gateway, and settings persistence |
| `scripts/` | Start, setup, and diagnostic scripts |
| `plugins/hermes3d-office-bridge/` | Optional Python plugin for the office conversation bridge |
| `public/office-assets/` | Office background, environment map, and furniture models (`.glb`) |
| `assets/` | Branding image and example agent skills |
| `docs/` | Specs and guides for runtimes, gateway, multi-agent beta, and office systems |
| `.github/` | Issue templates, security policy, code owners, and the Docker publish workflow |

## Development

Start the development server:

```bash
npm run dev
```

Other available scripts include `npm run hermes-adapter` and `npm run demo-gateway` (see Usage). The repository also includes Playwright configuration files (`playwright.config.ts` and `playwright.kanban.config.ts`), ESLint configuration (`eslint.config.mjs`), and a `Dockerfile` for container builds.

Design and architecture notes live in `docs/` and in [ARCHITECTURE.md](ARCHITECTURE.md). Security considerations are in [SECURITY.md](SECURITY.md) and [SECURITY_HARDENING.md](SECURITY_HARDENING.md).

## Contributing

Contributions are welcome. To propose a change:

```bash
git clone https://github.com/rnnly-maker/prism-render.git
cd prism-render
git checkout -b feature/your-change
npm install
npm run dev
```

Make your change, verify it locally against the demo gateway (`npm run demo-gateway`), then commit and push:

```bash
git add .
git commit -m "Describe your change"
git push -u origin feature/your-change
```

Open a pull request on GitHub. For bugs and feature ideas, use the issue templates in `.github/ISSUE_TEMPLATE/`.

## License

prism-render is released under the MIT License. See [LICENSE](LICENSE) for the full text.

## Provenance and credits

prism-render mirrors [iamlukethedev/Hermes3D](https://github.com/iamlukethedev/Hermes3D), an open source project by LukeTheDev. Hermes3D is an independent, community-driven frontend and is not affiliated with or maintained by the teams behind the agent backends it connects to.

The commit history in this repository has been re-authored to the rnnly-maker owner. Credit for the original design and code belongs to the upstream project and its contributors.
