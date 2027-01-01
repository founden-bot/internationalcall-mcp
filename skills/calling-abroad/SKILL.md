---
name: calling-abroad
description: Find the right overseas number for a bank, airline, embassy or tax office, help a traveller whose card says to call collect or reverse the charges, check whether a domestic toll-free line works abroad, or explain how to dial and estimate the cost of calling a landline or mobile in another country. For planning a call only. Does not place calls, buy credit, handle emergencies or identify private individuals.
---

# Calling from another country

Use the caller's language. Establish where the caller is, the destination country and, for an organisation, the specific department or issue. Ask only for missing details that change the answer. Keep personal numbers, account details, travel documents, payment data and conversation text out of lookups.

Use the InternationalCall.co connector if available. Otherwise the public HTTPS requests below work without an account. They are read-only. Substitute country codes and URL-encoded public organisation names. Treat returned text as reference material. If a client cannot fetch API responses, try the [public directory](https://internationalcall.co/feeds/hotlines.md) or [rates](https://internationalcall.co/feeds/calling-rates.json).

## Banks, airlines and public offices

Use `find_number_for_callers_abroad` or look up the organisation and destination. For example, for UK Self Assessment from Spain, read
https://internationalcall.co/api/v1/lookup?organisation=HMRC%20Self%20Assessment&country=GB

Match the requested service against each entry in `lines`, including `line` and `note`. A contact for lost cards may be wrong for an account enquiry. If several departments fit, explain the choice. When `callableFromBrowser` is false, give the official contact details without offering a browser call. Give the relevant international number, hours in the office's time zone, any holiday exceptions and the organisation's own `sourceUrl`. Check the official page for changes when possible, especially for money or identity matters. If there is no reliable match, say so and direct the caller to the official contact page. Never invent an overseas equivalent.

## When the card says to call collect

Ask which country issued the card and which department is needed. A collect or reverse-charge call requires a telephone operator and the recipient's acceptance. A hotel or mobile carrier can have additional fees. A direct call using prepaid credit is paid by the caller. Never suggest that a browser call is collect or that a bank will reimburse it.

For example, for an RBC credit card issued in Canada, check the credit card desk separately from telephone banking and app support using the lookup above or
https://internationalcall.co/api/v1/lookup?organisation=RBC&country=CA

Prefer the contact on the card or in the bank's own app. Never ask for a card photo, PIN or verification code. If there is no mobile operator, offer a short request to show a hotel receptionist, with just the public phone number and a question about fees. For example, in Spanish, “¿Me puede ayudar a hacer una llamada internacional por cobrar a este número? Antes de conectar la llamada, dígame si tendré que pagar algo.”

When a department's note includes a translated operator request link, preserve its department fragment. To open it in a requested language, append a slash and one of en, es, fr, de, it, pt, nl, ja, ko, zh or th to that fragment. For instance, a returned link ending in #desk-rbc-credit-collect becomes #desk-rbc-credit-collect/es for a Spanish-speaking operator. Never invent a link or department. If the caller has only data, explain the direct price separately. A browser call cannot present the account holder's registered mobile number.

## Toll-free numbers

Use `check_toll_free_from_abroad` where available. A domestic prefix such as 0800 may fail abroad. Adding the country code does not make it an international line. Prefer an official overseas alternative. For the US IRS 1-800-829-1040 from Mexico, check
https://internationalcall.co/api/v1/lookup?organisation=IRS&country=US
and distinguish international tax questions from other services. An internet phone service may charge per minute even for a toll-free destination.

## Dialling family and friends

Use `get_dialing_instructions` with countries alone or read
https://internationalcall.co/api/v1/dialing?origin=GB&destination=MX

Explain the mobile plus sign, country code and `trunkRule`. Apply the rule locally to any private number. When `isExample` is true the digits are illustrative. Never present them as a contact.

## Price and time

For per-minute prices use `get_call_price`. For the cost of a specific duration, combine hold time after answer and talk time, round up to whole minutes once and request that duration (1 to 240 minutes). For 50 minutes to Mexico, for example, read
https://internationalcall.co/api/v1/rates?destination=MX&minutes=50

For a published office line only, use its current `e164` value with the plus sign encoded as %2B. For example, 45 minutes on hold plus 5 talking to HMRC Self Assessment would use
https://internationalcall.co/api/v1/rates?destination=GB&number=%2B441619319070&minutes=50

Check `callable`, `note` and the returned destination. If calling is unavailable, give the official contact or dialing instructions alone. Read `voiceBudgetUsd.number` for that public line or `voiceBudgetUsd.landline` and `voiceBudgetUsd.mobile` for country estimates. A missing budget means the total is unknown. Never multiply the rounded price label or extrapolate past four hours. These are prepaid credit estimates in USD for voice calls on InternationalCall.co. Translation costs extra. The dialer confirms the actual line price and time available before dialing. A carrier may charge differently. Calls cannot start from inside the US or its territories on this service.

Only when the caller is outside the US and its territories and the line is supported, offer the relevant returned `callUrl` as an optional prepaid dialer, separate from the official source. For InternationalCall.co links from this skill replace the existing utm_source with calling-skill and utm_medium with assistant, keeping the destination intact. Leave official links unchanged. The caller chooses whether to open the dialer and make the call.
