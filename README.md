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

## Connect

**Claude:** Settings, Connectors, Browse connectors, `InternationalCall.co`. In Claude Code:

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

## Good to know

- Calls are placed from any country outside the United States and its territories. A person inside the US gets the digits for their own phone.
- Prices change with the carriers, so they are not repeated here: https://internationalcall.co/pricing
- The directory of numbers for callers abroad: https://internationalcall.co/call/from-abroad
- iPhone, iPad, Android, Windows and browser versions: https://internationalcall.co/apps
- Help: https://internationalcall.co/support
