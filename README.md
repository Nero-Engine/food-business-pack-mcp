# Food Business Pack

[![Food Business Pack MCP connector](https://glama.ai/mcp/connectors/io.github.Nero-Engine/food-business-pack/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Nero-Engine/food-business-pack)

Free tools, with live Food Standards Agency, planning, crime and Companies House lookups, that a UK food business's AI assistant uses: your hygiene rating and scores explained with the fix and the re-rating route, rivals nearby, a premises check before a lease or a flue, menu pricing to a target GP with yield and VAT, catering quotes with a deposit, plain words rules from allergens to the tipping law, and checklists.

**Endpoint:** `https://food-business-pack.nerolabs.workers.dev/mcp` (MCP, Streamable HTTP)
**Sign-in:** None. No account, no key and no sign-in: add the address and use it.
**How to connect:** https://food-business-pack.nerolabs.workers.dev/docs
**Privacy:** https://food-business-pack.nerolabs.workers.dev/privacy
**Support:** founder@neroengine.com

## Tools

| Tool | What it does |
|---|---|
| `list_capabilities` | What Food Business Pack can do. Lists Food Business Pack's tools, the services and default prices, the rules topics, the checklists, the live sources and what it deliberately does not do. |
| `food_hygiene_check` | Live food hygiene rating check: your scores explained, the fix, re-rating and rivals nearby. Live Food Standards Agency food hygiene rating for a UK food business by name and postcode: the rating, date and the three inspection scores (hygiene, structural, confidence in management), what each score means, how they add up to the rating, the part to f... |
| `premises_check` | Live premises check for a food business: planning constraints, flood alerts and crime nearby. Live check of a UK food premises by postcode before a lease, a change of use, a hot food takeaway or an extraction flue: conservation area, listed building, Article 4 direction and flood risk zone from planning.data.gov.uk (England), what each means for a f... |
| `company_check` | Live Companies House check on a supplier, landlord or catering client. Live Companies House check on a UK company by number or name: status (active, dissolved, in liquidation), age, registered office, accounts and confirmation statement overdue or not, insolvency history and warnings. |
| `quote_catering_job` | Catering quote: per head menus, staff hours, hire, travel, VAT and deposit. Prices a catering job from the caterer's own prices or labelled defaults: each menu per guest, chef and server hours, hire items, a tasting, weekend or late finish uplift, a repeat client discount, travel past the free miles, the minimum charge, VAT if regi... |
| `menu_price_check` | Menu pricing and GP calculator: dish cost with yield, price per portion and VAT. Costs a dish from its ingredients as bought (price, pack size, unit) and as used (amount, unit), with the yield after trimming, peeling, boning and cooking loss (or the waste percent), splits it by portions, adds garnish and packaging, then gives the menu p... |
| `food_rules_check` | UK rules for food businesses: registration, allergens, temperatures, licences, tips and waste. Before acting, returns a verdict (allowed, check_first, must_do) for the topic and nation, with what to do step by step, the law in plain words and official sources. |
| `food_business_checklist` | Food business checklists: opening, inspection day, allergen matrix, daily checks and event days. Step by step lists a UK food business follows. |
| `trade_profile` | Check the food business's details. Checks the business's own details (Nero Trade Profile v1: trading name, Companies House number, membership or licence and number such as Council food business registration (reference number) or Level 2 Food Hygiene certificate (certificate number) or Premis... |

Every tool carries a plain title and the read-only, destructive and open-world hints, so your AI app can ask before anything that changes data.

## Skills

The server also serves ready playbooks over the MCP Skills extension (`skills/list`, `resources/read`), so an AI app that supports skills can follow them:

- **price-a-menu-dish**: Cost and price a dish for a UK cafe, restaurant, takeaway or caterer: collect the ingredients as bought and as used with yields, work out the cost per portion, set the menu price for a target gross profit with the right VAT, and say what GP the current price really makes. Use when a food business asks what to charge for a dish, whether a dish makes money, or about GP or food cost.
- **improve-a-food-hygiene-rating**: Help a UK food business understand and improve its food hygiene rating: read its live Food Standards Agency rating and inspection scores, explain what each score means, name the part to fix first and the target for the next rating up, list the fixes, compare rivals nearby, and set out how to ask for a re-rating or appeal. Use when a business mentions its rating, an inspection report, a low score or preparing for an inspection.
- **quote-a-catering-job**: Quote a catering job for a UK caterer, private chef or food truck: collect guest numbers, menu, staff hours, hire and travel, price it with VAT and a deposit, and list what must be agreed in writing. Use when a caterer pastes an event enquiry or asks what to charge for an event.

## Connect

- **Claude (web or desktop):** Settings, Connectors, Add custom connector, paste the endpoint.
- **ChatGPT:** Settings, Apps and connectors, Advanced settings, switch on Developer mode, then Create, paste the endpoint, No authentication.
- **Claude Code:** `claude mcp add --transport http food-business-pack https://food-business-pack.nerolabs.workers.dev/mcp`
- **Cline:** add `"food-business-pack": { "type": "streamableHttp", "url": "https://food-business-pack.nerolabs.workers.dev/mcp" }` under `mcpServers` in cline_mcp_settings.json (see llms-install.md).
- **Gemini CLI:** `gemini extensions install https://github.com/Nero-Engine/food-business-pack-mcp`
- **Cursor, VS Code, Windsurf and others:**

```json
{ "mcpServers": { "food-business-pack": { "type": "http", "url": "https://food-business-pack.nerolabs.workers.dev/mcp" } } }
```

## Try asking

- "What is the food hygiene rating of Bettys Tea Rooms in Harrogate, and how do they compare with cafes nearby?"
- "A salmon side costs 18 pounds for 1.2 kg with 75% yield; I use 150 g a portion. What should I charge for 70% GP if I eat in?"
- "Quote 80 guests a buffet with 2 servers for 5 hours and a chef for 6 hours, 30 miles away, VAT registered."

## Good to know

- Built for UK cafes, restaurants, takeaways, caterers, food trucks and home bakers. Every answer shows its working and sources and lists what the trade must check. The trade doing the work stays responsible for it.
- Free forever: no sign-up, no key, no daily cap, no paid plan.
- Catering prices are indicative defaults labelled in every answer; pass your own price list. Menu pricing uses only the numbers you give.
- Food hygiene ratings come from the Food Standards Agency, planning data from planning.data.gov.uk, crime from data.police.uk and flood alerts from the Environment Agency (Open Government Licence), and company data from Companies House, asked live each time.
- Rules checks summarise UK food hygiene, food information and allergen law, licensing, pavement licences, the Employment (Allocation of Tips) Act 2023, calorie labelling, planning use classes, waste law and fire and gas safety in our own words, with the source named in every answer. Not legal advice.

## Privacy

What is kept, what is never kept, and how to get data deleted: https://food-business-pack.nerolabs.workers.dev/privacy. Usage counts log the tool name, time, AI app name, country and a one-way scrambled caller code; never your questions, the answers or IP addresses.

This repository holds the listing only (README and server.json). The server runs at the endpoint above.

Built by Nero Labs (Nero Engine Group Ltd, UK).
