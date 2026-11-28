# FetchAI 🇮🇳
### AI-Powered Search for Education, Government Services, Finance and More

FetchAI is an India-focused AI search platform designed to make information easier to discover, understand, and access.

From academic resources and government procedures to financial information and everyday research, FetchAI aims to bring useful information together through a simple, intelligent search experience.

Our vision is to make finding reliable information less complicated and more accessible to everyone.

---

## About the Project

Finding accurate information in India can involve navigating multiple websites, government portals, documents and disconnected resources.

FetchAI aims to simplify this experience by providing a unified AI-powered search interface.

Instead of switching between numerous websites, users can search for information through one platform and receive structured, understandable responses.

FetchAI is being developed with an expandable architecture so that additional services, categories and information sources can be integrated over time.

## Core Features

### 1. Academic Search
A dedicated search experience for students and learners.

Planned coverage:
- MSBTE diploma examination resources
- CBSE and NCERT educational resources
- Previous Year Question Papers (PYQs)
- Academic syllabi
- JEE and NEET preparation resources
- UPSC and competitive examination information
- University admissions

### 2. Government Services
Simplifying access to Indian government services and public information.

Planned coverage:
- Aadhaar-related information
- PAN services
- Passport procedures
- Government certificates
- Government schemes
- Citizen services and civic procedures
- Application and documentation guidance

### 3. Finance and Unclaimed Wealth
Helping people discover financial information and understand recovery procedures.

Planned coverage:
- Unclaimed bank deposits
- RBI UDGAM portal information
- IEPFA investor claim procedures
- Scholarships
- Government subsidies
- Financial awareness resources

### 4. Healthcare
Making public healthcare information easier to discover.

Planned coverage:
- Government hospitals
- Public healthcare schemes
- Healthcare services
- Government health programmes

### 5. Careers and Opportunities
Helping users discover educational and professional opportunities.

Planned coverage:
- Government job information
- Internships
- Skill development programmes
- Career guidance
- Employment-related schemes

### 6. Legal Information
Making basic legal and civic information easier to understand.

Planned coverage:
- Basic legal procedures
- Citizen rights
- Government documentation procedures
- Public legal resources

### 7. General AI Search
A general-purpose search experience for:
- Everyday questions
- Research and explanations
- Technology and science
- General knowledge
- Information discovery

---

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Frontend Hosting | GitHub Pages |
| Backend | Cloudflare Workers |
| AI Provider | Groq API |
| AI Model | openai/gpt-oss-120b |
| API Communication | REST API (JSON) |

### Architecture

FetchAI uses a frontend-backend architecture.

1. A user enters a search query through the website.
2. The frontend sends the query to the FetchAI backend.
3. The Cloudflare Worker processes the request.
4. The backend communicates with the Groq API.
5. The generated response is returned to the frontend.
6. FetchAI displays the response to the user.

The AI API key is stored as an encrypted Cloudflare Worker secret rather than exposed in the browser.

---

## Current Project Status

**Development stage: Active Prototype**

| Component | Status |
|---|---|
| Frontend website | Initial version available |
| Cloudflare backend | Deployed |
| Groq API integration | Working and tested |
| AI response generation | Working and tested |
| Frontend-backend integration | In progress |
| Category-based search | Being expanded |
| Source verification and citations | Planned |
| Specialized service integrations | Planned |
| Mobile optimization | Further testing required |

Features marked as planned are part of the development roadmap and should not be considered fully implemented.



## Project Architecture

text
                 USER
                   |
                   v
          FETCHAI FRONTEND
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
           GENERATED RESPONSE
                   |
                   v
          FETCHAI SEARCH UI
```

### Backend API

Production API:

`https://fetchai-api.lakshkunder0.workers.dev`

Search endpoint:

`POST /api/search`

Example request:

```json
{
  "query": "What is MSBTE?",
  "category": "academics",
  "language": "en"
}
```

Health endpoint:

`GET /health`

The backend currently supports the following category identifiers:

- `all`
- `academics`
- `gov`
- `wealth`

Additional specialized categories require corresponding backend development.

---

## Security

FetchAI follows a server-side API key architecture.

- API credentials are stored as Cloudflare Worker secrets.
- API keys must never be committed to GitHub.
- Frontend requests communicate with the backend rather than exposing the Groq API key.
- User-facing AI responses should be rendered safely.
- External sources and information should be verified before being presented as authoritative.

---

## Development Roadmap

### Phase 1: Core Infrastructure
- [x] Initial frontend website
- [x] Cloudflare Worker deployment
- [x] Groq API integration
- [x] Successful AI response generation
- [ ] Complete frontend-backend integration

### Phase 2: Search Experience
- [ ] Expand category architecture
- [ ] Improve Markdown response formatting
- [ ] Implement robust error handling
- [ ] Improve language support
- [ ] Add source attribution and citations

### Phase 3: Specialized Services
- [ ] Academic resource discovery
- [ ] Government service information
- [ ] Unclaimed wealth recovery guidance
- [ ] Financial information and scholarships
- [ ] Healthcare information
- [ ] Career opportunities
- [ ] Legal information

### Phase 4: Platform Expansion
- [ ] Additional trusted information sources
- [ ] Improved search relevance
- [ ] Mobile experience improvements
- [ ] Performance optimization
- [ ] Expanded service integrations

---

## Live Project

Website: https://rockengineer10.github.io/fetch-ai/

GitHub Repository: https://github.com/Rockengineer10/fetch-ai

Backend: Cloudflare Workers

---

## Vision

FetchAI is being built around one simple idea:

Information should be accessible without making people search everywhere for it.

Our long-term goal is to build an expandable, AI-powered information platform that connects people with useful educational resources, public services, financial information, and trusted knowledge.

This project is actively developing, and its capabilities will expand as we implement new services and integrations.

---

## Developer

Created by: Rockengineer10

Project: FetchAI

Focus Areas: Artificial Intelligence, Search Technology, Education, Public Services and Information Accessibility.

---

*FetchAI — Find information. Understand more. Move forward.*
