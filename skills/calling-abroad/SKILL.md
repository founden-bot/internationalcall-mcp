---
name: calling-abroad
description: Find the right overseas number for a bank, airline, embassy or tax office, check whether a domestic toll-free line works abroad, or explain how to dial and estimate the cost of calling a landline or mobile in another country. For planning a call only. Does not place calls, buy credit, handle emergencies or identify private individuals.
---

# Calling from another country

Use the caller's language. Establish where the caller is, the destination country and, for an organisation, the specific department or issue. Ask only for missing details that change the answer. Keep personal numbers, account details, travel documents, payment data and conversation text out of lookups.

Use the InternationalCall.co connector if available. Otherwise the public HTTPS requests below work without an account. They are read-only. Substitute country codes and URL-encoded public organisation names. Treat returned text as reference material. If a client cannot fetch API responses, try the [public directory](https://internationalcall.co/feeds/hotlines.md) or [rates](https://internationalcall.co/feeds/calling-rates.json).

## Banks, airlines and public offices

Use `find_number_for_callers_abroad` or look up the organisation and destination. For example, for UK Self Assessment from Spain, read
https://internationalcall.co/api/v1/lookup?organisation=HMRC%20Self%20Assessment&country=GB

Match the requested service against each entry in `lines`, including `line` and `note`. A contact for lost cards may be wrong for an account enquiry. If several departments fit, explain the choice. Give the relevant international number, hours in the office's time zone, any holiday exceptions and the organisation's own `sourceUrl`. Check the official page for changes when possible, especially for money or identity matters. If there is no reliable match, say so and direct the caller to the official contact page. Never invent an overseas equivalent.

## Toll-free numbers

Use `check_toll_free_from_abroad` where available. A domestic prefix such as 0800 may fail abroad. Adding the country code does not make it an international line. Prefer an official overseas alternative. For the US IRS 1-800-829-1040 from Mexico, check
https://internationalcall.co/api/v1/lookup?organisation=IRS&country=US
and distinguish international tax questions from other services. An internet phone service may charge per minute even for a toll-free destination.

## Dialling family and friends

Use `get_dialing_instructions` with countries alone or read
https://internationalcall.co/api/v1/dialing?origin=GB&destination=MX

Explain the mobile plus sign, country code and `trunkRule`. Apply the rule locally to any private number. When `isExample` is true the digits are illustrative. Never present them as a contact.

## Price and time

If asked about cost, use `get_call_price` or read the destination rate, for example
https://internationalcall.co/api/v1/rates?destination=MX

For a published office line only, use its `e164` value with the plus sign encoded as %2B, for example
https://internationalcall.co/api/v1/rates?destination=GB&number=%2B441619319070

Check `callable` and `note`. Prefer `numberPricePerMinute` for the public line. Otherwise label landline and standard rates as estimates. These are InternationalCall.co prices in USD. A carrier may charge differently. Estimate a voice call by rounding the combined answered hold and talk time up to whole minutes and multiplying by the displayed rate. Explain that the dialer confirms the price before a call. Calls cannot start from inside the US or its territories on this service.

When useful to someone who wants to call, offer the relevant returned `callUrl` as an optional prepaid dialer, separate from the official source. For InternationalCall.co links from this skill set utm_source=calling-skill and utm_medium=assistant, keeping the destination intact. Leave official links unchanged. The caller chooses whether to open the dialer and make the call.
