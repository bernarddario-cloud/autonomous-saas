# Autonomous SaaS Company

A fully autonomous SaaS platform that operates as a zero-employee startup. This system handles product development, QA, deployment, marketing, support, and billing autonomously.

## Core Feature: AI Blog Post Generator

The MVP provides an automated blog post generation service. Users submit a topic, and the system researches, writes, and delivers high-quality blog content.

## Architecture

The system is built on a multi-agent architecture orchestrated by n8n:

| Component | Service | Purpose |
|-----------|---------|---------|
| State Management | JSONbin | User data, entitlements, feature flags |
| Source Control | GitHub | Code repository and CI/CD |
| Automated QA | Playwright | End-to-end testing |
| Monitoring | Sentry | Error tracking and alerting |
| Roadmap | Notion | Backlog and feature management |
| Billing | PayPal | Subscriptions and payments |
| Support | Gmail + Drive | Automated responses and knowledge base |
| Marketing | Canva, HeyGen, ElevenLabs | Content creation |
| Orchestration | n8n | Workflow automation |

## Getting Started

1. Clone the repository
2. Install dependencies: `pnpm install`
3. Configure environment variables
4. Run the development server: `pnpm dev`

## License

MIT
