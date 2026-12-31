# InternationalCall.co MCP Plugin (v2.1.0)

Official remote MCP plugin for **Cursor**, **Claude Code**, **Grok Bot**, and any MCP client.

InternationalCall.co lets callers **outside the United States** call any international landline, mobile, bank, tax office, airline, embassy, or US/Canadian 1-800 number straight from their browser with prepaid per-minute credit (from $5, valid 12 months, no subscription).

## Remote MCP Endpoints

- **Public + optional OAuth 2.1 endpoint:** `https://internationalcall.co/api/mcp`
- **OAuth 2.1 connected endpoint:** `https://internationalcall.co/api/mcp/connect`
- **OAuth 2.1 discovery:** `https://internationalcall.co/.well-known/oauth-authorization-server` and `https://internationalcall.co/.well-known/oauth-protected-resource/api/mcp`
- **Server card:** `https://internationalcall.co/.well-known/mcp/server-card.json`
- **Official MCP Registry:** `co.internationalcall/dialing`

All 6 core lookup, dialing, and rate tools work immediately with zero API key or account. Connecting your InternationalCall.co account via OAuth 2.1 (PKCE S256 + RFC 7591 Dynamic Client Registration) also unlocks `check_balance` and one-click top-up links.

## Tools

1. `prepare_call`: Checks any phone number, shows the local time and office hours where it rings, gives the live per-minute rate, and returns a browser dialer link with the number prefilled (for callers outside the US).
2. `get_dialing_instructions`: Returns exact international exit code, country code, and trunk-zero dialing digits between any two countries.
3. `find_number_for_callers_abroad`: Searches 3,289+ verified overseas numbers for banks, tax offices (IRS, HMRC, CRA, ATO, Belastingdienst), pensions, airlines, consulates, and parcel carriers, including vanity numbers like `1-800-ASK-USPS`.
4. `check_toll_free_from_abroad`: Checks whether a US/Canadian 1-800, UK 0800, Australian 1300/1800, Mexican 800, or Colombian 01-8000 number works from abroad and returns the verified international alternative when it does not.
5. `get_call_price`: Returns live per-minute landline and mobile rates across 200+ countries (e.g. US from $0.03/min, UK $0.03/min landlines / $0.06/min mobiles, Australia $0.05/min landlines / $0.13/min mobiles, Germany $0.05/min landlines / $0.08/min mobiles).
6. `find_bank_and_gov_hotline_hub`: Returns verified bank, tax office, and government hotline hubs across 15 major countries.
7. `check_balance` (OAuth 2.1): Checks your connected InternationalCall.co calling credit balance, covered minutes for a destination, and provides a signed one-click top-up link when balance is low.

## Install in Cursor

Add to `.cursor/mcp.json` or install from the Cursor Marketplace:

```json
{
  "mcpServers": {
    "internationalcall": {
      "type": "http",
      "url": "https://internationalcall.co/api/mcp"
    }
  }
}
```

## Links

- Website & Dialer: https://internationalcall.co
- AI Assistant Connector Hub: https://internationalcall.co/apps
- API & MCP Docs: https://internationalcall.co/docs/api
- January 2027 Bank, Tax & Airline Hotline Guide: https://internationalcall.co/call/january-bank-embassy-tax-calls
- iPhone & iPad App: https://apps.apple.com/app/id6841345946
- Android App: https://play.google.com/store/apps/details?id=co.internationalcall.app
- Support: hello@internationalcall.co (O-mega Enterprise, Inc.)
