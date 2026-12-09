# AI-BUDDY — Intern Assistant

## Description
AI-BUDDY is a Full-stack application - an AI agent that helps Avito interns with daily tasks, progress tracking, and chat communication. The backend is written in Golang using the Fiber framework, and the frontend is on React + TypeScript with Vite. The application integrates with NVIDIA models for generating text responses and embeddings.

## Technologies

| Layer | Technologies |
|------|------------|
| **Backend** | Golang 1.27.1, Fiber, go-openai, PostgreSQL with pgvector extension, Redis |
| **Frontend** | React 19, TypeScript, Vite |
| **Containerization** | Docker & Docker Compose |
| **AI Models** | NVIDIA Nemotron (LLM), NVIDIA embedding model (integration via ai-gateway.kilo.ai and build.nvidia.com) |

## Requirements

- **Golang** 1.27.1 or higher
- **Node.js** 22 or higher (with npm)
- **Docker** and **Docker Compose**
- **NVIDIA API keys**:
  - Model `nvidia/nemotron-3-ultra-550b-a55b:free` (provider: [kilo.ai](https://app.kilo.ai/profile))
  - Embedding model `nvidia/nemotron-3.5-embed-8b` (provider: [build.nvidia.com](https://build.nvidia.com/))
- **PostgreSQL** 18 with pgvector extension (for Windows see instruction [pgvector_pgsql_windows](https://github.com/andreiramani/pgvector_pgsql_windows))
- **Socks5 proxy** IP address and port (with active VPN configuration, you can check the IP and SOCKS5 proxy in the application (e.g., Happ -> Settings -> Allow LAN connection -> current IP and SOCKS5 proxy))
- **Redis** official Docker image, running on port 6379 (https://hub.docker.com/_/redis)

## Local Running

### Backend

1. Go to the backend folder:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   go mod tidy
   ```
3. Run migrations (pre-create the `chunks` database in PostgreSQL):
   ```bash
   go run agent/cmd/migrator/main.go -storage-path postgres://postgres:your_password@localhost:5432/chunks?sslmode=disable -migrations-path ./migrations -migrations-table migrations
   ```
4. Run the ingestion script:
   ```bash
   go run agent/cmd/ingest/main.go
   ```
5. Run the agent with authorization:
   ```bash
   go run agent/cmd/agent/main.go
   ```
   The backend will listen on port **8080**. CORS is configured to allow requests from port **3000**.

### Frontend

1. Go to the frontend folder:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm ci
   ```
3. Run the dev server:
   ```bash
   npm run dev
   ```
   Vite will listen on `0.0.0.0:3000`. Open <http://localhost:3000>.

> **Note**: The frontend proxies requests starting with `/api` to the backend at `http://localhost:8080`. The backend address can be changed via the `BACKEND_PROXY_TARGET` variable.

### Docker (running images)
**Backend**

Build from the repository root (previously run Docker image with Redis on port 6379):

```bash
docker build -t ai-buddy-backend ./backend
```

Setup with nessesary enviromental variables:

```bash
docker run -d --name ai-buddy-backend -p 8080:8080 \
  -e API_KEY="api key for nvidia/nemotron-3-ultra-550b-a55b:free (provider - https://app.kilo.ai/profile)" \
  -e BASE_URL="https://ai-gateway.kilo.ai/api/v1" \
  -e MODEL_ID="nvidia/nemotron-3-ultra-550b-a55b:free" \
  -e LLM_STREAM=true \
  -e AUTH_COOKIE_NAME=auth_session \
  -e AUTH_COOKIE_SECURE=false \
  -e AUTH_COOKIE_SAME_SITE=lax \
  -e CORS_ALLOWED_ORIGINS=http://localhost:3000 \
  -e REDIS_ADDR=host.docker.internal:6379 \
  -e HTTP_PROXY=socks5://Ip4-address:port \
  -e HTTPS_PROXY=socks5://Ip4-address:port \
  -e NO_PROXY=localhost,127.0.0.1,host.docker.internal \
  -e EMBED_URL="https://integrate.api.nvidia.com/v1/embeddings" \
  -e EMBED_KEY="api key for nvidia/nemotron-3.5-embed-8b (провайдер - https://build.nvidia.com/)" \
  -e EMBED_MODEL="nvidia/nemotron-3.5-embed-8b" \
    -e DB_HOST=localhost \
    -e DB_PORT=5432 \
    -e DB_USER=postgres \
    -e DB_PASSWORD=your_password \
    -e DB_NAME=chunks \
    -e DB_SSLMODE=disable \
  -e DATABASE_URL=postgres://postgres:your_password@host.docker.internal:5432/chunks?sslmode=disable \
  
  ai-buddy-backend
```
**Frontend**

Docker-image uses Node/Vite Preview.

Build from the repository root:

```bash
docker build -t ai-buddy-frontend ./frontend
```

Setup with backend, awaliable on the host-machine:

```bash
docker run -d --name ai-buddy-frontend -p 3000:3000 \
  -e BACKEND_PROXY_TARGET=http://host.docker.internal:8080 \
  ai-buddy-frontend
```

If frontend and backend at the same Docker-host right now, set
`BACKEND_PROXY_TARGET` like backend-service address, for example
`http://backend:8080`.


### Docker (однокомандный запуск)

From the root:

```bash
docker compose up --pull always -d
```

All services will be raised: backend, frontend, PostgreSQL and Redis.

## Environmental variables

Here's the file in the project root `.env.example`. Copy at `.env` and fill nessesary variables:

- `API_KEY` — NVIDIA api key (kilo.ai)
- `BASE_URL` — base URL ai-gateway (`https://ai-gateway.kilo.ai/api/v1` by default)
- `MODEL_ID` — model id (`nvidia/nemotron-3-ultra-550b-a55b:free` by default)
- `EMBED_KEY` — embedding model key(build.nvidia.com)
- `EMBED_MODEL` — embedding model name (`nvidia/nemotron-3.5-embed-8b` by default)
- `DB_USER`, `DB_PASSWORD`, `DB_NAME` — datas for PostgreSQL connection
- `DATABASE_URL` — full database URL 
- `REDIS_ADDR` — Redis address (`localhost:6379` for local setup or `host.docker.internal:6379` for Docker)
- `HTTP_PROXY`, `HTTPS_PROXY` — proxy (socks5)
- `NO_PROXY` — proxy exeptions
- `AUTH_COOKIE_NAME`, `AUTH_COOKIE_SECURE`, `AUTH_COOKIE_SAME_SITE` — authorization settings
- `CORS_ALLOWED_ORIGINS` — allowed origins (`http://localhost:3000` by default)
- `AUTH_SESSION_TTL` — time to live for session (`24h` by default)
- `BACKEND_PROXY_TARGET` — backend address

## API endpoints

| Method | Andpoint | Description |
|-------|----------|----------|
| `POST` | `/auth/login` | Authorization |
| `POST` | `/auth/logout` | Logout |
| `POST` | `/auth/me` | User' recover by current cookie |
| `POST` | `/chat` | Sendind request to server (only for interns) |
| `GET` | `/stream` | Agent's answers streaming (SSE) |
| `GET` | `/health` | Healthcheck (awaliable from terminal/Powershell) |

### Authorization data
| Login | Password | Role |
|-------|----------|----------|
| e.smirnova | Password123! | Стажёр |
| d.volkov | MentorPass123! | Руководитель |
| e.smirnova | ManagerPass123! | Руководитель |

## Project Structure

```
Hack&Change/
├── backend/           # Backend on Go
│   ├── agent/         # Agent's logic
│   ├── migrations/    # DB migrations
│   ├── playbook-master # Avito documentation 
│   ├── env.example # remember to use your own keys and proxy server!!!
│   ├── go.mod # dependencies
│   ├── go.sum # dependency hash functions 
│   ├── Dockerfile #docker-image 
│   ├── intern_questions/md # intern's questions - also in user interface
│   ├── .env           # Local enviromental variables
│   └── README.md      # Backend documentation
├── frontend/          # Frontend, React + Vite
│   ├── Dockerfile #docker-image
│   ├── src/           # React source code
│   ├── package.json
│   └── README.md      # Frontend documentation
├── compose.yaml # Orchestration of all services
├── gitignore # indices of untracked files
├── .env.example       # Example environment variables
├── .env               # File with real data (gitignore)
└── README.md          # This file
```

## Team Roles and Completed Tasks

### AI-ingeneer and backend developer(Daria)
- Designed the agent architecture 
- Added HTTP-only cookie-based authorization 
- Implemented ReAct scheme for one-agent step 
- Implemented RAG pipeline 
- Established database connection 
- Used Open-AI compatible client for connecting to cloud models 
- Implemented Redis for saving authorized session cache for one day 
- Configured CORS to avoid request blocking from different ports
- 100% module test coverage 
- Team captain - communications, people selection

### Web-designer(Nina)
- Developed AI-Buddy interface design
- Thought out the structure and placement of elements on main screens
- Developed authorization, chat, intern personal cabinet, and team leader cabinet screens
- Worked out task, documents, FAQ, and team information sections
- Selected colors, fonts, and interface design while considering Avito's corporate style
- Used brand main colors and tried to maintain visual similarity with Avito products
- Developed presentation design in the same style

### Frontend developer(Arsen)
- Implemented AI-Buddy interface on React and TypeScript according to the design
- Assembled authorization, chat, intern personal cabinet, and team leader cabinet screens
- Implemented tasks, documents, FAQ, and team card sections
- Connected entry and exit to backend via HTTP-only cookie
- Closed cabinet pages: without authorization, entry opens, menu depends on role
- Connected intern chat via SSE: response comes as a stream, employee cards are shown separately
- Saved chat history for the session and cleared it on exit
- Connected tasks and documents from Markdown and made them viewable in the interface
- Covered application code with tests more than 80%
- Prepared local and Docker frontend launch

### Product and BI analyst(Vladimir)
- Formed MVP scope
- Created system prompt
- Created synthetic data - JSON intern and team profiles, documents for RAG system, tasks, FAQ, test questions
- Created product presentation structure and text
- Created metrics in the team leader cabinet
- Organized workflows, controlled deadlines

### Product analyst(Anna)
- Developed user scenarios for intern and manager
- Described scenario logic for non-standard situations (escalation, refusal) with AI-buddy