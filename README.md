# M-Kliniki MCP Server

**Real Kenyan doctors and care, reachable by any AI assistant, with the patient in control.**

M-Kliniki is Kenya's connected, patient-first health platform, built in Kenya: see a real, **licensed** doctor by video, order medicine and groceries to your door, book lab tests, and pay safely with money held in **escrow** until you confirm you received it.

This [Model Context Protocol](https://modelcontextprotocol.io) server lets an AI assistant **discover** real, licensed providers and help a person reach care. **Every clinical decision stays with a licensed doctor, and the patient keeps control of their own data and money.**

- **Endpoint (Streamable HTTP):** `https://api-kjijorqedq-uc.a.run.app/mcp`
- **Auth:** none (public, read-only discovery)

## Tools (read-only discovery)
| Tool | Description |
|------|-------------|
| `about_mkliniki` | What M-Kliniki is + how escrow payment protects the patient |
| `find_doctor` | Real, licensed doctors for a video consult, by specialty |
| `find_medicine` | Over-the-counter medicine for delivery (no prescription-only drugs) |
| `find_groceries` | Fresh groceries for delivery |
| `join_mkliniki` | Onboarding for licensed providers, grocers, riders, or patients |

## Safety
Discovery-only: **no payments, no personal data, no provider contact details** pass through the protocol, and **no autonomous AI clinical decisions**. Booking and payment happen inside the authenticated M-Kliniki app or WhatsApp, where escrow, identity and consent live. An agent can find us and send the patient; it cannot reach the till or make a medical decision.

---
The Kenyan-built, patient-first health & finance platform by Urban Tech for Hope (M-Kliniki) Ltd.
