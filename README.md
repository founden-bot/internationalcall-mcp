# InternationalCall.co dialing MCP server

A free, hosted [Model Context Protocol](https://modelcontextprotocol.io) server that helps an assistant answer "how do I call this number from here?" questions correctly. No API key and no install: point your MCP client at the remote endpoint.

- **Endpoint (streamable HTTP):** `https://internationalcall.co/api/mcp`
- **Registry name:** `co.internationalcall/dialing` in the [Official MCP Registry](https://registry.modelcontextprotocol.io/?q=co.internationalcall%2Fdialing)
- **Authentication:** none
- **Run by:** [InternationalCall.co](https://internationalcall.co), a pay-as-you-go service for calling phones in other countries from a browser

## Tools

| Tool | What it answers |
| --- | --- |
| `get_dialing_instructions` | The exact digits to dial a number in another country from the caller's country: exit code, country code, and whether the national trunk prefix (the leading 0) is dropped or kept, with numbered steps. Handles shared-code zones (the US, Canada and most of the Caribbean dial 1 plus ten digits). Derived from Google's libphonenumber metadata. |
| `get_call_price` | The per-minute price of calling a number or country from the browser on InternationalCall.co, before the call. |
| `find_number_for_callers_abroad` | The number a bank, tax office, pension service, airline or other organisation publishes for people calling from outside its country, as read on the organisation's own website, with its hours and a link that puts the number in the dialer. Domestic short codes and 1-800 style numbers usually do not connect from abroad, which is why these exist. |

All three tools are read-only.

## Connect

**Claude (desktop, web or Code):** add a custom connector with the URL `https://internationalcall.co/api/mcp`, or in Claude Code:

```
claude mcp add --transport http internationalcall https://internationalcall.co/api/mcp
```

**Cursor, Windsurf, VS Code and other clients** that read an `mcp.json`:

```json
{
  "mcpServers": {
    "internationalcall": {
      "url": "https://internationalcall.co/api/mcp"
    }
  }
}
```

**Clients that only speak stdio** can bridge with [mcp-remote](https://www.npmjs.com/package/mcp-remote):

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

## Example questions it handles

- "How do I call 020 7946 0018 in London from the US?"
- "What is the IRS number for taxpayers abroad, and when is it open in my time?"
- "How do I reach the Korean National Pension Service from Canada?"
- "How much is a call to a mobile in the Philippines?"

## Data

- Dialing rules: libphonenumber metadata, plus the open [international dialing codes dataset](https://github.com/founden-bot/international-dialing-codes) (CC BY 4.0, [Zenodo DOI 10.5281/zenodo.23105930](https://doi.org/10.5281/zenodo.23105930)).
- Official numbers for callers abroad: the [calling-home-from-abroad dataset](https://github.com/founden-bot/calling-home-from-abroad), each line read on the organisation's own site and dated. The same directory is browsable at [internationalcall.co/call/from-abroad](https://internationalcall.co/call/from-abroad).
- Prices: the live per-minute rates InternationalCall.co charges.

InternationalCall.co is not affiliated with the organisations whose numbers it lists.

## Manifest

[`server.json`](server.json) is the server's registry manifest, the same file served at `https://internationalcall.co/.well-known/mcp.json`.

## Contact

hello@internationalcall.co
## Public REST API, Browser Extension & Embeddable Widget

- **Free REST API & OpenAPI 3.1**: [internationalcall.co/docs/api](https://internationalcall.co/docs/api) (`/api/v1/lookup`, `/api/v1/dialing`, `/api/v1/rates`, `/openapi.json`, CORS enabled, no API key).
- **Click-to-Call Browser Extension (Chrome, Edge, Firefox)**: [github.com/founden-bot/internationalcall-browser-extension](https://github.com/founden-bot/internationalcall-browser-extension) / [internationalcall.co/extension](https://internationalcall.co/extension).
- **Embeddable Directory Widget (CC BY 4.0)**: [internationalcall.co/embed](https://internationalcall.co/embed) and [Hugging Face Space](https://huggingface.co/spaces/internationalcall/call-home-from-abroad).
- **Data-Only Travel eSIM Calling Guide**: [internationalcall.co/call/make-calls-with-data-only-esim](https://internationalcall.co/call/make-calls-with-data-only-esim).


### Dedicated overseas calling guides
- [Call the IRS from abroad (+1 267-941-1000)](https://internationalcall.co/call/irs-from-abroad)
- [Call USCIS from outside the US (+1 212-620-3418)](https://internationalcall.co/call/uscis-from-abroad)
- [Call Social Security & Medicare from abroad](https://internationalcall.co/call/social-security-from-abroad)
- [Call HMRC from abroad (+44 overseas numbers)](https://internationalcall.co/call/hmrc-from-abroad)
- [Call UK State Pension & DWP International Pension Centre](https://internationalcall.co/call/dwp-pension-from-abroad)
- [Call the CRA & Service Canada from abroad](https://internationalcall.co/call/cra-from-abroad)
- [Call the ATO & Centrelink from overseas (+61 numbers)](https://internationalcall.co/call/ato-centrelink-from-abroad)
- [Make phone calls with a data-only travel eSIM](https://internationalcall.co/call/make-calls-with-data-only-esim)
- [Call a landline or mobile over Wi-Fi (no SIM card)](https://internationalcall.co/call/call-landline-over-wifi)


### 4. `check_toll_free_from_abroad` (added in v1.4.0)
Checks whether a toll-free number (US/Canada 1-800/888/877/866/855/844/833, UK 0800/0808, Australia 1800/1300, Mexico 800, Colombia 01-8000) works from outside its home country, returns the browser-calling rate on InternationalCall.co, and matches any verified official overseas geographic alternative in our directory.

- Complete machine-readable reference: https://internationalcall.co/llms-full.txt
- Open CC BY 4.0 calling rates CSV: https://github.com/founden-bot/international-dialing-codes/blob/main/international-calling-rates.csv
