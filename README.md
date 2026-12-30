# M-Kliniki MCP Server

**Real Kenyan doctors and care, reachable by any AI assistant, with the patient in control.**

M-Kliniki is Kenya's connected, patient first health platform, built in Kenya: see a real, licensed doctor by video, order medicine and groceries to your door, book lab tests, and pay safely with money held in escrow until you confirm you received it.

This [Model Context Protocol](https://modelcontextprotocol.io) server lets an AI assistant discover real, licensed providers and help a person reach care. Every clinical decision stays with a licensed doctor, and the patient keeps control of their own data and money.

- Endpoint (Streamable HTTP): `https://api-kjijorqedq-uc.a.run.app/mcp`
- Auth: none (public, discovery only)

- MCP Registry name: `ke.co.mkliniki/mkliniki`

## Connect
```json
{ "mcpServers": { "mkliniki": { "type": "http", "url": "https://api-kjijorqedq-uc.a.run.app/mcp" } } }
```
In Claude: Settings, Connectors, Add custom connector, then paste the endpoint.

Try: *"Find a paediatrician in Kenya for a video consult."*

**Emergencies:** this server cannot dispatch help. In Kenya, call 999 or 112.

## Tools (discovery only)
| Tool | Description |
|------|-------------|
| about_mkliniki | What M-Kliniki is and how escrow payment protects the patient |
| find_doctor | Real, licensed doctors for a video consult, by specialty |
| find_medicine | Pharmacy items that do not need a prescription, for delivery |
| find_groceries | Fresh groceries for delivery |
| join_mkliniki | Onboarding for licensed providers, grocers, riders, or patients |

## Safety
Discovery only: no payments, no personal data, no provider contact details pass through the protocol, and no autonomous AI clinical decisions. Booking and payment happen inside the authenticated M-Kliniki app or WhatsApp, where escrow, identity and consent live. An agent can find us and send the patient; it cannot reach the till or make a medical decision.

---
The Kenyan built, patient first health and finance platform by Urban Tech for Hope (M-Kliniki) Ltd.
