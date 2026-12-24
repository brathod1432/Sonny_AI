# Sony AI

Personal AI assistant inspired by **I, Robot (2004)** — the humanoid robot "Sonny" — built on the **OpenUltron** architecture, reimagined with **Node.js + PNPM** for the apps and **Python 3.14** for the core.

## Folder organisation

```
SonyAI/
├── apps/
│   ├── sonny/            # UI (React + Vite + Tailwind)        -> SONNY_PORT
│   ├── be_sonny/         # Backend API (Node.js + Express)     -> BE_SONNY_PORT
│   └── nvidia_nim/       # NVIDIA NIM API client (Node.js)     -> NVIDIA_NIM_PORT
├── modules/              # Python 3.14 core (brain, memory, NVIDIA client)
├── skills/               # Skill definitions (TOML, OpenUltron-style)
├── config/               # Configuration (config.toml + prompt personas)
├── src/                  # Shared source (Python package + TS types)
├── pyproject.toml        # Python project definition (Python 3.14)
├── pnpm-workspace.yaml   # PNPM workspace manifest
├── package.json          # Root PNPM package (private)
├── .env.example          # Environment variables template (copy to .env)
├── .env                  # Local env — NEVER commit
├── .gitignore
├── Start Sonny.cmd       # One-click launcher (Windows, like OpenUltron)
└── README.md
```

## Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| Node.js | 22.22+ | Runs the three Node.js apps |
| PNPM | 9+ | Monorepo package manager (`pnpm install`) |
| Python | 3.14 | Runs the Python core modules (`pyproject.toml`) |

## Get started

```bash
# 1. Copy the env template and fill in your NVIDIA API key + ports
copy .env.example .env

# 2. Install all Node.js dependencies (one command for the whole monorepo)
pnpm install

# 3. Install the Python core (optional, for reasoning/memory/skills)
python -m pip install -e .

# 4. Run the apps
pnpm start            # sonny + be_sonny + nvidia_nim together
# or one at a time:
pnpm dev:sonny
pnpm dev:be_sonny
pnpm dev:nvidia_nim
```

## How the apps talk to each other

```
you  ──▶  sonny (UI, :5173)  ──▶  be_sonny (API, :3001)
                              │
                              ├──▶  nvidia_nim (:3002) ──▶ NVIDIA API endpoint
                              └──▶  Python modules (brain / memory / skills)
```

- **sonny** is the user interface. It sends chat and commands to `be_sonny`.
- **be_sonny** is the backend API. It orchestrates skills, calls `nvidia_nim` for NVIDIA-backed responses, and can invoke the Python core for reasoning/memory.
- **nvidia_nim** is a dedicated Node.js service that wraps the NVIDIA endpoint (`NVIDIA_API_KEY`, `NVIDIA_MODEL`).

## Architecture

Each app owns one port from `.env` and has a single responsibility, mirroring OpenUltron's separation of UI, backend, and model routing.

| App | Role | Port variable | Default port | Talks to |
|-----|------|---------------|--------------|----------|
| sonny | UI (React + Vite + Tailwind) | `SONNY_PORT` | 5173 | be_sonny |
| be_sonny | Backend API (Node.js + Express) | `BE_SONNY_PORT` | 3001 | nvidia_nim, Python modules |
| nvidia_nim | NVIDIA endpoint client (Node.js) | `NVIDIA_NIM_PORT` | 3002 | NVIDIA API |

Request path: **user → sonny (:5173) → be_sonny (:3001) → nvidia_nim (:3002) → NVIDIA endpoint**. When NVIDIA is unreachable, be_sonny replies from a local fallback (OpenUltron-style offline fallback).

```
you  ──▶  sonny (UI, :5173)  ──▶  be_sonny (API, :3001)
                              │
                              ├──▶  nvidia_nim (:3002) ──▶ NVIDIA API endpoint
                              └──▶  Python modules (brain / memory / skills)
```

- **sonny** is the user interface. It sends chat and commands to `be_sonny`.
- **be_sonny** is the backend API. It orchestrates skills, calls `nvidia_nim` for NVIDIA-backed responses, and can invoke the Python core for reasoning/memory.
- **nvidia_nim** is a dedicated Node.js service that wraps the NVIDIA endpoint (`NVIDIA_API_KEY`, `NVIDIA_MODEL`).

## Environment variables

All ports, the NVIDIA key, and the model live in `.env` (copied from `.env.example`). `.env` is gitignored and must never be pushed.

| Variable | Purpose | Default |
|----------|---------|---------|
| `SONNY_PORT` | UI port | 5173 |
| `BE_SONNY_PORT` | Backend port | 3001 |
| `NVIDIA_NIM_PORT` | NVIDIA client port | 3002 |
| `PYTHON_SERVER_PORT` | Python core service port | 8000 |
| `NVIDIA_API_KEY` | NVIDIA endpoint key (starts with `nvapi-`) | required |
| `NVIDIA_BASE_URL` | NVIDIA endpoint base URL | https://integrate.api.nvidia.com/v1 |
| `NVIDIA_MODEL` | Model for nvidia_nim | nvidia/nemotron-3.5-lightning-30b-a3b |
| `SONNY_CREATOR` | Your name, shown to Sonny | User |
| `NODE_ENV` | Runtime environment | development |
| `LOG_LEVEL` | Log verbosity | info |

## Notes

- Every app reads its port and the NVIDIA key from `.env`. Set them once, then `pnpm install` + run.
- Do **not** commit or push `.env` or any changes to a remote branch unless explicitly asked. All work stays local.
- Python 3.14 is enforced in `pyproject.toml` (`requires-python = ">=3.14,<3.15"`).
- All three Node.js apps install with a single `pnpm install` at the repo root (PNPM workspace).

