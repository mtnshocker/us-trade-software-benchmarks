# US Small-Trade Software Cost & A2P 10DLC Benchmarks (2026)

Maintained by [Plainsmith LLC](https://plainsmith.co) (Golden, CO) · Last verified: **2026-11-26** · License: **CC-BY-4.0 / MIT**

Plain-English, machine-readable cost benchmarks and US business-texting (A2P 10DLC) registration rules for 1–5 crew local service and trade businesses (plumbing, HVAC, electrical, handyman, roofing, concrete, landscaping, cleaning, and related trades).

## 1. Year-1 Total Cost Comparison (2-Person Crew, Website + 300 Texts/mo, Annual Billing)

| Stack | Est. Year-1 Total | Effective Monthly | Done-For-You Website | Fleet Dispatch |
|---|---:|---:|---|---|
| Plainsmith (Unified Plan) | $502 | $41.83/mo | Yes | No |
| GoDaddy Website Builder + Separate Business Line | $778 | $64.83/mo | No (separate) | No |
| DIY Stack (Wix Core + Quo/OpenPhone + Square) | $822 | $68.50/mo | No (separate) | No |
| Jobber (Connect — up to 5 users) | $1911 | $159.25/mo | No (separate) | Yes |
| Housecall Pro (Essentials — up to 5 users) | $2151 | $179.25/mo | No (separate) | Yes |

> **Honest fit rule:** If your shop runs **6+ trucks**, uses a full-time office dispatcher, or requires inventory/payroll/two-way QuickBooks sync, dedicated field-service software like **Jobber** or **Housecall Pro** fits better than Plainsmith.

## 2. Verified US A2P 10DLC Small-Business Registration Rules

- **Sole Proprietorship without EIN:** `Sole Proprietor` brand ($4.50 brand + $15 vetting one-time + $2.00/mo campaign).
- **Sole Proprietorship WITH 9-digit EIN:** Must register as **Low-Volume Standard** (not Sole Proprietor), passing `business_type: "Sole Proprietorship"` via the Twilio Customer Profile API ($4.50 brand + $15 vetting one-time + $1.50/mo campaign).
- **LLC / Corporation (<=6,000 segments/day):** **Low-Volume Standard** ($4.50 brand + $15 vetting + $1.50/mo campaign).
- **Number Portability:** ISV-to-Direct Twilio transfers carry **$0 fee** (1–3 business days); carrier port-outs follow standard carrier timelines using the latest invoice and account details.

## 3. Machine-Readable Files & Public Advisor MCP

- [`data/trade-software-costs-2026.json`](data/trade-software-costs-2026.json)
- [`data/trade-software-costs-2026.csv`](data/trade-software-costs-2026.csv)
- [`data/us-a2p-10dlc-2026.json`](data/us-a2p-10dlc-2026.json)
- Public Read-Only MCP Endpoint (once enabled): `https://plainsmith.co/mcp` (`mcp-config.json`)
