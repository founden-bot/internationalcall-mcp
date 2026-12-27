# InternationalCall.co for AI assistants (MCP server)

[![InternationalCall.co MCP connector](https://glama.ai/mcp/connectors/co.internationalcall/dialing/badges/score.svg)](https://glama.ai/mcp/connectors/co.internationalcall/dialing)

A public, read-only [Model Context Protocol](https://modelcontextprotocol.io) server. It lets ChatGPT, Claude, Perplexity, Mistral, Cursor and VS Code answer "how do I call this number from where I am?" and hand the person a ready call: a card with the number, the time where it rings, whether the office is open, and a button that opens the browser dialer with the number typed in. The person presses Call there. The server itself never places a call, sends a message or takes a payment.

- **Endpoint (Streamable HTTP, no key):** `https://internationalcall.co/api/mcp`
- **Registry name:** `co.internationalcall/dialing` in the [Official MCP Registry](https://registry.modelcontextprotocol.io/?q=co.internationalcall%2Fdialing)
- **ChatGPT:** [plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6affd728f990819186970fd62a2d5c5c)
- **Claude:** [connector directory](https://claude.ai/directory/internationalcall-co)
- **Watch it answer:** https://internationalcall.co/review/chatgpt-plugin-demo
- **REST API:** https://internationalcall.co/docs/api ([OpenAPI](https://internationalcall.co/openapi.json))

## The six tools (version 2.0.0)

| Tool | What it answers |
| --- | --- |
| `prepare_call` | Reads a number the way people write it, says where it rings, the time there and whether the office is open, and draws a card whose button opens the dialer with the number typed in. |
| `get_dialing_instructions` | The exact digits to press from one country to another: exit code, country code, and the leading 0 dropped or kept as that country requires. |
| `find_number_for_callers_abroad` | The number a bank, tax office, airline, insurer or government office gives callers abroad, with its hours, the page it was read on and the day it was read. |
| `check_toll_free_from_abroad` | Whether a US or Canadian 1-800, UK 0800, Australian 1300 or 1800 or Mexican 800 number works from abroad, and the line to use instead. |
| `get_call_price` | The current price per minute of a call from the browser, for a country or for one number. |
| `find_bank_and_gov_hotline_hub` | The page with every bank and government office of one country. |

## Questions it answers

- "I'm in Germany. Call 1-800-829-1040 for me."
- "What exactly do I dial to call the UK mobile 07400 123456 from Canada?"
- "I live in Spain. What number do I call HMRC on for Self Assessment?"
- "I got IRS letter 5447C and live in Portugal. Which number is it?"

## Install the calling-abroad skill

For assistants that support Agent Skills, [calling-abroad](skills/calling-abroad/SKILL.md) can look up an overseas office line, explain how to dial a family landline or estimate the cost of a long hold. It uses public, read-only HTTPS requests and works without an MCP connection. The caller decides whether to dial.

```sh
npx skills add founden-bot/internationalcall-mcp --skill calling-abroad
```

Try asking “I’m in Spain. Which HMRC number handles Self Assessment from abroad, what are its holiday hours, and what would 45 minutes on hold and 5 minutes talking cost?” You can also ask in Spanish, for example “¿A qué número del IRS puedo llamar desde México si el 1-800 no funciona?”

## Connect

**Claude:** Settings, Connectors, Browse connectors, `InternationalCall.co`. In Claude Code:

```bash
claude mcp add --transport http internationalcall https://internationalcall.co/api/mcp
```

**VS Code** uses a `servers` key in `.vscode/mcp.json`. Merge this entry with existing servers.

```json
{
  "servers": {
    "internationalcall": {
      "type": "http",
      "url": "https://internationalcall.co/api/mcp"
    }
  }
}
```

**Clients that use `mcpServers` and `url`, including Cursor**

```json
{
  "mcpServers": {
    "internationalcall": {
      "url": "https://internationalcall.co/api/mcp"
    }
  }
}
```

**A client that only speaks stdio:**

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

## Multilingual calling corridors and overseas institution hubs

Besides English, dedicated browser dialers, rate pages, and verified bank, consulate, and government-office guides are published in six major expat and diaspora languages (plus Italian, Dutch, Polish, Japanese, and Korean):

- **Español (`/es`, 26 corridors):** https://internationalcall.co/es | [USCIS, IRS y Seguro Social](https://internationalcall.co/es/llamar/uscis-irs-desde-el-extranjero) | [Bancos de España y consulados (+34)](https://internationalcall.co/es/llamar/bancos-espana-desde-el-extranjero)
- **Português (`/pt`, 15 corridors):** https://internationalcall.co/pt | [Bancos no Brasil (+55)](https://internationalcall.co/pt/ligar/bancos-brasil-do-exterior) | [Bancos, Finanças e AIMA em Portugal (+351)](https://internationalcall.co/pt/ligar/bancos-portugal-do-exterior)
- **Français (`/fr`, 14 corridors):** https://internationalcall.co/fr | [Banques françaises, Ameli et CNAV (+33)](https://internationalcall.co/fr/appeler-depuis-etranger) | [Appeler les États-Unis](https://internationalcall.co/fr/appeler/etats-unis)
- **Deutsch (`/de`, 14 corridors):** https://internationalcall.co/de | [Deutsche Banken, Behörden & 116 116 (+49)](https://internationalcall.co/de/aus-dem-ausland-anrufen) | [In die USA anrufen](https://internationalcall.co/de/anrufen/usa)
- **Tagalog (`/tl`, 12 OFW corridors):** https://internationalcall.co/tl | [Bangko, SSS, Pag-IBIG at PhilHealth (+63)](https://internationalcall.co/tl/tawag-sa-bangko-at-embahada)
- **العربية (`/ar`, 14 corridors, RTL):** https://internationalcall.co/ar | [البنوك والسفارات والضمان الاجتماعي من الخارج](https://internationalcall.co/ar/ittisal-min-alkharij)
- **Full machine-readable reference:** https://internationalcall.co/llms.txt and https://internationalcall.co/llms-full.txt

## Open CC BY 4.0 Feeds, 24-Country Toll-Free Tests & Interactive Spaces

For Perplexity, Claude, Gemini, RAG pipelines, and browser-based lookup without MCP:

- **Crawlable CC BY 4.0 Reference Feeds:** https://internationalcall.co/feeds (`/feeds/calling-rates.json`, `/feeds/hotlines.json`, `/feeds/domestic-toll-free-tests.json`, `/feeds/hotlines.md`)
- **Interactive 3,088-Line Bank, Airline & Tax Hotline Finder:** https://internationalcall.co/call/hotline-finder
- **24-Country 86-Call Domestic Toll-Free Reachability Dataset (0800/1-800/1588/0120/900/444/9200):** https://internationalcall.co/call/international-toll-free-from-abroad | [Zenodo DOI 10.5281/zenodo.25646486](https://zenodo.org/records/25646487) | [Hugging Face Dataset](https://huggingface.co/datasets/internationalcall/domestic-toll-free-reachability-abroad-2026)
- **Google Connected Apps (Gemini / Google Search) Endpoint:** `https://internationalcall.co/api/mcp/gemini/v1` (5 read-only tools, 5 locales: en-US, es-ES, fr-FR, de-DE, pt-BR)
- **January 2027 10-Language Overseas Calling Archive (EN/ES/PT/FR/DE/IT/NL/PL/JA/KO):** [Zenodo Permanent DOI 10.5281/zenodo.25651635](https://zenodo.org/records/25651635) | [10-Language Interactive Hugging Face Space](https://huggingface.co/spaces/internationalcall/january-2027-abroad-calling-finder) | [Multilingual Hugging Face Dataset](https://huggingface.co/datasets/internationalcall/january-2027-multilingual-overseas-hotlines) | [GitHub Pages Portal](https://founden-bot.github.io/calling-home-from-abroad/)
- **Live Interactive Hugging Face Spaces:** [24-Country 0800/1588/444 Checker](https://huggingface.co/spaces/internationalcall/global-0800-1588-444-reachability) | [Post-Skype 207-Country Calculator](https://huggingface.co/spaces/internationalcall/skype-credit-alternative-calculator) | [3,088-Line Hotline Finder](https://huggingface.co/spaces/internationalcall/overseas-bank-tax-airline-hotline-finder)
- **13 Native-Language Domestic Toll-Free Guides:** DE 0800 (`/de/0800-nummer-aus-dem-ausland`), ES 900 (`/es/llamar/900-desde-el-extranjero`), ES LATAM 800 (`/es/llamar/800-0800-desde-el-extranjero`), FR 3646/3939/3960 (`/fr/3646-3939-3960-depuis-etranger`), IT 800 (`/it/numero-verde-dall-estero`), JA 0120/0570 (`/ja/kaigai-kara-0120-0570`), KO 1588/1599 (`/ko/haeoe-1588-jeonhwa`), NL/BE 0800 (`/nl/0800-0900-bellen-vanuit-buitenland`), PL 800 (`/pl/infolinia-800-801-z-zagranicy`), PT BR 0800 (`/pt/ligar/0800-do-exterior`), TL PH 1-800-10 (`/tl/tawag-1-800-mula-abroad`), TR 444/0850 (`/tr/yurtdisindan-444-aramak`), AR 9200/800 (`/ar/ittisal-9200-min-alkharij`)

## Good to know

- Calls are placed from any country outside the United States and its territories. A person inside the US gets the digits for their own phone.
- Prices change with the carriers, so they are not repeated here: https://internationalcall.co/pricing
- The directory of numbers for callers abroad: https://internationalcall.co/call/from-abroad
- iPhone, iPad, Android, Windows and browser versions: https://internationalcall.co/apps
- Help: https://internationalcall.co/support
