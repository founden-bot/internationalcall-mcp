# InternationalCall.co for AI assistants (MCP server)

[![InternationalCall.co MCP connector](https://glama.ai/mcp/connectors/co.internationalcall/dialing/badges/score.svg)](https://glama.ai/mcp/connectors/co.internationalcall/dialing)

Look up an overseas number, check when the office opens and see what the call costs. This read-only [Model Context Protocol](https://modelcontextprotocol.io) server works with Mistral, Claude, ChatGPT and other assistants that support remote MCP servers. The lookup is free. Only you can start a call in the dialer.

- **Server URL** (Streamable HTTP, no key) `https://internationalcall.co/api/mcp`
- **Registry name** `co.internationalcall/dialing` in the [Official MCP Registry](https://registry.modelcontextprotocol.io/?q=co.internationalcall%2Fdialing)
- **ChatGPT** [plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6affd728f990819186970fd62a2d5c5c)
- **Claude** [connector directory](https://claude.ai/directory/internationalcall-co)
- **Watch it answer** https://internationalcall.co/review/chatgpt-plugin-demo
- **REST API** https://internationalcall.co/docs/api ([OpenAPI](https://internationalcall.co/openapi.json))

## Use Mistral Vibe to find a number from abroad

1. In the workspace where you want to ask the question, open [Connectors in Mistral](https://chat.mistral.ai/connections). Choose **Add Connector** and **Custom MCP Connector**. Some accounts show **New connector** and **Add custom connector**. A shared workspace may need its administrator to do this.
2. Name it `InternationalCall`, paste `https://internationalcall.co/api/mcp` into **Server URL** and choose **Connect**. If asked, select **No Authentication** and **Add connector**. No API key is needed.
3. Choose **Try now** or select InternationalCall in a new chat. Give the country you’re calling from, the public office name and the department you need. Keep private phone numbers, tracking references, account details and codes out of the chat.

Try a question about the call you need to make. The links open the corresponding directory if you prefer to look up the line yourself.

- [Bank](https://internationalcall.co/call/bank-from-abroad?utm_source=github&utm_medium=guide&utm_campaign=mistral-calls&utm_content=bank) · “I’m in France and my UK bank lists an 0800 number. Which number does Barclays list to report a lost debit card from abroad? Show me the source.” Check the number in your banking app or on your card before you call.
- [Airline](https://internationalcall.co/call/airlines-from-abroad?utm_source=github&utm_medium=guide&utm_campaign=mistral-calls&utm_content=airline) · “I need to change a British Airways booking from Spain. Which UK line handles bookings and what does a call cost per minute?”
- [Tax office](https://internationalcall.co/call/tax-office-from-abroad?utm_source=github&utm_medium=guide&utm_campaign=mistral-calls&utm_content=tax) · “Estoy en México y el número 1-800 del IRS no funciona. ¿Qué número acepta llamadas del extranjero y a qué hora abre en Ciudad de México?”
- [Consulate](https://internationalcall.co/call/consular-help-abroad?utm_source=github&utm_medium=guide&utm_campaign=mistral-calls&utm_content=consulate) · “How do I reach the Embassy of Ireland in London for a consular enquiry? Where can I check holiday closures?”
- [USPS tracking](https://internationalcall.co/call/from-abroad/united-states/usps?to=US&n=18002221811&utm_source=github&utm_medium=guide&utm_campaign=mistral-calls&utm_content=parcel#call) · “Depuis la France, le 1-800-ASK-USPS ne passe pas. Quel service traite les problèmes de suivi d’un colis international ? Donne-moi la source, les horaires à Paris et le prix de l’appel.”

For that last question, searching by the letters on the notice identifies general customer care. Ask for the **USPS tracking** department by name to find the separate package line. Check the last carrier on the notice before calling. The connector can find a public number and quote the call. It cannot see a parcel’s status.

In a test about calling HMRC from Spain, Mistral returned the overseas Self Assessment line and identified the government source. Ask for the hours in your time zone and the rate for that specific line. If you choose to call through InternationalCall.co, a connected call uses prepaid credit, including time on hold. The person calling must be outside the US and its territories.

## Available tools in version 2.0.0

- `prepare_call` Checks a phone number and gives back a card with the number written correctly, the time where it rings and a button that opens the browser dialer with the number typed in. The person presses Call there.
- `get_dialing_instructions` The exact digits to dial from one country to another: the exit code, the country code, and the number with its leading 0 dropped or kept.
- `find_number_for_callers_abroad` Find a bank, tax office, pension office, airline, consulate or delivery company by name or public phone number, including a spelling like 1-800-ASK-USPS. Returns the published number, hours and source for callers abroad.
- `check_toll_free_from_abroad` Says whether a US or Canadian 1-800, UK 0800, Australian 1300 or 1800, Mexican 800 or Colombian 01-8000 number connects from another country, and which number to use when it does not.
- `get_call_price` What a call to a country or a specific number costs per minute from a web browser.
- `find_bank_and_gov_hotline_hub` For 15 countries: the lines its banks, tax office and other government offices answer from abroad, and which of its short and toll-free numbers do not connect from another country.

## Install the calling-abroad skill

For assistants that support Agent Skills, [calling-abroad](skills/calling-abroad/SKILL.md) can look up an overseas office line, explain how to dial a family landline or estimate the cost of a long hold. It uses public, read-only HTTPS requests and works without an MCP connection. The caller decides whether to dial.

Select `calling-abroad` from the `founden-bot/internationalcall-mcp` repository in your skills manager, or copy the [skill folder](skills/calling-abroad) into your assistant’s skills directory.

Try asking “I’m in Spain. Which HMRC number handles Self Assessment from abroad, what are its holiday hours, and what would 45 minutes on hold and 5 minutes talking cost?” You can also ask in Spanish, for example “¿A qué número del IRS puedo llamar desde México si el 1-800 no funciona?”

## Connect

**Claude** Settings, Connectors, Browse connectors, `InternationalCall.co`. In Claude Code:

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

**A client that only supports stdio** needs a local adapter for Streamable HTTP. Use your client’s approved adapter with `https://internationalcall.co/api/mcp` as the remote URL.

## Find an office in your language

These guides list overseas lines and explain which local numbers can fail abroad.

- **Español (`/es`)** https://internationalcall.co/es | [USCIS, IRS y Seguro Social](https://internationalcall.co/es/llamar/uscis-irs-desde-el-extranjero) | [Bancos de España y consulados (+34)](https://internationalcall.co/es/llamar/bancos-espana-desde-el-extranjero)
- **Português (`/pt`)** https://internationalcall.co/pt | [Bancos no Brasil (+55)](https://internationalcall.co/pt/ligar/bancos-brasil-do-exterior) | [Bancos, Finanças e AIMA em Portugal (+351)](https://internationalcall.co/pt/ligar/bancos-portugal-do-exterior)
- **Français (`/fr`)** https://internationalcall.co/fr | [Banques françaises, Ameli et CNAV (+33)](https://internationalcall.co/fr/appeler-depuis-etranger) | [Appeler les États-Unis](https://internationalcall.co/fr/appeler/etats-unis)
- **Deutsch (`/de`)** https://internationalcall.co/de | [Deutsche Banken, Behörden & 116 116 (+49)](https://internationalcall.co/de/aus-dem-ausland-anrufen) | [In die USA anrufen](https://internationalcall.co/de/anrufen/usa)
- **Tagalog (`/tl`)** https://internationalcall.co/tl | [Bangko, SSS, Pag-IBIG at PhilHealth (+63)](https://internationalcall.co/tl/tawag-sa-bangko-at-embahada)
- **العربية (`/ar`)** https://internationalcall.co/ar | [البنوك والسفارات والضمان الاجتماعي من الخارج](https://internationalcall.co/ar/ittisal-min-alkharij)
- **Full machine-readable reference** https://internationalcall.co/llms.txt and https://internationalcall.co/llms-full.txt

## Open CC BY 4.0 Feeds, 24-Country Toll-Free Tests & Interactive Spaces

For Perplexity, Claude, Gemini, RAG pipelines, and browser-based lookup without MCP:

- **Crawlable CC BY 4.0 Reference Feeds** https://internationalcall.co/feeds (`/feeds/calling-rates.json`, `/feeds/hotlines.json`, `/feeds/domestic-toll-free-tests.json`, `/feeds/hotlines.md`)
- **Interactive Bank, Airline & Tax Hotline Finder** https://internationalcall.co/call/hotline-finder
- **24-Country 86-Call Domestic Toll-Free Reachability Dataset (0800/1-800/1588/0120/900/444/9200)** https://internationalcall.co/call/international-toll-free-from-abroad | [Zenodo DOI 10.5281/zenodo.25646486](https://zenodo.org/records/25646487) | [Hugging Face Dataset](https://huggingface.co/datasets/internationalcall/domestic-toll-free-reachability-abroad-2026)
- **Google Connected Apps (Gemini / Google Search) Endpoint** `https://internationalcall.co/api/mcp/gemini/v1` (5 read-only tools, 5 locales: en-US, es-ES, fr-FR, de-DE, pt-BR)
- **January 2027 10-Language Overseas Calling Archive (EN/ES/PT/FR/DE/IT/NL/PL/JA/KO)** [Zenodo Permanent DOI 10.5281/zenodo.25651635](https://zenodo.org/records/25651635) | [10-Language Interactive Hugging Face Space](https://huggingface.co/spaces/internationalcall/january-2027-abroad-calling-finder) | [Multilingual Hugging Face Dataset](https://huggingface.co/datasets/internationalcall/january-2027-multilingual-overseas-hotlines) | [GitHub Pages Portal](https://founden-bot.github.io/calling-home-from-abroad/)
- **Live Interactive Hugging Face Spaces** [24-Country 0800/1588/444 Checker](https://huggingface.co/spaces/internationalcall/global-0800-1588-444-reachability) | [Post-Skype 207-Country Calculator](https://huggingface.co/spaces/internationalcall/skype-credit-alternative-calculator) | [Hotline Finder](https://huggingface.co/spaces/internationalcall/overseas-bank-tax-airline-hotline-finder)
- **13 Native-Language Domestic Toll-Free Guides** DE 0800 (`/de/0800-nummer-aus-dem-ausland`), ES 900 (`/es/llamar/900-desde-el-extranjero`), ES LATAM 800 (`/es/llamar/800-0800-desde-el-extranjero`), FR 3646/3939/3960 (`/fr/3646-3939-3960-depuis-etranger`), IT 800 (`/it/numero-verde-dall-estero`), JA 0120/0570 (`/ja/kaigai-kara-0120-0570`), KO 1588/1599 (`/ko/haeoe-1588-jeonhwa`), NL/BE 0800 (`/nl/0800-0900-bellen-vanuit-buitenland`), PL 800 (`/pl/infolinia-800-801-z-zagranicy`), PT BR 0800 (`/pt/ligar/0800-do-exterior`), TL PH 1-800-10 (`/tl/tawag-1-800-mula-abroad`), TR 444/0850 (`/tr/yurtdisindan-444-aramak`), AR 9200/800 (`/ar/ittisal-9200-min-alkharij`)

## Mobile apps & January 2027 urgent calling hubs

Calls run on the same prepaid credit balance across web, iPhone, iPad, Android, Windows and Linux (prepaid packs from $5, valid for 12 months, no monthly subscription, $0 connection fee):

- **iPhone & iPad (App Store, 50 store locales, 39-locale IAPs):** https://apps.apple.com/app/id6841345946
  - Banks, Embassies, IRS & US 1-800 lines: https://apps.apple.com/us/app/international-call-call-abroad/id6841345946?ppid=6a031614-efbd-4bc2-ae89-a02f2cfbc558
  - Holiday & New Year Calls Over Wi-Fi & Travel eSIM: https://apps.apple.com/us/app/international-call-call-abroad/id6841345946?ppid=0e5d5e5d-e4f3-4711-be8e-6f81855395f0
  - Live Phone Call Translator: https://apps.apple.com/us/app/international-call-call-abroad/id6841345946?ppid=2b9871ce-5142-4a66-bacf-d05d0c26d773
- **Android (Google Play, 83-locale prepaid credit packs):** https://play.google.com/store/apps/details?id=co.internationalcall.app
- **January 2027 Bank, Tax Office, Embassy & Airline Reopening Guides (10 languages):**
  - English hub: https://internationalcall.co/call/january-bank-embassy-tax-calls
  - Airlines & flight disruption hotlines: https://internationalcall.co/call/airlines-from-abroad
  - US 1-800 & toll-free from abroad: https://internationalcall.co/call/toll-free-from-abroad
  - Multilingual hubs: [ES](https://internationalcall.co/es/llamar/bancos-impuestos-aerolineas-enero), [FR](https://internationalcall.co/fr/appeler-banques-impots-aeriennes-janvier), [DE](https://internationalcall.co/de/banken-finanzamt-fluggesellschaften-januar), [PT](https://internationalcall.co/pt/ligar/bancos-impostos-companhias-aereas-janeiro), [JA](https://internationalcall.co/ja/kaigai-ginko-zeimu-koku-january), [KO](https://internationalcall.co/ko/haeoe-eunhaeng-segeum-hanggong-january), [IT](https://internationalcall.co/it/chiamare-banche-tasse-compagnie-aeree-gennaio), [NL](https://internationalcall.co/nl/banken-belastingdienst-luchtvaartmaatschappijen-januari), [TR](https://internationalcall.co/tr/ocak-banka-vergi-havayolu-arama), [PL](https://internationalcall.co/pl/banki-urzedy-linie-lotnicze-styczen)

## Good to know

- Calls are placed from any country outside the United States and its territories. A person inside the US gets the digits for their own phone.
- [See current calling rates](https://internationalcall.co/pricing).
- The directory of numbers for callers abroad: https://internationalcall.co/call/from-abroad
- iPhone, iPad, Android, Windows and browser versions: https://internationalcall.co/apps
- Help: https://internationalcall.co/support
