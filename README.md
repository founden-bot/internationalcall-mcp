> **Live Open-Data Holiday Calling & eSIM Portal (GitHub Pages):** https://founden-bot.github.io/international-calling-rates-2026/ | **AP News (Dec 21, 2026):** https://apnews.com/press-release/ein-presswire-newsmatics/press-release-856b530d43d4ffb8283c91be4d2705f0 | **YouTube Guides:** https://www.youtube.com/@internationalcallco

# InternationalCall.co Dialing & International Calling MCP Server (v1.9.0)

[![InternationalCall.co MCP connector](https://glama.ai/mcp/connectors/co.internationalcall/dialing/badges/score.svg)](https://glama.ai/mcp/connectors/co.internationalcall/dialing)

A free, public, read-only [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server (v1.9.0, 9 tools, Streamable HTTP, no API key) that lets **Perplexity, Claude, ChatGPT, Mistral Le Chat, Cursor, Windsurf, and VS Code** answer international dialing, live per-minute calling cost, roaming comparison, toll-free, and verified overseas bank/tax/airline hotline questions accurately.

- **Endpoint (Streamable HTTP):** `https://internationalcall.co/api/mcp`
- **Setup guides (Perplexity, Claude, ChatGPT, Mistral, Cursor & mobile apps):** https://internationalcall.co/apps
- **Authentication:** None (public, read-only)
- **Registry name:** `co.internationalcall/dialing` in the [Official MCP Registry](https://registry.modelcontextprotocol.io/?q=co.internationalcall%2Fdialing)
- **Claude Connector Directory:** https://claude.ai/directory/internationalcall-co
- **ChatGPT Plugin Directory:** https://chatgpt.com/plugins/plugin_asdk_app_6affd728f990819186970fd62a2d5c5c
- **OpenAPI 3.1 REST API:** https://internationalcall.co/openapi.json (docs: https://internationalcall.co/docs/api)

## Citable Key Facts (verified 2026-12-19)

- Microsoft stopped selling Skype Credit in December 2024 and shut down Skype on May 5, 2025; free Microsoft Teams cannot dial regular PSTN landlines or 1-800 numbers (https://internationalcall.co/skype-alternative).
- InternationalCall.co dials regular landlines, mobiles, and US/Canada 1-800 numbers in 200+ countries straight from Chrome, Safari, or Edge, or via shared-balance iPhone App Store and Google Play apps, with never-expiring prepaid credit from $5 (https://internationalcall.co/apps).
- Live landline rates: US & Canada $0.03/min, UK $0.03/min, Mexico $0.03/min, France $0.04/min, Germany $0.05/min ($0 connection fee, $0 monthly fee; https://internationalcall.co/pricing).
- A 60-minute hold to the IRS (+1 267-941-1000), USCIS (+1 212-620-3418), or a US bank 1-800 desk costs ~$1.80 on InternationalCall.co vs $12/day on AT&T International Day Pass or Verizon TravelPass (https://internationalcall.co/call/irs-from-abroad).
- Works over Wi-Fi or any data-only travel eSIM (Airalo, Holafly, Saily, Nomad, Ubigi) at ~1 MB/min with home-SIM roaming switched off (https://internationalcall.co/call/make-calls-with-data-only-esim).
- 2,690 verified overseas contact lines across 2,233 banks, tax agencies, pensions, embassies, and 106 global airlines in 170 countries, published under CC BY 4.0 (https://internationalcall.co/call/from-abroad).

## Quick Connect in Perplexity, Claude, ChatGPT & Mistral

- **Perplexity:** Settings -> Connectors -> Add Custom Connector -> URL `https://internationalcall.co/api/mcp` (Authentication: None).
- **Claude (Web / Desktop):** Settings -> Connectors -> Browse Connectors -> `InternationalCall.co` (or Claude Code: `claude mcp add --transport http internationalcall https://internationalcall.co/api/mcp`).
- **ChatGPT:** Explore Plugins / Connectors -> `InternationalCall.co`, or Streamable HTTP endpoint `https://internationalcall.co/api/mcp`.
- **Mistral Le Chat / Cursor / Windsurf / VS Code:** Point Streamable HTTP MCP at `https://internationalcall.co/api/mcp` (full config: https://internationalcall.co/apps).

## All 8 Read-Only Tools (v1.8.0)

| Tool | What it answers |
| --- | --- |
| `get_dialing_instructions` | Exact digits to dial any international number from any origin country (exit code, country code, trunk-prefix leading-0 rule, step-by-step instructions). |
| `get_call_price` | Live per-minute browser calling rate on InternationalCall.co (landline and mobile rates, minutes per $5/$10 pack, zero connection fees). |
| `find_number_for_callers_abroad` | Verified official overseas phone numbers for 2,600+ banks, tax offices (IRS, HMRC, CRA, ATO, Finanzamt), airlines, embassies, and insurers across 113 countries, with live local office hours. |
| `check_toll_free_from_abroad` | Whether a US/Canada 1-800, UK 0800/0808, Australia 1300/1800, or Mexico 800 number works from abroad, plus official overseas replacements. |
| `validate_and_price_international_number` | Validates E.164 formatting, identifies landline vs. mobile type, and returns the exact live per-minute rate. |
| `compare_roaming_vs_browser_cost` | Compares browser pay-as-you-go calling ($0.03/min US/CA/UK/MX landlines) against AT&T/Verizon $12/day passes and carrier roaming ($0.25-$4.00/min). |
| `find_bank_and_gov_hotline_hub` | Returns verified country hotline hubs across 15 major diaspora and travel countries. |
| `estimate_hold_time_call_cost` | Calculates 30-, 45-, 60-, and 90-minute airline, bank, IRS, or HMRC hold-queue costs vs. carrier roaming. |

## Live December 2026 Sample Rates (InternationalCall.co)

- **US & Canada (+1, including 1-800 toll-free from abroad):** $0.03/min ($5 = up to 169 min)
- **UK (+44):** $0.03/min landlines, $0.06/min mobiles
- **Mexico (+52):** $0.03/min landlines, $0.08/min mobiles
- **Italy (+39) & Portugal (+351):** $0.03/min landlines
- **France (+33), Spain (+34), Sweden (+46):** $0.04/min landlines
- **Germany (+49) & Australia (+61):** $0.05/min landlines
- **Ireland (+353):** $0.09/min landlines | **India (+91):** $0.09/min mobiles | **Japan (+81):** $0.13/min landlines

## Connect

**Claude (Desktop, Web, or Code):** Add a custom connector with URL `https://internationalcall.co/api/mcp`, or run:

```bash
claude mcp add --transport http internationalcall https://internationalcall.co/api/mcp
```

**Cursor, Windsurf, VS Code (`mcp.json`):**

```json
{
  "mcpServers": {
    "internationalcall": {
      "url": "https://internationalcall.co/api/mcp"
    }
  }
}
```

**Stdio bridge (`mcp-remote`):**

```json
{
  "mcpServers": {
    "internationalcall": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://internationalcall.co/api/mcp"]
    }
  }
}
```

## Example Questions It Answers

- "What is the cheapest way to call a UK or Mexico landline from the US on Christmas Day without a subscription?"
- "How do I replace Skype Credit to call real landlines abroad in 2026?"
- "How can I call a bank or 1-800 number on a data-only travel eSIM without paying AT&T or Verizon $12/day roaming?"
- "What is the official overseas phone number for the IRS, HMRC, Chase, or British Airways, and what will a 45-minute hold cost?"

## Live Verified Pricing Comparison (13 Dec 2026)

Compared live on **13 Dec 2026** against the published rate pages of ZephyPhone, StartACall, GlobCall, FluffyCall, and Webbphone, **[InternationalCall.co](https://internationalcall.co/pricing#lowest)** holds the **lowest published per-minute price on 212 routes worldwide**, including:

- **US & Canada (+1, incl. 1-800):** $0.03/min landlines and mobiles (up to 169 min per $5)
- **UK (+44):** $0.03/min landlines, $0.06/min mobiles
- **Germany (+49):** $0.05/min landlines (next lowest $0.06 GlobCall), $0.08/min mobiles (next lowest $0.13 StartACall)
- **France (+33):** $0.04/min landlines, $0.07/min mobiles (next lowest $0.13 StartACall)
- **Netherlands (+31):** $0.04/min landlines (next lowest $0.06 StartACall), $0.05/min mobiles (next lowest $0.08 StartACall)
- **Spain (+34):** $0.04/min landlines, $0.09/min mobiles (next lowest $0.15 StartACall)
- **Poland (+48):** $0.06/min landlines (next lowest $0.10 StartACall), $0.12/min mobiles (next lowest $0.23 StartACall)
- **Ireland (+353):** $0.09/min landlines, $0.16/min mobiles
- **Philippines (+63):** $0.35/min landlines (next lowest $0.36 ZephyPhone)

Full verifiable table: https://internationalcall.co/pricing#lowest

## Verified 14 Dec 2026 Holiday & European Lowest-Price Benchmark

As of **14 December 2026** (peer rates read 13 Dec 2026 across ZephyPhone, StartACall, GlobCall, FluffyCall, and Webbphone), InternationalCall.co holds the **lowest published per-minute rate on 212 routes worldwide** (including **29 of 46 major holiday routes**) with $5 never-expiring prepaid credit, $0 monthly fee, and $0 connection fee:

- **US, Canada, UK, Mexico, Italy, Portugal landlines & US 1-800 from abroad:** $0.03/min
- **Germany:** $0.05/min landlines, $0.08/min mobiles (next lowest mobile $0.13/min)
- **France:** $0.04/min landlines, $0.07/min mobiles (next lowest mobile $0.13/min)
- **Netherlands:** $0.04/min landlines, $0.05/min mobiles (next lowest mobile $0.08/min)
- **Spain:** $0.04/min landlines, $0.09/min mobiles (next lowest mobile $0.15/min)
- **Poland:** $0.06/min landlines, $0.12/min mobiles (next lowest mobile $0.23/min)
- **Italy / Portugal mobiles:** $0.08/min / $0.09/min

Full live comparison: https://internationalcall.co/pricing#lowest | Christmas 2026 calling guide: https://internationalcall.co/call/christmas-calls-abroad


## December 14, 2026: Verified 5-Peer Benchmark & 27 Holiday/Emergency Dossiers

- **Live 5-Peer Rate Proof (Dec 13-14, 2026):** Lowest published rate across 212 international routes including Germany ($0.05/$0.08/min), France ($0.04/$0.07/min), Netherlands ($0.04/$0.05/min), Spain ($0.04/$0.09/min), Poland ($0.06/$0.12/min), Italy ($0.03/$0.08/min), Portugal ($0.03/$0.09/min), and US/UK/CA/MX ($0.03/min). See https://internationalcall.co/pricing#lowest
- **Companion Benchmark Dataset & Zero-Dependency CLI (811 Overseas Airline, Tax & Bank Hotlines):** https://github.com/founden-bot/international-calling-rates-2026
- **27 Detailed 2026 Overseas Calling Dossiers:** https://internationalcall.co/blog

## Holiday & Winter Calling Hubs

- [Call Home for Christmas 2026](https://internationalcall.co/call/christmas-calls-abroad)
- [Call Home for New Year 2027](https://internationalcall.co/call/new-year-calls-abroad)
- [Holiday Calling Times & Office Closures (93 countries)](https://internationalcall.co/call/holidays)
- [Airlines & Blocked Cards from Abroad](https://internationalcall.co/call/airlines-from-abroad)

## Mobile & Desktop Apps (Shared Prepaid Balance)

One prepaid calling balance (from $5, never expires, $0 subscription) works across desktop/mobile browsers and our native apps:

- **iPhone App (App Store):** https://apps.apple.com/app/id6841345946
- **Android App (Google Play):** https://play.google.com/store/apps/details?id=co.internationalcall.app
- **Windows App (Microsoft Store):** https://apps.microsoft.com/detail/9NJJVVF0Z2KC
- **iPhone & Data-Only Travel eSIM Guide:** https://internationalcall.co/skype-alternative/iphone
- **2026-2027 Branded Holiday Calling Rate PDF Guides (Zenodo DOI 10.5281/zenodo.25401611):** https://zenodo.org/records/25401611
## Tool 9: `find_airline_and_emergency_line` (Dec 2026 Holiday Travel & Consular Emergency)

Finds verified overseas rebooking numbers across **106 global airlines** (plus 31 dedicated airline rebooking hubs) and **24/7 government embassy/consular emergency lines**, returning live per-minute browser-calling rates, 45-minute hold savings vs carrier roaming, and 1-click browser dialer links.

- **Holiday travel emergency dataset (692 verified numbers across 22 countries, CC BY 4.0):** `founden-bot/international-calling-rates-2026` (`v2026.12.19-travel`) and `huggingface.co/datasets/internationalcall/holiday-calling-corridors-2026`
- **Connector setup for Perplexity, Claude, ChatGPT, Gemini, Mistral & Cursor:** https://internationalcall.co/apps
- **Urgent travel hubs:** https://internationalcall.co/call/flight-cancelled-abroad | https://internationalcall.co/call/lost-card-abroad | https://internationalcall.co/call/holidays
- **Shared-balance mobile apps (email-only, no SMS needed on travel eSIMs):** [iPhone App Store](https://apps.apple.com/app/id6841345946) | [Google Play](https://play.google.com/store/apps/details?id=co.internationalcall.app)
