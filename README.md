# InternationalCall.co MCP Plugin (v2.1.0)

Official remote MCP plugin for **Cursor**, **Claude Code**, **Grok Bot**, and any MCP client.

Callers outside the United States and its territories can check overseas numbers for landlines, mobiles, banks, tax offices, airlines and embassies. Where supported, they can call from their browser with prepaid credit. The caller sees the rate before deciding whether to call.

## A card says to call collect

> I’m in Mexico with a data-only eSIM. My Canadian RBC credit card says to call collect. What should I ask the hotel in Spanish, and what if it has no operator service?

The [calling-abroad skill](skills/calling-abroad/SKILL.md) helps Claude Code, Gemini CLI and GitHub Copilot distinguish a credit card desk from telephone banking or app support. It also works without a connector, using public information. [Get the skill or see installation instructions](https://internationalcall.co/apps#calling-abroad).

Use [the bank lookup](https://internationalcall.co/api/v1/lookup?organisation=RBC&country=CA) to check which department handles the issue. [Open a Spanish request card for the RBC credit card department](https://founden-bot.github.io/calling-home-from-abroad/collect/#desk-rbc-credit-collect/es) and save it offline. Verify the number with the bank before calling. Only an operator can ask the bank to accept the charges. A hotel may charge separately. A direct browser call uses the caller’s credit.

Use only the public name of the bank and the country where the account is held. Keep PINs, card images and security codes out of the conversation.

## Remote MCP Endpoints

- **Public + optional OAuth 2.1 endpoint:** `https://internationalcall.co/api/mcp`
- **OAuth 2.1 connected endpoint:** `https://internationalcall.co/api/mcp/connect`
- **OAuth 2.1 discovery:** `https://internationalcall.co/.well-known/oauth-authorization-server` and `https://internationalcall.co/.well-known/oauth-protected-resource/api/mcp`
- **Server card:** `https://internationalcall.co/.well-known/mcp/server-card.json`
- **Official MCP Registry:** `co.internationalcall/dialing`

The six public tools work without an account or API key. Connecting your InternationalCall.co account via OAuth 2.1 (PKCE S256 + RFC 7591 Dynamic Client Registration) also unlocks `check_balance` and one-click top-up links.

## Tools

1. `prepare_call`: Checks any phone number, shows the local time and office hours where it rings, gives the live per-minute rate, and returns a browser dialer link with the number prefilled (for callers outside the US).
2. `get_dialing_instructions`: Returns exact international exit code, country code, and trunk-zero dialing digits between any two countries.
3. `find_number_for_callers_abroad`: Searches verified overseas numbers for banks, tax offices (IRS, HMRC, CRA, ATO, Belastingdienst), pensions, airlines, consulates, and parcel carriers, including vanity numbers like `1-800-ASK-USPS`.
4. `check_toll_free_from_abroad`: Checks whether a US/Canadian 1-800, UK 0800, Australian 1300/1800, Mexican 800, or Colombian 01-8000 number works from abroad and returns the verified international alternative when it does not.
5. `get_call_price` returns the current per-minute price for a country or supported phone number.
6. `find_bank_and_gov_hotline_hub`: Returns verified bank, tax office, and government hotline hubs across 15 major countries.
7. `check_balance` (OAuth 2.1): Checks your connected InternationalCall.co calling credit balance, covered minutes for a destination, and provides a signed one-click top-up link when balance is low.

## Install in Cursor

Add the following to `.cursor/mcp.json`.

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
## January 2027 Urgent Calling Guides (Banks, Tax, Airlines, Embassies & Insurers)

- **January 1 to 15, 2027 Bank, Tax Office, Airline & Embassy Calling Guide:** https://internationalcall.co/call/january-bank-embassy-tax-calls
- **Travel Insurance 24/7 Emergency & Credit-Card Benefits Abroad (Allianz, AIG, Chase Sapphire, Amex, Capital One):** https://internationalcall.co/call/travel-insurance-emergency-from-abroad
- **Home, Car & Life Insurance Claims From Abroad:** https://internationalcall.co/call/insurance-claim-from-abroad
- **Activate a New US Debit or Credit Card Abroad (including 1-800-992-3808):** https://internationalcall.co/call/activate-us-card-from-abroad
- **Airlines, Cancelled Flights & Lost Baggage Abroad:** https://internationalcall.co/call/airlines-from-abroad | https://internationalcall.co/call/flight-cancelled-abroad | https://internationalcall.co/call/lost-baggage-abroad

## For Businesses With Customers Abroad (Free Browser Call Button)

Let international guests, patients, university applicants, or clients call your existing phone number free from their web browser with one press (zero app, zero price shown to the caller, automated 6-digit phone verification, hard daily/monthly spend caps, and Stripe VAT invoices):

- Setup & live office-number rate preview: https://internationalcall.co/business/call-button
- Zero-JS HTML button, iframe & React embed templates: https://github.com/founden-bot/free-browser-call-button

## About

InternationalCall.co is a browser-to-phone calling service founded by [Yuma Heymans](https://x.com/yumahey), founder of Founden.
