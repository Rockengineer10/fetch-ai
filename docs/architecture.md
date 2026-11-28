# FetchAI - System Architecture

## 1. Overview

FetchAI is an AI-powered information search platform focused on Indian education, government services, financial information and general knowledge.

The platform uses a frontend-backend architecture to process user queries and generate AI-powered responses.

## 2. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Frontend Hosting | GitHub Pages |
| Backend | Cloudflare Workers |
| AI Provider | Groq API |
| AI Model | openai/gpt-oss-120b |
| Communication | REST API with JSON |

## 3. System Architecture

```text
                 USER
                   |
                   v
             FETCHAI WEBSITE
              HTML / CSS / JS
                   |
                   v
             CLOUDFLARE WORKER
                Backend API
                   |
                   v
                GROQ API
             GPT-OSS-120B
                   |
                   v
             AI RESPONSE
                   |
                   v
             FETCHAI WEBSITE
```

## 4. Frontend

The frontend provides the user interface for:

- Entering search queries.
- Selecting search categories.
- Selecting response languages.
- Displaying AI-generated answers.
- Managing search history and saved responses.

The website is hosted through GitHub Pages.

Website: https://rockengineer10.github.io/fetch-ai/

## 5. Backend

The backend runs on Cloudflare Workers.

Production endpoint:

https://fetchai-api.lakshkunder0.workers.dev

Search endpoint:

`POST /api/search`

Health endpoint:

`GET /health`

The backend receives search requests, communicates with the configured AI provider and returns generated responses.

## 6. Example API Request

```json
{
  "query": "What is MSBTE?",
  "category": "academics",
  "language": "en"
}
```

## 7. AI Integration

FetchAI currently uses Groq as its AI provider.

Configured model:

`openai/gpt-oss-120b`

The Groq API key is stored as an encrypted Cloudflare Worker secret. It must never be exposed in frontend code or committed to the repository.

## 8. Current Backend Categories

The backend currently supports:

- `all`
- `academics`
- `gov`
- `wealth`

Additional specialized categories require future backend development.

## 9. Security Considerations

- Keep API credentials server-side.
- Never commit secret keys to GitHub.
- Validate incoming requests.
- Restrict cross-origin requests to approved origins.
- Render AI-generated content safely.
- Validate external links before displaying them.

## 10. Future Architecture Expansion

Future development may introduce:

- Additional specialized search categories.
- Trusted external information sources.
- Source citations and verification.
- Dedicated government service integrations.
- Academic resource discovery.
- Financial and unclaimed wealth information services.
- Improved multilingual support.

---

**Project:** FetchAI  
**Repository:** https://github.com/Rockengineer10/fetch-ai  
**Status:** Active development
