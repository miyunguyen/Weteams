# WeTeams

A multi-tenant team chat platform on top of [Rocket.Chat](https://rocket.chat). A central admin console provisions an isolated chat workspace for each tenant, and a Rocket.Chat app adds join codes and an AI assistant.

> WeTeams is a personal project. Review the [Security notes](#security-notes) before exposing it to the internet.

## Features

**Admin console**
- Sign in with role-based access (super admin, tenant admin)
- Provision, restart and deprovision tenant workspaces
- Follow deployment status in real time and read tenant logs
- Manage tenant users (including spreadsheet import), teams and channels

**Inside Rocket.Chat**
- `/weteams-ai <prompt>`: ask questions using the room history as context
- **AI Summarize** button in the message box
- **Join team** by code
- Room creation, deletion and member leave are synced to the admin backend

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14, React 18, Tailwind CSS, Socket.IO client |
| Backend | NestJS 11, Prisma 7, JWT, Socket.IO, Swagger |
| Control-plane database | PostgreSQL 15 |
| Tenant workspace | Rocket.Chat 8, MongoDB, NATS |
| Chat extension | Rocket.Chat Apps Engine, Google Gemini API |
| Operations | Docker Compose, GitHub Actions |

## Architecture

One shared control plane manages many tenant stacks. Each tenant runs as its own Compose project with its own Rocket.Chat, MongoDB and NATS.

```mermaid
flowchart TB
    Admin["Administrator"] --> FE["Next.js admin console"]
    subgraph CP["Control plane, shared"]
        FE -->|"REST and Socket.IO"| BE["NestJS API"]
        BE --> PG[("PostgreSQL")]
    end
    BE -->|"Docker socket, compose up and down"| T1
    BE -->|"Docker socket, compose up and down"| T2
    subgraph T1["Tenant A"]
        R1["Rocket.Chat + WeTeams app"] --> M1[("MongoDB")]
        R1 --> N1["NATS"]
    end
    subgraph T2["Tenant B"]
        R2["Rocket.Chat + WeTeams app"] --> M2[("MongoDB")]
        R2 --> N2["NATS"]
    end
    R1 -.->|"room and member sync"| BE
    R1 -.->|"prompt and chat history"| G["Gemini API"]
```

### Provisioning flow

```mermaid
sequenceDiagram
    actor A as Super admin
    participant API as NestJS API
    participant DB as PostgreSQL
    participant D as Docker
    participant RC as Tenant Rocket.Chat
    A->>API: POST /v1/tenants
    API->>DB: Save tenant as DEPLOYING
    API->>D: compose up with tenant env file
    alt compose fails
        API->>D: compose down -v
        API->>DB: Mark FAILED
    else compose succeeds
        API->>RC: Log in with retries
        API->>RC: Apply initial settings
        API-->>A: Tenant details and status
    end
```

Status changes are pushed to the console over the `/tenants` Socket.IO namespace. If Rocket.Chat is not ready after all retries, the tenant stays `DEPLOYING` and login can be retried.

## Project structure

```text
web-admin/backend     NestJS API and Prisma schema
web-admin/frontend    Next.js admin console
web-admin/compose     Compose file for the control plane
rocketchat-compose    Tenant stack, adapted from Rocket.Chat's Compose files
my-rocket-chat        WeTeams Rocket.Chat app
```

## Getting started

Requirements: Docker with Compose. Each tenant runs a full Rocket.Chat stack, so allow several GB of RAM per tenant.

```bash
git clone https://github.com/miyunguyen/Weteams.git
cd Weteams/web-admin/compose
cp .env.example .env
```

Set these values in `.env`:

```env
DATABASE_URL=postgresql://postgres:postgres@db:5432/web-admin-db
JWT_SECRET=<long random string>
ROCKETCHAT_COMPOSE_DIR=/workspace/rocketchat-compose
ROCKETCHAT_APP_ENGINE_DIR=/workspace/my-rocket-chat
PROVISION_COMPOSE_RUNTIME=docker-compose
NEXT_PUBLIC_API_BASE_URL=http://localhost:3001/v1
NEXT_PUBLIC_SOCKET_URL=http://localhost:3001
```

```bash
docker compose up -d --build
```

| Service | URL |
|---|---|
| Admin console | http://localhost:4001 |
| API | http://localhost:3001/v1 |
| API docs (Swagger) | http://localhost:3001/v1/docs |

The first start creates a super admin from `web-admin/backend/prisma/seed.ts`. Change its password, or edit the seed, before any non-local use.

### Optional settings

| Variable | Purpose |
|---|---|
| `PROVISION_AUTO_DEPLOY_APP_ENGINE` | Install the Rocket.Chat app after provisioning |
| `RC_APPS_COMMAND` | Override the Rocket.Chat apps CLI command |
| `PROVISION_LOGIN_MAX_ATTEMPTS`, `PROVISION_LOGIN_DELAY_MS`, `PROVISION_LOGIN_INITIAL_DELAY_MS` | Tune the post-deploy login retries |

## Rocket.Chat app

Deploy manually with the Apps CLI:

```bash
npm install -g @rocket.chat/apps-cli
cd my-rocket-chat && npm ci
rc-apps deploy --url <workspace-url> -u <admin> -p <password>
```

Then configure the app in the workspace: tenant ID, API URL, Gemini API key and model. The AI features send room messages to Google's API, so tell your users.

## Deployment

Pushing a `v*` tag runs [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which connects to the server over SSH, pulls `main` and rebuilds the backend and frontend. It needs the `SSH_HOST`, `SSH_USERNAME`, `SSH_PRIVATE_KEY`, `SSH_PORT` and `DEPLOY_PATH` secrets. TLS and reverse proxy configuration are not included in this repository.

## Security notes

This project is not hardened for production. At minimum:

- Set a strong `JWT_SECRET` and replace all default passwords
- Review authentication on every API route and keep the API behind a restricted network
- Protect the backend host: it has access to the Docker socket
- Encrypt stored tenant credentials and tokens
- Add versioned database migrations; the startup script otherwise falls back to `prisma db push --accept-data-loss`

## License

[MIT](LICENSE) for the WeTeams code. Files in `rocketchat-compose` keep their own [license](rocketchat-compose/LICENSE). Rocket.Chat itself is subject to its own licensing terms.
