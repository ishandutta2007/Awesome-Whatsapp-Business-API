<p align="center">
  <img src="assets/banner.svg" alt="Awesome WhatsApp Business API — Curated SaaS BSPs, Cloud API SDKs & Open-Source Gateways" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 💬 Awesome WhatsApp Business API

## 🚀 Top WhatsApp Business API Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Official Cloud API Wrappers, Unofficial Gateways & Self-Hosted Messaging Platforms*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **WhatsApp Business API**. These tools let businesses send notifications, run chatbots, and manage two-way conversations on WhatsApp—either through a Meta Business Solution Provider (BSP) with managed tooling, or through self-hosted gateways that connect via the official Cloud API or the unofficial WhatsApp Web protocol.



**Examples** include Twilio, Gupshup, Infobip, Sinch, Vonage, Wati, Respond.io, Interakt, Zoko, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This category has a **genuine open-source presence at the self-hosted gateway and SDK layers**, though **official Cloud API access and business verification remain Meta-gated**. **Evolution API** is the most complete open-source WhatsApp integration layer—Apache-2.0 licensed, multi-instance, with Postgres/Redis persistence and a web manager; it supports both **Baileys** (free, unofficial WhatsApp Web protocol) and the **official Cloud API** backend . **WA Gateway** offers a multi-session gateway with a web dashboard, shared inbox, team roles, and webhooks—explicitly warning that it uses the unofficial Baileys protocol . **Wappa** is a modern Python framework for building WhatsApp bots and workflows with clean architecture and type-safe Pydantic models . The gap versus SaaS is **managed business verification, template approval, and official Meta support**—Twilio, Infobip, and Sinch handle the BSP relationship and provide production SLAs, while self-hosted gateways require you to navigate Meta's approval process yourself or accept the ban risk of unofficial protocols .



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [SaaS/Hosted Platforms](#saas-hosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global Communications Platform as a Service (CPaaS) and conversational messaging market is valued at **$18.5B–$34B** (2025–2026), with WhatsApp Business API driving a major share of enterprise OTT messaging and conversational commerce growth. The sector is **moderately fragmented**: global CPaaS incumbents (Twilio, Sinch, Infobip, Vonage) hold significant enterprise share, while a vibrant tier of specialized BSPs and SMB-focused platforms (Gupshup, Respond.io, Wati, Interakt, Zoko) compete on no-code automation, regional pricing, and e-commerce integrations.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Twilio WhatsApp Business API](https://www.twilio.com/en-us/whatsapp)** | Official Cloud API access with Twilio's Programmable Messaging API, supporting `whatsapp:<E.164>` addressing, webhooks, and templates. | `$0/mo` base + `$0.005/msg` + Meta fees | 30-day free trial, 100 free WhatsApp messages, no CC required | ~$5.8B annual revenue |
| **[Sinch](https://www.sinch.com/)** | Global BSP with rich interactive messaging (cards, quick replies, list pickers) and chatbot automation. | `$0.005/msg` est. entry / custom + Meta fees | Free developer trial account with test credits & sandbox | ~$2.6B annual revenue |
| **[Infobip](https://www.infobip.com/)** | Enterprise BSP with step-by-step embedded signup, traffic-light quality monitoring, and multi-channel routing. | `$49/mo` est. entry / custom volume + Meta fees | Free developer trial account with test credits & sandbox | ~$2.3B annual revenue |
| **[Vonage](https://www.vonage.com/)** | BSP with V4 Embedded Sign-Up flow, isolated Messaging Accounts (PMA), and multi-channel CPaaS APIs. | `$0.005/msg` pay-as-you-go + Meta fees | Free trial with initial promotional credit & WhatsApp sandbox | ~$1.3B annual revenue ($6.2B acq.) |
| **[Gupshup](https://www.gupshup.io/)** | Managed BSP with Console Self-Serve and Enterprise accounts, AI chatbot tooling, localization, and flat-rate messaging. | `$0/mo` self-serve wallet + Meta fees | Free developer sandbox for API & template testing | ~$350M est. rev ($1.4B valuation) |
| **[Respond.io](https://respond.io/)** | Meta Premier Partner and BSP with zero message markups, AI Agents, WhatsApp Business Calling API, and CRM integrations. | `$79/mo` (Starter, billed annually) + Meta fees | 7-day free trial with Growth-level features | $35M ARR (~$250M valuation) |
| **[Wati](https://www.wati.io/)** | WhatsApp developer API and shared team inbox with no-code flows, broadcasts, and CRM connectors. | `$59/mo` (Growth, 3 seats) + Meta fees | 7-day free trial, no CC required | ~$17.5M est. rev ($92M valuation) |
| **[Interakt](https://www.interakt.shop/)** | Official WhatsApp Business API for SMBs with shared WhatsApp/Instagram inbox, no-code chatbots, and ROI tracking. | `~$12/mo` (`₹999/mo` Starter) + Meta fees | 14-day free trial, no CC required | ~$4.5M ARR est. rev |
| **[Zoko](https://www.zoko.io/)** | E-commerce-focused WhatsApp Business API with REST endpoints, Shopify integration, and multi-agent inbox. | `$49.99/mo` (Starter, unlimited agents) + Meta fees | 7-day free trial | ~$3M ARR est. rev |



## 🛠️ Open-Source GitHub Projects

- **[whatsapp-web.js](https://github.com/pedroslopez/whatsapp-web.js)** [![GitHub_Stars](https://img.shields.io/github/stars/pedroslopez/whatsapp-web.js?style=social&color=white)](https://github.com/pedroslopez/whatsapp-web.js/stargazers)  
  **The most popular Node.js client library for WhatsApp Web**—Apache-2.0, Puppeteer-based. Supports sending/receiving media, group management, reactions, and stickers via an event-driven JavaScript API. **Critical caveat**: uses unofficial WhatsApp Web automation—subject to ban risk for unsolicited bulk messaging.

- **[Baileys](https://github.com/WhiskeySockets/Baileys)** [![GitHub_Stars](https://img.shields.io/github/stars/WhiskeySockets/Baileys?style=social&color=white)](https://github.com/WhiskeySockets/Baileys/stargazers)  
  **Lightweight WebSocket-based TypeScript/JavaScript WhatsApp Web API**—no browser/Puppeteer overhead. Powers many self-hosted gateways (including Evolution API and WA Gateway) with multi-device support, low memory footprint, and full message/media handling. **Critical caveat**: unofficial protocol—use dedicated numbers and avoid spam.

- **[Evolution API](https://github.com/EvolutionAPI/evolution-api)** [![GitHub_Stars](https://img.shields.io/github/stars/EvolutionAPI/evolution-api?style=social&color=white)](https://github.com/EvolutionAPI/evolution-api/stargazers)  
  **The most complete open-source WhatsApp integration layer**—**Apache-2.0 based license**, Node.js/TypeScript. **Backends**: **Baileys** (free, unofficial WhatsApp Web protocol) or **official WhatsApp Business Cloud API**. **Deployment**: Railway template with Postgres and Redis; multi-instance management; web manager at `/manager`. **Cost**: **no license fee or per-message charge**—you pay only for infrastructure (~**$5–15/month** on Railway). **Capabilities**: multi-tenant SaaS with isolated WhatsApp instances per client; webhooks, WebSocket, RabbitMQ, and SQS events.

- **[WAHA (WhatsApp HTTP API)](https://github.com/devlikeapro/waha)** [![GitHub_Stars](https://img.shields.io/github/stars/devlikeapro/waha?style=social&color=white)](https://github.com/devlikeapro/waha/stargazers)  
  **Self-hosted WhatsApp HTTP API in Docker**—run a REST API and webhooks for WhatsApp in minutes with multiple engine backends (WEBJS, NOWEB, GOWS). Ideal for language-agnostic integrations (Python, Go, PHP, n8n) with Swagger/OpenAPI docs out of the box.

- **[wa-automate-nodejs](https://github.com/open-wa/wa-automate-nodejs)** [![GitHub_Stars](https://img.shields.io/github/stars/open-wa/wa-automate-nodejs?style=social&color=white)](https://github.com/open-wa/wa-automate-nodejs/stargazers)  
  **Production-oriented Node.js WhatsApp automation library**—supports multi-device, Docker deployment, Easy API REST server, and rich media/sticker/group tooling.

- **[WA Gateway (mimamch)](https://github.com/mimamch/wa-gateway)** [![GitHub_Stars](https://img.shields.io/github/stars/mimamch/wa-gateway?style=social&color=white)](https://github.com/mimamch/wa-gateway/stargazers)  
  **Self-hosted, multi-session WhatsApp gateway with web dashboard**—TypeScript. **Features**: multi-device/multi-session (many phone numbers on one server); web dashboard for QR/pairing code linking; shared inbox with real-time chat; team roles (owner/admin/member); SQLite or Postgres; webhooks and audit log. **Critical caveat**: **uses unofficial WhatsApp Web protocol (Baileys)**—bulk or unsolicited messages can get your number banned.

- **[wapi.go](https://github.com/wapikit/wapi.go)** [![GitHub_Stars](https://img.shields.io/github/stars/wapikit/wapi.go?style=social&color=white)](https://github.com/wapikit/wapi.go/stargazers)  
  **Golang SDK for WhatsApp Business Management API and Cloud API**—Apache 2.0, **beta**. **Features**: multiple phone number messaging clients; event listener for notifications and all WhatsApp Business Platform events; manage phone numbers and templates programmatically; standalone webhook server built with echo.

- **[Wappa](https://pypi.org/project/wappa/)**  
  **Open-source Python framework for WhatsApp Business Applications**—Apache-2.0, Python 3.12+. **Clean architecture**: domain-driven design with dependency injection; type-safe Pydantic models; multi-tenant for multiple business numbers; built on FastAPI with automatic OpenAPI docs, Docker support, and Redis state management.



### Additional Strong Open-Source Options



- **Notizy** — Official Meta partner (referenced by WA Gateway as the production alternative)—AI agent for chats and calls, one inbox for WhatsApp/Instagram/Messenger, broadcasts with delivery status, API and integrations (Shopify, Google Sheets, Zapier, HubSpot, payment gateways) . **Best for**: businesses that rely on WhatsApp for sales and support and want official API compliance—accepting paid plans (free trial available) .

- **Unipile** — Alternative API using **QR-code auth (no business verification)**—ships in **2–3 days** . **Best for**: prototypes and dev teams wanting fast onboarding—accepting that it is an alternative API, not the official Cloud API .



**Frameworks for building custom systems**: For **a self-hosted WhatsApp API with multi-instance management and both Baileys/Cloud API backends**, **Evolution API** is the most complete open-source option—Apache-2.0, Postgres/Redis persistence, web manager, and **$5–15/month** infrastructure cost . For **a multi-session gateway with a web dashboard and shared inbox**, **WA Gateway** provides QR/pairing code linking, team roles, and webhooks—accepting unofficial-protocol ban risk . For **Python developers wanting a clean, type-safe bot framework**, **Wappa** provides FastAPI core, Pydantic models, and state management—accepting that you still need Meta Cloud API credentials . For **Go developers wanting a native SDK**, **wapi.go** provides Cloud API messaging, webhook server, and template management—accepting beta status . **No open-source project matches Twilio's or Infobip's managed BSP relationship**—those provide business verification, template approval, and production SLAs that self-hosted gateways cannot .



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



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

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Whatsapp-Business-API&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Whatsapp-Business-API&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome WhatsApp Business API**! If this curated list helped you evaluate a WhatsApp BSP, Cloud API SDK, or self-hosted gateway, please consider **starring, forking, and sharing** the repository with your team.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/ishandutta2007)
