# Tech Stack Guide

Default tools for each project type. Deviate only when the project demands it.

---

## Web Projects

| Layer | Default | When to Switch |
|---|---|---|
| Frontend | **React + Vite** | Next.js if you need SSR/SEO |
| Styling | **Tailwind CSS** | Component library (shadcn/ui) for dashboards |
| Backend | **Node.js + Express** | Python/FastAPI for ML-heavy backends |
| Database | **PostgreSQL** (via Supabase) | MongoDB only for truly unstructured data |
| Auth | **Supabase Auth** or **Clerk** | Custom only if client requires it |
| Hosting | **Vercel** (frontend), **VPS** (backend) | Railway or Render for simpler deploys |
| Domain/DNS | **Cloudflare** | — |

## Automation Projects

| Layer | Default | When to Switch |
|---|---|---|
| Workflow Engine | **n8n** (self-hosted) | Make.com for non-technical client handoff |
| Scheduling | **n8n Cron Triggers** | System cron for standalone scripts |
| Data Store | **Google Sheets** (simple) / **PostgreSQL** (complex) | Airtable if client already uses it |
| Email | **Resend** or **Gmail API** | SendGrid for high volume |
| Scraping | **Puppeteer / Playwright** | Simple HTTP + Cheerio for static pages |

## AI Projects

| Layer | Default | When to Switch |
|---|---|---|
| LLM | **Claude API** (Anthropic) | OpenAI for specific tool/function calling needs |
| Embeddings | **OpenAI text-embedding-3-small** | Local embeddings for offline/privacy |
| Vector DB | **Pinecone** or **Supabase pgvector** | ChromaDB for local prototypes |
| Framework | **Direct API calls** | LangChain only if you need complex chains |
| Image AI | **Replicate** or **DALL-E** | Stable Diffusion for self-hosted |

## Universal Tools

| Purpose | Tool |
|---|---|
| Version Control | **Git + GitHub** (always private repos) |
| CI/CD | **GitHub Actions** |
| Secrets Management | **.env files** (local) + **platform env vars** (production) |
| Monitoring | **UptimeRobot** (uptime) + **Sentry** (errors) |
| Project Management | **GitHub Issues** or **Notion** |
| Communication | **Email** (formal) + **WhatsApp/Slack** (quick) |
| Documentation | **Markdown in repo** |
| Design | **Figma** (wireframes and mockups) |

---

## Rules

1. **Don't add tools you don't need.** Every dependency is future maintenance.
2. **Pick boring technology.** Proven > cutting-edge for client work.
3. **Free tiers first.** Scale up only when you need to.
4. **Self-host only when it saves significant money** or the client requires it.
5. **Document every third-party service** used in the project README.
