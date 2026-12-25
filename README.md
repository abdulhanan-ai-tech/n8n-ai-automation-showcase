# Nexora Logics | AI Automation Portfolio

**Abdul Hanan — AI Automation & n8n Developer**

I design AI-assisted workflows that help UK and international small and medium-sized businesses reduce repetitive administration, improve response times and connect their existing tools. My primary focus is n8n, AI agents and integrations; WordPress web design complements that work.

**13 project architectures · 226 workflow nodes · 215 connections**

## Project catalogue

Explore each project to see its workflow structure. The node counts describe the source architectures, not verified performance or production deployments.

| Project | Business area | Nodes | Intended use |
|---|---|---:|---|
| [LinkedIn Content Agent](workflows/01-linkedin-content-agent.json) | Marketing | 8 | Researches topics and drafts LinkedIn content through an AI-assisted workflow. |
| [AI Avatar Builder](workflows/02-ai-avatar-builder.json) | Content production | 11 | Coordinates a form submission, AI generation requests, status checks and record keeping. |
| [ChairReady Appointment Agent](workflows/03-chairready-appointments.json) | Appointments | 18 | Coordinates booking, availability, appointment updates, cancellation and reminders. |
| [Veo 3 Content Automation](workflows/04-veo-content-automation.json) | Content production | 74 | Orchestrates script, scene, image and video generation with asynchronous processing and asset tracking. |
| [AI Email Assistant](workflows/05-ai-email-assistant.json) | Customer support | 11 | Classifies incoming mail, retrieves relevant knowledge, drafts replies and organises messages. |
| [Human-in-the-Loop X Posting](workflows/06-human-approved-x-posts.json) | Marketing | 13 | Generates draft posts and routes them through a human review stage before publishing. |
| [Invoice Parser Agent](workflows/07-invoice-parser.json) | Finance operations | 11 | Extracts invoice information, records structured fields and prepares email notifications. |
| [Multimodal WhatsApp Assistant](workflows/08-whatsapp-assistant.json) | Customer support | 16 | Routes text, voice and image messages into an AI-assisted response workflow. |
| [RAG Knowledge Assistant](workflows/09-rag-chatbot.json) | Knowledge management | 11 | Ingests documents into a vector store and retrieves relevant information for conversational answers. |
| [Shizo Voice Agent](workflows/10-shizo-voice-agent.json) | Business operations | 17 | Coordinates order-related voice workflow, webhooks, email and cancellation logic. |
| [Social Media Content Automation](workflows/11-social-media-automation.json) | Marketing | 11 | Coordinates AI content and visual generation with social posting nodes. |
| [Career Autopilot](workflows/12-career-autopilot.json) | Research and productivity | 19 | Collects opportunities, filters and scores results, and prepares application drafts. |
| [AI-Assisted Website Workflow](workflows/13-website-generation.json) | Digital solutions | 6 | Coordinates webhook input, AI-assisted website generation and a response. |

## Selected solutions

### ChairReady — appointment operations
An appointment workflow design for service businesses: incoming customer messages, availability checks, booking, reminders, updates and cancellation. Intended to reduce repetitive front-desk administration.

### AI invoice parser — finance administration
A document-processing workflow concept: receive invoices, extract structured information, append a record and prepare a notification. Human verification is recommended before financial decisions.

### Multimodal WhatsApp assistant — customer support
An assistant architecture with branching for text, audio and image inputs; external AI and messaging integrations can be configured in a separate environment.

### RAG knowledge assistant — internal knowledge
A retrieval-augmented generation architecture that connects document ingestion, embeddings and a vector store to a conversational agent.

## Technology stack

- **Orchestration:** n8n, webhooks, scheduled triggers, conditional routing and HTTP APIs
- **AI:** Google Gemini, Groq, structured output parsers, conversational memory and RAG
- **Business systems:** Google Sheets, Gmail, Google Drive, Google Calendar, WhatsApp Business and social platforms
- **Knowledge and media:** Pinecone, cloud asset handling and AI-assisted content-generation services

## How to review the portfolio

1. Open the relevant JSON file to inspect its node layout and connections.
2. Download it and import into a **separate, inactive n8n workflow** if you want to inspect the visual architecture.
3. The files are intentionally configuration-free architecture examples, not ready-to-run automation templates. Recreate the node parameters, prompts, credentials and integrations in a test environment before execution.
4. Review permissions, validate inputs, test with synthetic data, and add human approvals wherever actions affect customers or business records.

## Security and privacy

The showcase was rebuilt with a clean commit history. Public copies retain node types, positions, generic labels and connections; live endpoints, tokens, credentials, personal records, private IDs, prompts and custom code are excluded. These copies are inactive. No production execution or end-to-end testing is claimed. See [Security policy](SECURITY.md).

## Work with me

I am interested in helping businesses identify suitable automation opportunities and develop tailored n8n solutions. For a discovery discussion, project walkthrough or bespoke build, connect with me via [Nexora Logics on LinkedIn](https://www.linkedin.com/in/nexoralogics-undefined-08594143a/).

**Portfolio by Abdul Hanan | Nexora Logics**
