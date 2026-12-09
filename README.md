# Ace Handy Man Services: Multi-Agent n8n Workflow

An AI-powered customer service automation built in n8n. A customer submits a handyman request through a Google Form, and four specialized AI agents identify the service, calculate an itemized quote from Google Sheets, propose three appointment times, and email the customer a personalized response.

![Workflow](n8n-handyman.png)

## How it works

Google Form → Google Sheets → **Intake Agent** → **Pricing Agent** → **Scheduling Agent** → **Communication Agent** → Gmail

| Agent | What it does |
|---|---|
| **Intake** | Reads the customer's own description and matches it to the service catalog (there is no service dropdown). Requests that are unclear or don't match are flagged, and a clarification email is sent. |
| **Pricing** | Looks up the base price and urgency fee in Google Sheets and uses a JavaScript tool for exact arithmetic. |
| **Scheduling** | Proposes three time slots based on urgency (High: within 24 hours, Medium: within 48 hours, Low: 3–4 days), each labeled **PROPOSED, NOT CONFIRMED**. |
| **Communication** | Writes a professional email with an itemized quote and the proposed times, validated before Gmail sends it. |

**Pricing formula:** Total = Base Service Price + Travel Fee + Urgency Fee

Prices live in Google Sheets, not in the workflow, so changing a price in the spreadsheet updates future quotes without editing any n8n code or prompts.

## Example

Faucet Replacement, ZIP 76706, High urgency: $120 base + $0 travel + $100 urgency = **$220**

## Tools

n8n (self-hosted in Docker) · OpenAI · Google Forms · Google Sheets · Gmail · JavaScript

## Run it yourself

1. In n8n, go to **⋯ → Import… → From File** and choose `AceHandyMan.json`.
2. Add your own OpenAI, Google Sheets and Gmail credentials to the nodes.
3. Point the Google Sheets nodes to a spreadsheet with `Customer_Requests`, `Service_Prices`, `Travel_Fees` and `Urgency_Fees` tabs.

*Built by Syrit Bansi as part of an AI course project.*
