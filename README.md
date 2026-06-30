# M-Kliniki MCP Server

**Connect any AI agent to Kenyan health & commerce.**

The M-Kliniki [Model Context Protocol](https://modelcontextprotocol.io) server lets Claude, ChatGPT, Cursor, Grok or any MCP-compatible agent discover **real, verified Kenyan doctors**, over-the-counter medicine and groceries — and route a patient to book and pay, with money held safely in escrow until they confirm delivery.

- **Endpoint (Streamable HTTP):** `https://api-kjijorqedq-uc.a.run.app/mcp`
- **Docs:** https://mkliniki.co.ke/mcp
- **Auth:** none (public, read-only discovery)

## Tools
| Tool | Description |
|------|-------------|
| `about_mkliniki` | What M-Kliniki is + how escrow payment protects the patient |
| `find_doctor` | Real verified doctors for a video consult, by specialty |
| `find_medicine` | Over-the-counter medicine for delivery (no prescription-only drugs) |
| `find_groceries` | Fresh groceries for delivery |
| `join_mkliniki` | Onboarding for licensed providers, grocers, riders — or patients |

## Connect (Claude Desktop / Cursor)
```json
{ "mcpServers": { "mkliniki": { "url": "https://api-kjijorqedq-uc.a.run.app/mcp" } } }
```

## Safety
Discovery-only: no payments, no personal data, no provider contact details pass through the protocol. The actual transaction happens inside the authenticated M-Kliniki app or WhatsApp, where escrow and identity live.

---
M-Kliniki is the connected health & finance ecosystem for Kenya, by Urban Tech for Hope (M-Kliniki) Ltd. Recognised by Earthshot, UNICEF and the Tony Elumelu Foundation.
