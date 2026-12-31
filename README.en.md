[日本語](README.md) | **English**

# StatsTide

A chat service for sharing charts and statistics and talking about them anonymously.

**[https://app.statstide.com](https://app.statstide.com)** (no sign-up, available in English and Japanese)

<img src="readme-images/home.en.png" alt="StatsTide home screen showing a room's chart, posts, and an AI-generated summary" width="560">

This is a personal project that I run on my own, from planning through release and maintenance. I set up and configure the development and production environments and choose the libraries, and I use Claude Code to generate the code.

## 1. Overview

StatsTide is a web service where charts and data start conversations. Users post charts in topic-based rooms and discuss what they notice or wonder about.

Development began in August 2026, and the service opened to the public on December 31, 2026. I continue to operate and maintain it.

## 2. Features

### Chat

Users can post text and chart images in topic-based rooms and reply in threads. No sign-up is needed. The interface is available in English and Japanese (posts themselves are not translated).

### AI-generated content

- **Summaries and suggestions**: AI regularly summarizes the posts in each room and suggests what to post next, so newcomers can catch up on the conversation.
- **Bubble map**: Topics in a room appear as bubbles sized by how active they are, giving a quick view of what people are discussing.

<img src="readme-images/ai-insights.en.png" alt="AI-generated bubble map with related topics arranged around a central theme" width="560">

<img src="readme-images/ai-summary.en.png" alt="AI-generated summary with an overview, highlights, and suggestions for the next post" width="384">

### Requests

Users can anonymously request new rooms or features and report problems. Published requests show their status and a reply, and other users can support them with a "GOOD" vote.

<img src="readme-images/request.en.png" alt="Request page with four categories: new room, feature request, bug report, and other" width="533">

## 3. System Architecture

```mermaid
flowchart LR
    User["User's browser"]
    Web["Web app<br>Next.js / Static Web Apps"]
    API["API<br>Azure Functions"]
    Job["Scheduled AI job<br>Azure Functions"]
    DB[("Database<br>Cosmos DB")]
    Blob[("Images<br>Blob Storage")]
    AI["Azure OpenAI"]
    Entra["Microsoft Entra ID"]
    Monitor["Application Insights"]

    User -->|Pages| Web
    User -->|Read and post| API
    User -->|Upload images| Blob
    Web -->|Admin operations| API
    Web -.->|Admin sign-in| Entra
    API --> DB
    API --> Blob
    Job --> DB
    Job --> AI
    API -.-> Monitor
    Job -.-> Monitor
```

- The web app, API, and scheduled AI job are separate, so each can be deployed independently.
- Images do not pass through the API. The browser uploads them directly to storage using a time-limited URL issued by the API.
- The AI job is not exposed to the internet. Only its results reach the screen, through the database and API.

## 4. Technology Stack

| Category | Technologies |
|---|---|
| Frontend | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4 |
| Backend | Azure Functions (Node.js 22, TypeScript), Mongoose, Zod |
| Data | Azure Cosmos DB for MongoDB, Azure Blob Storage |
| AI | Azure OpenAI |
| Authentication (admin) | Microsoft Entra ID (OpenID Connect) |
| Infrastructure and CI/CD | Azure Static Web Apps, Bicep, GitHub Actions, Cloudflare (DNS) |
| Monitoring | Application Insights, Azure Monitor |
| Testing | Vitest, Playwright |
| Development environment | Claude Code, Claude Design, Dev Container, Docker, pnpm workspace |

## 5. Design Principles

### AI-driven development ("vibe coding")

Claude Code generated nearly all of the application code, and the development environment is set up so that AI can keep handling new features and bug fixes. I led the work that is difficult for AI alone, including the core design, infrastructure planning, development container setup, and first deployment.

### Cloud-native architecture

The system is built mainly on Microsoft Azure managed services. Azure Static Web Apps hosts the frontend, Azure Functions runs the backend, and Azure Cosmos DB stores the data. This separation keeps infrastructure work low and the system easy to maintain.

### Chat summaries with Azure OpenAI

Posts are summarized regularly by a batch process that is independent of the core chat features. Keeping it apart from the main request path makes the chat less likely to be affected by the load or failures of AI processing.

### UI/UX design with Claude Design

I designed the UI by reviewing visual drafts on screen, and a shared design system keeps the pages consistent. Building AI design generation and review into development made the work more efficient and the quality more even.

### Infrastructure as Code (IaC)

The main Azure resources are managed with Bicep, and development and production are created from the same template. Only commits successfully deployed to development can go to production.

### Hold as little personal information as possible

There is no user registration. Visitors are automatically assigned a temporary account from a shared pool. Not collecting names or email addresses reduces the risk of a data leak.

## 6. Security

- **Users**: No sign-in is needed, and users are not asked to register a name or email address.
- **Admin functions**: Protected by Microsoft Entra ID and multi-factor authentication. Authorization is checked in the API as well as in the web app. The app does not store passwords.
- **Images**: Uploads use a time-limited URL that only allows a single file to be created. The server checks the format and size, and location data is removed from photos in the browser before upload (except for GIFs).
- **Posts**: The server validates input and limits rapid repeated posting.
- **AI**: Posts are passed to the AI as data to analyze, not as instructions, and the format of the output is validated. Information about who posted is not sent to the AI.
- **Separate environments**: Development and production use separate data and credentials.

## License

This repository provides a project overview and technical information about StatsTide. It does not contain the application's source code.

- Open source software used: [Open Source Licenses](https://app.statstide.com/licenses)
- Conditions of use and copyright: [Terms of Use](https://app.statstide.com/terms)
- Source of the chart shown in the screenshots: Ministry of Health, Labour and Welfare (Japan) https://www.mhlw.go.jp/stf/newpage_21481.html
