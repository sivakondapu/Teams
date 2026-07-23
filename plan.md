# RAG ↔ Microsoft Teams Integration Plan (AWS Hosted)

## Overview

Connect the existing local RAG application (FastAPI + ChromaDB + LangGraph pipeline)
to Microsoft Teams as a conversational bot, with all infrastructure hosted on AWS.

> **Important:** Microsoft Teams bots must be *registered* with Microsoft — this
> requires a free Azure Bot Service registration (just an app ID + secret). The bot
> itself and all backend services run entirely on AWS; Azure is used only as a relay.

---

## Current RAG Application Summary

| Component        | Technology                  | Local Port |
|------------------|-----------------------------|------------|
| Backend API      | FastAPI (Python)             | 8000       |
| Frontend         | React/Vite                  | 5173       |
| Vector Store     | ChromaDB                    | 8001       |
| Database         | PostgreSQL                  | 5432       |
| Message Queue    | RabbitMQ                    | 5672       |
| Object Storage   | MinIO                       | 9000       |
| Auth             | Clerk (RS256 JWT)           | —          |
| LLM Pipeline     | LangGraph (OpenAI/Anthropic)| —          |

**Key API endpoint used by the bot:**
```
POST http://<backend>/api/v1/chat/query
X-Bot-Api-Key: <secret>

{
  "question": "string",
  "top_k": 5,
  "chat_history": []
}
```

---

## Target Architecture

```
Teams User
    │
    ▼
Microsoft Teams
    │  (Bot Framework Activity — HTTPS)
    ▼
Azure Bot Service  ─────────────── (free registration only, no compute here)
    │
    │  HTTPS POST /api/messages
    ▼
┌─────────────────────────────────────────────────────────┐
│  AWS                                                    │
│                                                         │
│  API Gateway (HTTP API)                                 │
│       │                                                 │
│       ▼                                                 │
│  ECS Fargate — Teams RAG Bot (Node.js)                  │
│       │  maintains chat_history per user                │
│       │  POST /api/v1/chat/query                        │
│       ▼                                                 │
│  ECS Fargate — RAG Backend (FastAPI)                    │
│       ├── ECS Fargate — ChromaDB                        │
│       ├── Amazon RDS (PostgreSQL)                       │
│       ├── Amazon MQ (RabbitMQ)                          │
│       └── Amazon S3  (replaces MinIO)                   │
│                                                         │
│  Amazon ECR  — container images                         │
│  AWS Secrets Manager — API keys, credentials           │
│  Application Load Balancer — public HTTPS for bot      │
└─────────────────────────────────────────────────────────┘
```

---

## AWS Services Used

| Purpose                    | AWS Service                    | Replaces              |
|----------------------------|--------------------------------|-----------------------|
| Container hosting (bot)    | ECS Fargate                    | Azure App Service     |
| Container hosting (RAG)    | ECS Fargate                    | Azure Container Apps  |
| Container registry         | Amazon ECR                     | Azure ACR             |
| PostgreSQL                 | Amazon RDS (PostgreSQL 16)     | local Docker postgres |
| RabbitMQ                   | Amazon MQ (RabbitMQ)           | local Docker rabbitmq |
| Object storage             | Amazon S3                      | MinIO                 |
| Secrets                    | AWS Secrets Manager            | .env files            |
| Load balancer / HTTPS      | ALB + ACM certificate          | ngrok (dev only)      |
| DNS                        | Amazon Route 53 (optional)     | —                     |
| Logging                    | Amazon CloudWatch Logs         | local stdout          |
| Container orchestration    | Amazon ECS (Fargate)           | docker compose        |

---

## Prerequisites

### AWS
- [ ] AWS account with admin IAM user or SSO
- [ ] AWS CLI v2 installed and configured (`aws configure`)
- [ ] `docker` installed locally (for building images)
- [ ] Terraform or AWS CDK (optional, for IaC — recommended)

### Microsoft (still required for Teams)
- [ ] Microsoft 365 account with Teams
- [ ] Azure account (free tier) — **only** for Bot Service registration
- [ ] Azure CLI (`az`) — or use Azure Portal

### Development tools
- [ ] Node.js 18+ (Teams bot)
- [ ] ngrok (for local development only)

---

## Phase 1 — Add Bot Auth to RAG Backend

The Teams bot cannot use Clerk's UI login flow. Add an `X-Bot-Api-Key` bypass.

### 1.1 Update `backend/app/core/config.py`

```python
bot_api_key: str = Field(default="", env="BOT_API_KEY")
```

### 1.2 Update `backend/app/api/deps.py`

```python
async def get_bot_or_user(
    request: Request,
    current_user: CurrentUser | None = Depends(get_current_user_optional),
) -> CurrentUser:
    api_key = request.headers.get("X-Bot-Api-Key")
    if api_key and api_key == get_settings().bot_api_key:
        return CurrentUser(
            user_id=f"teams-bot",
            groups=["bot"],
            email="teams-bot@internal",
        )
    if current_user:
        return current_user
    raise HTTPException(status_code=401, detail="Unauthorized")
```

### 1.3 Update chat route to use `get_bot_or_user`

In `backend/app/api/routes/chat.py`:

```python
current_user: CurrentUser = Depends(get_bot_or_user),  # was get_current_user
```

### 1.4 Add to `backend/.env`

```
BOT_API_KEY=<generate-with: openssl rand -hex 32>
```

---

## Phase 2 — Build the Teams Bot (Node.js)

### 2.1 Project structure

```
Teams/
├── bot/
│   ├── src/
│   │   ├── index.ts              # restify HTTP server
│   │   ├── bot.ts                # TeamsActivityHandler
│   │   ├── ragClient.ts          # calls RAG /chat/query
│   │   └── conversationStore.ts  # in-memory chat_history per user
│   ├── Dockerfile
│   ├── package.json
│   ├── tsconfig.json
│   └── .env
├── appManifest/
│   ├── manifest.json
│   ├── color.png   (192x192)
│   └── outline.png (32x32)
├── infra/                        # Terraform or CDK (Phase 5)
└── plan.md
```

### 2.2 Install dependencies

```bash
mkdir -p bot/src && cd bot
npm init -y
npm install botbuilder axios dotenv restify
npm install -D typescript @types/node @types/restify ts-node
```

### 2.3 `bot/src/ragClient.ts`

```typescript
import axios from 'axios';

const RAG_BASE = process.env.RAG_BASE_URL!;
const BOT_API_KEY = process.env.BOT_API_KEY!;

export interface RagResult {
  answer: string;
  sources: Array<{ source: string; score: number; preview: string; page?: number }>;
  retrieved_chunks: number;
  llm_mode: string;
}

export async function queryRag(
  question: string,
  chat_history: Array<{ role: string; content: string }>
): Promise<RagResult> {
  const { data } = await axios.post(
    `${RAG_BASE}/api/v1/chat/query`,
    { question, top_k: 5, chat_history },
    { headers: { 'X-Bot-Api-Key': BOT_API_KEY }, timeout: 30000 }
  );
  return data;
}
```

### 2.4 `bot/src/bot.ts`

```typescript
import { TeamsActivityHandler, TurnContext, CardFactory } from 'botbuilder';
import { queryRag, RagResult } from './ragClient';

type Message = { role: string; content: string };
const historyStore = new Map<string, Message[]>();

export class RagTeamsBot extends TeamsActivityHandler {
  constructor() {
    super();

    this.onMessage(async (context: TurnContext, next) => {
      const userId = context.activity.from.id;
      const question = (context.activity.text ?? '').trim();
      if (!question) return next();

      await context.sendActivity({ type: 'typing' });

      const history = historyStore.get(userId) ?? [];

      try {
        const result = await queryRag(question, history);

        // Keep last 10 exchanges (20 messages)
        history.push({ role: 'user', content: question });
        history.push({ role: 'assistant', content: result.answer });
        historyStore.set(userId, history.slice(-20));

        await context.sendActivity({
          attachments: [CardFactory.adaptiveCard(buildCard(result))],
        });
      } catch (err) {
        await context.sendActivity(
          'Sorry, the RAG service is unavailable. Please try again.'
        );
      }
      await next();
    });
  }
}

function buildCard(r: RagResult) {
  return {
    type: 'AdaptiveCard',
    version: '1.4',
    body: [
      { type: 'TextBlock', text: r.answer, wrap: true },
      {
        type: 'TextBlock',
        text: `Sources — ${r.retrieved_chunks} chunks retrieved`,
        weight: 'Bolder',
        spacing: 'Medium',
      },
      ...r.sources.slice(0, 3).map((s) => ({
        type: 'TextBlock',
        text: `• **${s.source}** (score ${s.score.toFixed(2)}) — ${s.preview.slice(0, 120)}…`,
        wrap: true,
        size: 'Small',
        color: 'Accent',
      })),
    ],
  };
}
```

### 2.5 `bot/src/index.ts`

```typescript
import * as restify from 'restify';
import { BotFrameworkAdapter } from 'botbuilder';
import { RagTeamsBot } from './bot';
import * as dotenv from 'dotenv';
dotenv.config();

const adapter = new BotFrameworkAdapter({
  appId: process.env.MicrosoftAppId,
  appPassword: process.env.MicrosoftAppPassword,
});

const bot = new RagTeamsBot();
const server = restify.createServer();
server.use(restify.plugins.bodyParser());

server.post('/api/messages', (req, res) => {
  adapter.processActivity(req, res, (ctx) => bot.run(ctx));
});

server.listen(3978, () => console.log('Teams RAG bot listening on :3978'));
```

### 2.6 `bot/Dockerfile`

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
RUN npm run build
EXPOSE 3978
CMD ["node", "dist/index.js"]
```

### 2.7 `bot/.env` (local dev only — use Secrets Manager in prod)

```
MicrosoftAppId=<from-azure-bot-registration>
MicrosoftAppPassword=<from-azure-bot-registration>
RAG_BASE_URL=http://localhost:8000
BOT_API_KEY=<same-value-as-backend-BOT_API_KEY>
```

---

## Phase 3 — Microsoft Bot Registration (Azure — free)

This step is required by Microsoft regardless of where you host.

### 3.1 Create registration (Azure Portal or CLI)

```bash
az login
az bot create \
  --resource-group rg-rag-bot-reg \
  --name rag-teams-bot \
  --kind registration \
  --sku F0 \
  --appid $(az ad app create --display-name rag-teams-bot --query appId -o tsv)
```

Or in Azure Portal:
1. Create resource → **Azure Bot** → kind: **Multi Tenant**
2. Messaging endpoint: `https://<your-alb-dns>/api/messages` (set after Phase 5)
3. Save **App ID** and create a **Client Secret**
4. Channels → Add **Microsoft Teams**

---

## Phase 4 — Teams App Manifest

### 4.1 `appManifest/manifest.json`

```json
{
  "$schema": "https://developer.microsoft.com/json-schemas/teams/v1.17/MicrosoftTeams.schema.json",
  "manifestVersion": "1.17",
  "version": "1.0.0",
  "id": "<MicrosoftAppId>",
  "packageName": "com.yourorg.ragbot",
  "developer": {
    "name": "Your Org",
    "websiteUrl": "https://your-org.com",
    "privacyUrl": "https://your-org.com/privacy",
    "termsOfUseUrl": "https://your-org.com/terms"
  },
  "name": { "short": "RAG Assistant", "full": "Enterprise RAG Knowledge Assistant" },
  "description": {
    "short": "Ask questions about your documents",
    "full": "Retrieval-Augmented Generation bot powered by your internal knowledge base"
  },
  "icons": { "color": "color.png", "outline": "outline.png" },
  "accentColor": "#FF9900",
  "bots": [
    {
      "botId": "<MicrosoftAppId>",
      "scopes": ["personal", "team", "groupchat"],
      "supportsFiles": false,
      "isNotificationOnly": false
    }
  ],
  "permissions": ["identity", "messageTeamMembers"],
  "validDomains": ["<your-alb-dns>"]
}
```

### 4.2 Package

```bash
cd appManifest
zip -r ../rag-teams-bot.zip manifest.json color.png outline.png
```

Sideload: Teams → Apps → Manage your apps → Upload a custom app → select zip.

---

## Phase 5 — AWS Infrastructure

### 5.1 Amazon ECR — Push Images

```bash
AWS_ACCOUNT=123456789012
AWS_REGION=us-east-1

# Create repositories
aws ecr create-repository --repository-name rag-backend --region $AWS_REGION
aws ecr create-repository --repository-name rag-teams-bot --region $AWS_REGION

# Login
aws ecr get-login-password --region $AWS_REGION \
  | docker login --username AWS --password-stdin $AWS_ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com

# Build & push RAG backend
cd "Rag Training/RAG"
docker build -t rag-backend ./backend
docker tag rag-backend $AWS_ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com/rag-backend:latest
docker push $AWS_ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com/rag-backend:latest

# Build & push Teams bot
cd "../../Teams/bot"
docker build -t rag-teams-bot .
docker tag rag-teams-bot $AWS_ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com/rag-teams-bot:latest
docker push $AWS_ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com/rag-teams-bot:latest
```

### 5.2 Managed Data Services

```bash
# Amazon RDS — PostgreSQL 16
aws rds create-db-instance \
  --db-instance-identifier rag-postgres \
  --db-instance-class db.t3.micro \
  --engine postgres \
  --engine-version 16 \
  --master-username rag_user \
  --master-user-password <password> \
  --db-name rag_db \
  --storage-type gp3 \
  --allocated-storage 20

# Amazon MQ — RabbitMQ (replaces docker rabbitmq)
aws mq create-broker \
  --broker-name rag-rabbitmq \
  --engine-type RABBITMQ \
  --engine-version 3.13 \
  --host-instance-type mq.t3.micro \
  --users Username=rag_user,Password=<pass>,Groups=administrator \
  --deployment-mode SINGLE_INSTANCE

# Amazon S3 — replaces MinIO
aws s3api create-bucket \
  --bucket rag-documents-$AWS_ACCOUNT \
  --region $AWS_REGION
```

### 5.3 AWS Secrets Manager — Store Credentials

```bash
aws secretsmanager create-secret \
  --name /rag/bot \
  --secret-string '{
    "MicrosoftAppId": "<id>",
    "MicrosoftAppPassword": "<secret>",
    "BOT_API_KEY": "<key>",
    "OPENAI_API_KEY": "<key>",
    "ANTHROPIC_API_KEY": "<key>",
    "DATABASE_URL": "postgresql+psycopg://rag_user:<pass>@<rds-endpoint>:5432/rag_db",
    "RABBITMQ_URL": "amqp://rag_user:<pass>@<mq-endpoint>:5671/"
  }'
```

### 5.4 ECS Fargate — Task Definitions

Create an ECS cluster and two task definitions:

**`rag-backend` task** (1 vCPU, 2 GB):
- Image: `$ECR/rag-backend:latest`
- Port: 8000
- Env vars sourced from Secrets Manager
- `CHROMA_HOST`: point to a ChromaDB Fargate service or EC2

**`rag-teams-bot` task** (0.5 vCPU, 1 GB):
- Image: `$ECR/rag-teams-bot:latest`
- Port: 3978
- Env vars: `MicrosoftAppId`, `MicrosoftAppPassword`, `RAG_BASE_URL`, `BOT_API_KEY` — all from Secrets Manager

### 5.5 Application Load Balancer

```
ALB (HTTPS 443) ──► Target Group (port 3978) ──► rag-teams-bot ECS tasks
```

- ACM: provision a certificate for your domain (or use the ALB DNS name)
- Listener rule: forward `POST /api/messages` to bot target group
- Update Azure Bot messaging endpoint to `https://<alb-dns>/api/messages`

### 5.6 VPC & Security Groups

```
VPC (10.0.0.0/16)
├── Public subnets  — ALB
└── Private subnets — ECS tasks, RDS, Amazon MQ

Security groups:
  sg-alb:          inbound 443 from 0.0.0.0/0
  sg-bot:          inbound 3978 from sg-alb only
  sg-backend:      inbound 8000 from sg-bot only
  sg-rds:          inbound 5432 from sg-backend only
  sg-mq:           inbound 5671 from sg-backend only
```

---

## Phase 6 — Development Workflow (Local)

During development, use ngrok to avoid deploying after every change:

```bash
# Terminal 1 — start RAG stack
cd "Rag Training/RAG"
docker compose up -d

# Terminal 2 — expose RAG backend
ngrok http 8000
# → https://abc123.ngrok-free.app

# Terminal 3 — run Teams bot locally
cd Teams/bot
RAG_BASE_URL=http://localhost:8000 npx ts-node src/index.ts
# bot listens on :3978

# Terminal 4 — expose bot to Teams
ngrok http 3978
# → https://xyz789.ngrok-free.app

# Update Azure Bot messaging endpoint to https://xyz789.ngrok-free.app/api/messages
```

---

## Phase 7 — Optional Enhancements

| Feature                       | Implementation                                                  |
|-------------------------------|-----------------------------------------------------------------|
| Persistent chat history       | Store per-user history in RDS instead of in-memory Map          |
| Document upload from Teams    | Bot accepts file attachments → uploads to S3 → triggers ingestion |
| Channel / group chat Q&A      | Enable `team` scope; respond only to `@RAG Assistant` mentions  |
| Teams SSO → RAG user mapping  | Map Teams AAD Object ID to Clerk user via email claim           |
| CloudWatch alarms             | Alert on bot error rate, RAG p95 latency                        |
| CI/CD                         | GitHub Actions → ECR push → ECS rolling deploy                  |

---

## Cost Estimate (AWS, Small Team)

| Service                        | Tier / Size          | Monthly Cost |
|--------------------------------|----------------------|--------------|
| ECS Fargate — bot (0.5/1 GB)  | ~720 hrs             | ~$15         |
| ECS Fargate — backend (1/2 GB)| ~720 hrs             | ~$30         |
| ECS Fargate — ChromaDB        | ~720 hrs             | ~$15         |
| Amazon RDS db.t3.micro         | PostgreSQL 16        | ~$15         |
| Amazon MQ mq.t3.micro          | RabbitMQ             | ~$15         |
| Amazon S3                      | < 10 GB              | ~$1          |
| ALB                            | 1 LCU                | ~$18         |
| ECR                            | < 5 GB images        | ~$0.50       |
| Secrets Manager                | 3 secrets            | ~$1          |
| Azure Bot Service              | F0 (free)            | $0           |
| **Total**                      |                      | **~$110/mo** |

> To reduce cost during dev: stop ECS tasks when not in use; use `db.t3.micro` spot
> for RDS; run ChromaDB on a `t3.small` EC2 instead of Fargate.

---

## Milestones

| # | Milestone                                          | Est. Time |
|---|----------------------------------------------------|-----------|
| 1 | Bot API key auth added to RAG backend              | 2 hours   |
| 2 | Teams bot scaffolded, tested locally with ngrok    | 3 hours   |
| 3 | Azure Bot registered + Teams channel enabled       | 1 hour    |
| 4 | Teams app manifest sideloaded, end-to-end test     | 1 hour    |
| 5 | ECR images built and pushed                        | 1 hour    |
| 6 | RDS + Amazon MQ + S3 provisioned                   | 2 hours   |
| 7 | ECS Fargate services running + ALB configured      | 3 hours   |
| 8 | Azure Bot endpoint updated → production test       | 1 hour    |

**Estimated time to first working Teams demo (local): ~1 day**
**Estimated time to full AWS production deploy: 2–3 days**
