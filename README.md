# Awesome-Whatsapp-Business-API

# Top WhatsApp Business API Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Official Cloud API Wrappers, Unofficial Gateways & Self-Hosted Messaging Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **WhatsApp Business API**. These tools let businesses send notifications, run chatbots, and manage two-way conversations on WhatsApp—either through a Meta Business Solution Provider (BSP) with managed tooling, or through self-hosted gateways that connect via the official Cloud API or the unofficial WhatsApp Web protocol.

**Examples** include Twilio, Gupshup, Infobip, Sinch, Vonage, Wati, Respond.io, Interakt, Zoko, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the self-hosted gateway and SDK layers**, though **official Cloud API access and business verification remain Meta-gated**. **Evolution API** is the most complete open-source WhatsApp integration layer—Apache-2.0 licensed, multi-instance, with Postgres/Redis persistence and a web manager; it supports both **Baileys** (free, unofficial WhatsApp Web protocol) and the **official Cloud API** backend . **WA Gateway** offers a multi-session gateway with a web dashboard, shared inbox, team roles, and webhooks—explicitly warning that it uses the unofficial Baileys protocol . **Wappa** is a modern Python framework for building WhatsApp bots and workflows with clean architecture and type-safe Pydantic models . The gap versus SaaS is **managed business verification, template approval, and official Meta support**—Twilio, Infobip, and Sinch handle the BSP relationship and provide production SLAs, while self-hosted gateways require you to navigate Meta's approval process yourself or accept the ban risk of unofficial protocols .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Twilio WhatsApp Business API](https://www.twilio.com/en-us/whatsapp)**  
  **Official Cloud API access with Twilio's Programmable Messaging API**—send notifications, two-way conversations, and chatbots using the `whatsapp:<E.164>` address format . **One WABA per Twilio Account**; webhook configuration per sender; template messages required for business-initiated notifications except replies to user-initiated messages . **Cost**: Twilio adds **$0.005/msg** on top of Meta's per-conversation fees—at 1M marketing messages/month in the US, that is **~$30k** vs. **~$25k** for Meta direct . **Best for**: existing Twilio users wanting WhatsApp integrated with SMS and other Twilio products—accepting the per-message markup.

- **[Gupshup](https://www.gupshup.io/)**  
  **BSP with three account types**—Console Self-Serve, Self-Serve, and Enterprise/Console Enterprise . **Configuration**: Enterprise accounts use HSM Account ID/password; Self-Serve accounts use App ID (WABA ID) and API Key . **Strengths**: AI chatbot, localization, and high-volume rates—for India/SEA, Gupshup's flat rates typically beat percentage markups . **Best for**: SMBs and teams needing a managed BSP with chatbot tooling—accepting markup on messages plus tooling fees .

- **[Infobip](https://www.infobip.com/)**  
  **BSP with step-by-step embedded signup**—connects Facebook Business Manager, creates/selects WABA, registers phone number, sets display name, and waits for verification . **Traffic light system** for phone number quality (Green/Yellow/Red); display name must match website branding exactly . **Best for**: enterprises wanting a managed BSP with guided onboarding—accepting conversation-based Meta pricing plus Infobip platform fees .

- **[Sinch](https://www.sinch.com/)**  
  **BSP with WhatsApp Business API**—**98% average open rate** for business messages; rich interactions (text, image, video, audio, emoji, location, URLs, cards, quick replies, list pickers); chatbot automation for FAQs, after-hours enquiries, follow-ups, and promotional campaigns . **Critical requirement**: opt-ins required before starting template conversations; **BSP required** for API access . **Best for**: businesses wanting measurable growth with managed WhatsApp automation—accepting BSP markup and opt-in compliance .

- **[Vonage](https://www.vonage.com/)**  
  **BSP with V4 Embedded Sign-Up flow**—self-service onboarding for existing or new WhatsApp business accounts . **New account model**: **WhatsApp Account (WAAC)** holds phone numbers, usernames, profiles, catalogs; **Messaging Account (PMA)** holds templates and billing—each BSP integration gets its own isolated PMA . **Phone number limits**: new Business Portfolios capped at **2 registered business numbers**; increases to **20** if verified or at 2,000 messaging tier . **Best for**: direct customers wanting self-service onboarding with isolated billing and templates—accepting that partners/tech providers must follow a different enrollment path .

- **[Wati](https://www.wati.io/)**  
  **WhatsApp developer API with one base URL and bearer token**—send templates, reply in chat, receive webhooks, and hand off to team inbox . **Capabilities**: templates (start conversations, scheduled sends), broadcasts (with cost estimation), messaging (text, media, buttons inside 24-hour window), webhooks (up to **144 retries every 10 minutes**; rate limits return 429 with `Retry-After`), scoped API tokens (v3) . **Rate limits**: `/sendTemplateMessage` — Growth **30/10s**, Pro **60/10s**, Business **100/10s** . **Best for**: SMBs and no-code teams wanting a shared inbox with flows and CRM connectors—accepting **~20% markup plus $49–299/mo** tooling fees .

- **[Respond.io](https://respond.io/)**  
  **Meta Premier Partner and BSP with no setup fees or markups**—pay only Meta's official per-category fees plus respond.io subscription . **Capabilities**: unify multiple WhatsApp accounts/numbers in one inbox; AI Agents for FAQs/lead qualification; **WhatsApp Business Calling API** (calls and chats in same thread, with recordings and transcripts); Meta Conversions API (CAPI) for ad optimization; CRM integrations (HubSpot, Salesforce, Pipedrive, Odoo, Zoho, Shopify) . **Enterprise**: **99.999% uptime**, ISO 27001, GDPR, role-based access . **Number migration**: moves with display name, quality rating, messaging limits, and approved templates intact—no downtime, no renewed opt-ins . **Best for**: mid-market B2C businesses with high-volume WhatsApp conversations—accepting subscription plus Meta fees .

- **[Interakt](https://www.interakt.shop/)**  
  **Official WhatsApp Business API built for growth**—**100,000+ businesses**; no-code chatbot automates **80% of FAQs**; campaigns convert **45% faster**; one inbox for WhatsApp + Instagram; real-time ROI tracking . **Pricing**: subscription fee plus **Wallet recharge** for conversation messaging charges (non-transferable, non-refundable) . **Critical requirement**: client must maintain access to the registered SIM card and present it in emergencies within **30 minutes** . **Best for**: SMBs wanting no-code WhatsApp marketing, sales, and support—accepting wallet-based usage billing .

- **[Zoko](https://www.zoko.io/)**  
  **WhatsApp Business API with REST messaging endpoints**—`POST /message` sends text, richTemplate, document, image, video, and interactive buttons/lists . **24-hour rule**: WhatsApp allows business accounts to send conversational messages only for **24 hours** following the last customer message . **Best for**: developers wanting a simple REST API for WhatsApp messaging—accepting template approval and 24-hour window constraints .

## Open-Source GitHub Projects

- **[Evolution API](https://github.com/evolution-foundation/evolution-api)**  
  **The most complete open-source WhatsApp integration layer**—**Apache-2.0 based license**, Node.js/TypeScript . **Backends**: **Baileys** (free, unofficial WhatsApp Web protocol) or **official WhatsApp Business Cloud API** . **Deployment**: Railway template with Postgres and Redis; multi-instance management; web manager at `/manager` . **Cost**: **no license fee or per-message charge**—you pay only for infrastructure (~**$5–15/month** on Railway for API, Postgres, and Redis at light to moderate use) . **Capabilities**: multi-tenant SaaS with isolated WhatsApp instances per client; webhooks, WebSocket, RabbitMQ, and SQS events; direct database access and full webhook control . **Critical caveat**: **Baileys is unofficial**—use a dedicated number and avoid spam to reduce ban risk . **Best for**: teams wanting a self-hosted WhatsApp API without per-message markup—accepting infrastructure ownership and unofficial-protocol risk if using Baileys .

- **[WA Gateway (mimamch)](https://github.com/mimamch/wa-gateway)**  
  **Self-hosted, multi-session WhatsApp gateway with web dashboard**—TypeScript, **394 stars** . **Features**: multi-device/multi-session (many phone numbers on one server); web dashboard for QR/pairing code linking; shared inbox with real-time chat; team roles (owner/admin/member); SQLite or Postgres; send text, images, videos, documents, audio, stickers, polls; webhooks for incoming messages and session status; message history API; audit log . **Critical caveat**: **uses unofficial WhatsApp Web protocol (Baileys)**—bulk or unsolicited messages can get your number banned . **Best for**: developers and internal tools wanting a self-hosted gateway with a web UI—accepting unofficial-protocol ban risk .

- **[Wappa](https://pypi.org/project/wappa/)**  
  **Open-source Python framework for WhatsApp Business Applications**—Apache-2.0, Python 3.12+ . **Clean architecture**: domain-driven design with dependency injection; type-safe Pydantic models for all WhatsApp data structures; multi-tenant for multiple business numbers; plugin system for Redis, CORS, rate limiting . **Capabilities**: all message types (text, media, interactive buttons, lists, templates); automatic media upload/download; state management via memory, JSON file, or Redis . **Built on FastAPI** with automatic OpenAPI docs; Docker support; Redis caching; structured logging . **Best for**: Python developers wanting a clean, type-safe framework for WhatsApp bots and workflows—accepting that you still need Meta Cloud API credentials .

- **[wapi.go](https://pkg.go.dev/github.com/wapikit/wapi.go)**  
  **Golang SDK for WhatsApp Business Management API and Cloud API**—Apache 2.0, **beta** . **Features**: multiple phone number messaging clients; send messages with least configuration; event listener for notifications (user and system) and all WhatsApp Business Platform events; manage phone numbers and templates programmatically; upload media; reply and react to incoming messages . **Standalone webhook server** built with echo; getters for route handlers to integrate into existing backends . **Best for**: Go developers wanting a native SDK for WhatsApp Cloud API—accepting beta status and unofficial SDK status .

### Additional Strong Open-Source Options

- **Notizy** — Official Meta partner (referenced by WA Gateway as the production alternative)—AI agent for chats and calls, one inbox for WhatsApp/Instagram/Messenger, broadcasts with delivery status, API and integrations (Shopify, Google Sheets, Zapier, HubSpot, payment gateways) . **Best for**: businesses that rely on WhatsApp for sales and support and want official API compliance—accepting paid plans (free trial available) .
- **Unipile** — Alternative API using **QR-code auth (no business verification)**—ships in **2–3 days** . **Best for**: prototypes and dev teams wanting fast onboarding—accepting that it is an alternative API, not the official Cloud API .

**Frameworks for building custom systems**: For **a self-hosted WhatsApp API with multi-instance management and both Baileys/Cloud API backends**, **Evolution API** is the most complete open-source option—Apache-2.0, Postgres/Redis persistence, web manager, and **$5–15/month** infrastructure cost . For **a multi-session gateway with a web dashboard and shared inbox**, **WA Gateway** provides QR/pairing code linking, team roles, and webhooks—accepting unofficial-protocol ban risk . For **Python developers wanting a clean, type-safe bot framework**, **Wappa** provides FastAPI core, Pydantic models, and state management—accepting that you still need Meta Cloud API credentials . For **Go developers wanting a native SDK**, **wapi.go** provides Cloud API messaging, webhook server, and template management—accepting beta status . **No open-source project matches Twilio's or Infobip's managed BSP relationship**—those provide business verification, template approval, and production SLAs that self-hosted gateways cannot .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Official Cloud API vs. unofficial Baileys are distinct paths**: **Twilio**, **Gupshup**, **Infobip**, **Sinch**, **Vonage**, **Wati**, **Respond.io**, **Interakt**, and **Zoko** connect through the **official WhatsApp Business Cloud API**—requiring Meta business verification, template approval, and BSP onboarding . **Evolution API** and **WA Gateway** can connect via **Baileys**—the free but **unofficial WhatsApp Web protocol**—which carries **ban risk** for bulk or unsolicited messaging . Choose based on whether official compliance or cost/freedom matters more.
- **Baileys is unofficial and carries ban risk**: Evolution API and WA Gateway both explicitly warn that using the unofficial WhatsApp Web protocol for bulk or unsolicited messages can get your number banned . Use a dedicated number and avoid spam to reduce risk .
- **Evolution API has no license fee or per-message charge**: You pay only for infrastructure—**~$5–15/month** on Railway for API, Postgres, and Redis at light to moderate use . If you use the official Cloud API through Evolution API, **Meta charges per message** according to Meta's pricing page .
- **Twilio adds $0.005/msg on top of Meta fees**: At 1M marketing messages/month in the US, that is **~$30k** vs. **~$25k** for Meta direct . **WATI** adds **~20% markup plus $49–299/mo** tooling fees . **Respond.io** claims **no setup fees or markups**—you pay Meta's official per-category fees plus respond.io subscription .
- **Interakt requires SIM card access in emergencies**: The client must maintain access to the registered SIM card and present it in emergencies within **30 minutes** . **Wallet recharges are non-transferable and non-refundable** .
- **Wati webhook retries are aggressive**: Up to **144 retries every 10 minutes**; if your endpoint keeps failing, Wati emails you . **Rate limits**: `/sendTemplateMessage` — Growth **30/10s**, Pro **60/10s**, Business **100/10s** . Rate limit errors return **429 with `Retry-After`**; accepted messages wait in a queue .
- **Meta deprecated the on-premise Business API in October 2025**: All paths now go through the Cloud API or BSPs .
- **wapi.go is beta and unofficial**: It is not affiliated with Meta—it is an open-source SDK built for developers to support WhatsApp Cloud API-based chatbots . Verify stability before production use.

---

**Made for developers, product teams, and businesses evaluating WhatsApp Business API integration and self-hosted messaging infrastructure.**  
Let's make WhatsApp choices more open, protocol-aware, and honestly scoped.
