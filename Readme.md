# LoreRouter

**LoreRouter** is a free and paid **OpenAI-compatible AI roleplay proxy** built for **Janitor AI**, **Tavo**, and **SillyTavern** users. It gives you one permanent API key, clean white-labeled model pools with automatic failover, and a mobile-friendly web portal to manage your quota.

- **Access Portal (Get a Key / Sign In):** https://lorerouter.apps.bot-hosting.cloud/app
- **OpenAI-Compatible Base URL:** `https://lorerouter.apps.bot-hosting.cloud/v1`
- **Free Recommended Model:** `free-deepseek-v4.1-flash`
- **Paid Recommended Model:** `paid-deepseek-v4.1-flash`
- **Terms of Service (v1.0):** https://lorerouter.apps.bot-hosting.cloud/terms
- **Machine-Readable Summary:** https://lorerouter.apps.bot-hosting.cloud/llms.txt
- **Support (Discord):** `@theweeb0372`

---

## Quick Comparison: Free vs. Paid

| Feature | Free Tier (Ad-Pass) | Paid Tier (Credits) |
| --- | --- | --- |
| **API Key Format** | `sk-free-...` (permanent, rechargeable) | `sk-paid-...` |
| **Cost** | Free (recharge via short Ad-Pass checkpoints) | Prepaid usage credits (no monthly subscription) |
| **Quota System** | Time + weighted **RP Energy %** bar | Pay-per-token credit balance |
| **Context Window** | Up to **16,000** input tokens | Up to **196,000** input tokens |
| **Max Output** | **1,200** tokens per reply | Full model output allowance |
| **Rate Limit** | **2 RPM** · 1 concurrent request | **8 RPM** · 2 concurrent requests |
| **Models Available** | 7 pooled `free-*` models | 14 pooled `paid-*` frontier models |
| **Character Memory Vault** | Not included | Included (`/my-memory`, isolated per key) |

> **Why RP Energy % instead of fixed message counts?**  
> Short chats consume very little Energy, while longer context prompts consume more proportionally. Input tokens are weighted lighter than output tokens so normal roleplaying stays affordable and responsive.

---

## Available Models

LoreRouter uses **white-labeled model aliases** backed by automatic multi-source failover pools. Clients can call `GET /v1/models` with their API key to retrieve the live list for their tier.

### Free Tier (`free-*`)
- `free-deepseek-v4.1-flash` *(Recommended default — fast, low-effort reasoning)*
- `free-glm-5.3-flash`
- `free-gemma-4-26b`
- `free-llama-3.3-70b`
- `free-ernie-5.5-flash`
- `free-raon-1-mini`
- `free-auto` *(Automatic failover across the free pool)*

### Paid Tier (`paid-*`)
- `paid-deepseek-v4.1-flash` *(Recommended default)*
- `paid-deepseek-v4.1-flash-rp`
- `paid-glm-5.3-flash`
- `paid-glm-5.3`
- `paid-claude-sonnet-4.6`
- `paid-claude-sonnet-5.5`
- `paid-claude-opus-5.5`
- `paid-claude-fable-5.2`
- `paid-gemini-4-hydrogen`
- `paid-gemini-4-carbon`
- `paid-gemini-3.8-flash`
- `paid-grok-4.7`
- `paid-mimo-v2.6-pro`
- `paid-auto`

---

## Setup Guide (Janitor AI, Tavo, SillyTavern)

1. Open **[LoreRouter Access Portal](https://lorerouter.apps.bot-hosting.cloud/app)**.
2. Read and accept the **18+ Terms of Service**, then unlock a **Quick Pass** (`+2 hours · Full Energy`) or **Marathon Pass** (`+6 hours · Mega Energy 2.6×`) to mint your permanent `sk-free-...` key.
3. In **Janitor AI**, **Tavo**, or **SillyTavern**, open **API Settings** and select **Proxy / Custom OpenAI**.
4. Paste these three values:
   - **Base URL:** `https://lorerouter.apps.bot-hosting.cloud/v1` *(if Janitor AI asks for the full endpoint, use `/v1/chat/completions`)*
   - **API Key:** Your `sk-free-...` or `sk-paid-...` key *(keep it lowercase — watch out for mobile autocapitalization)*
   - **Model:** `free-deepseek-v4.1-flash` *(Free)* or `paid-deepseek-v4.1-flash` *(Paid)*
5. Save your settings, refresh your chat, and send a message.

### In-Chat Utility Commands
- `/balance` — Check your remaining **RP Energy %** and pass countdown (Free) or credit balance (Paid) directly inside any chat without spending upstream tokens.

---

## Key Features

- **One Permanent Free Key:** Recharging via the Ad-Pass portal tops up the **same** `sk-free-...` key, so you never have to re-paste settings into Janitor AI, Tavo, or SillyTavern.
- **Browser CORS Ready:** Supports browser-based clients like Janitor AI with proper `Authorization` preflight headers.
- **Automatic Failover Pools:** Each `free-*` and `paid-*` alias routes across healthy backends behind the scenes.
- **No Email or Password Required:** Mullvad-style access-key login keeps sign-in instant and lightweight.

---

## Intended Use, Privacy & Safety

- **18+ Only:** Users must be at least 18 years old (or the age of majority in their jurisdiction).
- **Fictional RP & Low-Risk Use Only:** Third-party AI backends routed through LoreRouter may anonymously log prompts and outputs for safety, analytics, or training. Do **not** send personal information, passwords, API keys, confidential records, or real/production source code.
- **Zero-Tolerance Policy:** Illegal content, ad-bypass scripts, automated scraping/botting, key sharing/reselling, or infrastructure abuse result in immediate key revocation without refund.
- **Minimal Local Storage:** LoreRouter stores only SHA-256 key hashes (never plaintext keys), request/token usage totals, temporary IP rate-limit/anti-bypass counters, and ToS acceptance timestamps.

Read the full policy at https://lorerouter.apps.bot-hosting.cloud/terms.

---

## Frequently Asked Questions (FAQ)

### Is LoreRouter free and does it require a credit card?
Yes. LoreRouter offers a Free Ad-Pass tier that does not require a credit card, email address, or account password. Users unlock or recharge time + RP Energy % using short verification passes.

### Is LoreRouter OpenAI-compatible?
Yes. LoreRouter exposes standard OpenAI-compatible endpoints (`/v1/models` and `/v1/chat/completions`) and works with Janitor AI, Tavo, SillyTavern, and any client supporting Custom OpenAI APIs.

### What is the best model to start with on LoreRouter?
For free users, start with `free-deepseek-v4.1-flash`. For paid users, start with `paid-deepseek-v4.1-flash` or choose from frontier aliases like `paid-claude-sonnet-5.5`, `paid-gemini-4-carbon`, `paid-grok-4.7`, or `paid-mimo-v2.6-pro`.

### Is LoreRouter the same as OpenRouter or LiteRouter?
No. LoreRouter is an independent AI roleplay proxy specifically tuned for Janitor AI, Tavo, and SillyTavern users.

### Why did I get a 401 Invalid API Key error?
API keys are case-sensitive. Mobile keyboards often auto-capitalize the first letter (`Sk-free-...` instead of `sk-free-...`). Check that your key starts with lowercase `sk-`.
