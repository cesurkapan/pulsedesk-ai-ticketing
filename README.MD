# PulseDesk

> AI-powered support ticketing. From raw user comments to structured tickets in seconds.

> **About this repository:** PulseDesk was originally created by [Yusuf Kaya](https://github.com/Yusufgoobrr) ([upstream repo](https://github.com/Yusufgoobrr/pulsedesk-ai-ticketing)) and is released under the MIT License. This fork, maintained by [Cesur Kapan](https://github.com/cesurkapan), keeps the full commit history and adds a Vercel deployment (`Dockerfile.vercel`), a configurable AI provider (Groq in production) and an optional PostgreSQL (Neon) profile.

![Java](https://img.shields.io/badge/Java-25-blue)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.0-brightgreen)
![Docker](https://img.shields.io/badge/Docker-ready-blue)
![License](https://img.shields.io/badge/license-MIT-green)

PulseDesk is a full-stack AI-powered ticketing system that ingests user comments from multiple source channels, analyzes their intent and sentiment using an LLM through any OpenAI-compatible chat completions API (Hugging Face by default, Groq in the Vercel deployment), and automatically generates prioritized support tickets. It is designed for support teams that want to eliminate manual ticket triage and reduce response time.

**Live app (Vercel, this fork):** [https://pulsedesk-ai-ticketing.vercel.app](https://pulsedesk-ai-ticketing.vercel.app)<br>
**Live app (Railway, upstream):** [https://pulsedesk-production-18ba.up.railway.app](https://pulsedesk-production-18ba.up.railway.app)

---

## 📑 Table of Contents

- [Features](#-features)
- [Project Structure](#️-project-structure)
- [Getting Started](#-getting-started)
- [Deployment](#-deployment)
- [API Reference](#-api-reference)
- [Roadmap](#️-roadmap)
- [Disclaimer](#-disclaimer)
- [Acknowledgements](#-acknowledgements)
- [License](#-license)

---

## ✨ Features

- **AI-driven ticket generation.** Submitting a comment automatically triggers an LLM that classifies intent and creates a ticket. Non-actionable comments (praise, greetings) are stored without a ticket.
- **Pluggable AI provider.** Base URL and model are configurable (`AI_BASE_URL`, `AI_MODEL`); defaults to Hugging Face `meta-llama/Llama-3.3-70B-Instruct`.
- **Persistent storage option.** In-memory H2 by default; a `neon` profile switches to PostgreSQL for serverless deployments.
- **Automatic priority assignment.** Billing, access, and critical issues are detected and labelled `HIGH`, `MEDIUM`, or `LOW` without manual input.
- **Multi-channel ingestion.** Accepts comments from `APP_REVIEW`, `WEB_FORM`, `CHAT_WIDGET`, and `OTHER` source channels.
- **Paginated REST API.** All list endpoints support `page`, `size`, and `sort` query parameters.
- **Swagger UI.** Interactive API docs available out of the box at `/swagger-ui.html`.
- **Docker ready.** Ships with a multi-stage Dockerfile that builds and runs the full app in a single container.

---

## 🗂️ Project Structure

```
pulsedesk-ai-ticketing/
├── pulsedesk-ui/               # TypeScript frontend dashboard
│   └── src/                    # Components, pages, services
├── src/main/java/org/pulsedesk/
│   ├── ai/                     # LLM client (OpenAI-compatible) and analysis logic
│   ├── comment/                # Comment entity, repository, service, controller
│   ├── ticket/                 # Ticket entity, repository, service, controller
│   ├── config/                 # HTTP client configuration
│   └── exception/              # Global exception handling
├── src/main/resources/
│   ├── static/                 # Built frontend files served by Spring Boot
│   ├── application.properties  # App configuration (H2, Hugging Face defaults)
│   └── application-neon.properties # PostgreSQL (Neon) profile
├── .env.example                # Environment variable template
├── Dockerfile                  # Multi-stage Docker build
├── Dockerfile.vercel           # Container image for Vercel Functions
└── pom.xml                     # Maven dependencies and build config
```

---

## 🚀 Getting Started

### Prerequisites

| Tool | Version |
|------|---------|
| Java (JDK) | 25 |
| Maven | 3.9+ or use the included `mvnw` wrapper |
| Node.js | 22.12+ |
| AI provider API key | Hugging Face token (default) or another OpenAI-compatible provider such as Groq |

### Installation

1. Clone the repository.

```bash
git clone https://github.com/cesurkapan/pulsedesk-ai-ticketing.git
cd pulsedesk-ai-ticketing
```

2. Create your `.env` file from the template and add your token.

```bash
cp .env.example .env
```

3. Run the application. See the [Deployment](#-deployment) section for all available run options.

---

## 🌍 Deployment

This fork is live at **[https://pulsedesk-ai-ticketing.vercel.app](https://pulsedesk-ai-ticketing.vercel.app)** on Vercel (see [Vercel deployment](#vercel-deployment-this-fork)). The upstream app runs on Railway at [https://pulsedesk-production-18ba.up.railway.app](https://pulsedesk-production-18ba.up.railway.app).

### Configuration

| Variable | Default | Purpose |
|----------|---------|---------|
| `HF_TOKEN` | – | API key sent as `Bearer` token to the AI provider (Hugging Face or e.g. Groq). |
| `AI_BASE_URL` | `https://router.huggingface.co/v1` | OpenAI-compatible chat completions base URL. |
| `AI_MODEL` | `meta-llama/Llama-3.3-70B-Instruct` | Model ID sent to the provider. |
| `SPRING_PROFILES_ACTIVE` | – | Set to `neon` to use PostgreSQL (reads `PGHOST`, `PGDATABASE`, `PGUSER`, `PGPASSWORD`). |

### Vercel deployment (this fork)

The app runs as a container on Vercel Functions, built from `Dockerfile.vercel`. Because serverless instances are stateless and scale to zero, data is stored in Neon PostgreSQL instead of in-memory H2.

1. Install the Vercel CLI and link the project: `vercel link`.
2. Add Neon from the Vercel Marketplace (Storage → Neon, free plan) and connect it to the project. This injects the `PG*` variables.
3. Set environment variables: `SPRING_PROFILES_ACTIVE=neon`, `AI_BASE_URL=https://api.groq.com/openai/v1`, `AI_MODEL=openai/gpt-oss-120b`, and `HF_TOKEN=<your Groq API key>`.
4. Deploy: `vercel deploy --prod`.

Groq is used here because Hugging Face Inference Providers no longer include free monthly credits for free accounts.

### Run it yourself

You can also run it using any of the three options below. All options need an AI provider key passed as `HF_TOKEN` (a Hugging Face token with the defaults).

#### Option 1. Docker Hub

Pull and run the published image from [`yusufgoobrr/pulsedesk`](https://hub.docker.com/r/yusufgoobrr/pulsedesk).

```bash
docker run -p 8080:8080 --env HF_TOKEN=your_token_here yusufgoobrr/pulsedesk
```

#### Option 2. Build and run the JAR

```bash
./mvnw clean package -DskipTests
```

On Unix:

```bash
HF_TOKEN=your_token_here java -jar target/pulsedesk-0.0.1-SNAPSHOT.jar
```

On Windows:

```cmd
set HF_TOKEN=your_token_here
java -jar target/pulsedesk-0.0.1-SNAPSHOT.jar
```

#### Option 3. Run from source

```bash
./mvnw spring-boot:run
```

On Windows:

```cmd
mvnw.cmd spring-boot:run
```

Make sure your `.env` file has `HF_TOKEN` set before running.

All options serve the app at `http://localhost:8080`.

---

## 📖 API Reference

### Comments

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/comments` | List all comments (paginated). |
| `POST` | `/api/v1/comments` | Submit a comment and trigger AI ticket generation. |

**POST `/api/v1/comments` request body**

| Field | Type | Description |
|-------|------|-------------|
| `comment` | `string` | The user comment text to analyse. |
| `author` | `string` | Author name or identifier. |
| `sourceChannel` | `string` | One of `APP_REVIEW`, `WEB_FORM`, `CHAT_WIDGET`, `OTHER`. |

### Tickets

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/tickets` | List all generated tickets (paginated). |
| `GET` | `/api/v1/tickets/{id}` | Retrieve a single ticket by ID. |

All list endpoints accept `page`, `size`, and `sort` query parameters.

---

## 🗺️ Roadmap

- [x] Persist data with PostgreSQL (Neon profile).
- [ ] Add database migrations with Flyway.
- [ ] Add ticket status transitions (`OPEN` → `IN_PROGRESS` → `RESOLVED`).
- [ ] Support ticket assignment to specific agents.
- [ ] Add authentication and role-based access control.

---

## 🤖 Disclaimer

The `pulsedesk-ui` frontend was built with the assistance of AI through vibe coding. It is functional and serves as a dashboard for the backend API, but may not follow all conventional frontend best practices. Contributions are welcome.

---

## 🙏 Acknowledgements

- [Spring Boot](https://spring.io/projects/spring-boot) — application framework.
- [Hugging Face](https://huggingface.co) — inference API and NLP models.
- [SpringDoc OpenAPI](https://springdoc.org) — automatic Swagger UI generation.
- [spring-dotenv](https://github.com/paulschwarz/spring-dotenv) — `.env` file integration for Spring Boot.
- [H2 Database](https://h2database.com) — embedded SQL database for development.
- [Groq](https://groq.com) — OpenAI-compatible inference used by the Vercel deployment.
- [Neon](https://neon.com) — serverless PostgreSQL.
- [Vercel](https://vercel.com) — hosting (container runtime).

---

## 📄 License

This project is licensed under the [MIT License](./LICENSE). Free for personal and commercial use.
