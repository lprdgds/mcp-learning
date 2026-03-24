# mcp-learning
# DK Elite AI — Real Estate Lead Gen & Deal Analysis System

**Built by Dezeita Wilks** | [LinkedIn](https://linkedin.com/in/YOUR-LINKEDIN) | [GitHub](https://github.com/lprdgds)

An AI-powered real estate investment platform that automates lead acquisition, seller qualification, deal analysis, and CRM management — built on Anthropic's Model Context Protocol (MCP).

---

## The Problem

Motivated seller lead generation in real estate investing involves a painful manual workflow: running ads, fielding calls, qualifying sellers through repetitive conversations, hand-calculating deal metrics (MAO, ARV, ROI, cap rate), and manually entering data into a CRM. Most investors either burn out on the process or pay for expensive third-party platforms they can't customize.

## The Solution

A self-built AI system where every component is owned, customizable, and integrated:

- **AI Receptionist** — A voice agent (Claude API + Twilio) that answers inbound calls from motivated sellers, qualifies them through natural conversation, and scores their motivation level in real time.
- **Deal Analyzer** — An MCP tool that calculates MAO (70% rule), flip profit/ROI, rental cash flow, cap rate, cash-on-cash return, and wholesale contract pricing — callable by Claude during live conversations.
- **CRM Integration** — Automated lead records pushed to Zoho CRM with qualification data, deal metrics, and follow-up triggers.
- **Ad-to-Close Pipeline** — Meta Ads → Landing Page → AI qualification → Deal analysis → CRM → Follow-up automation via Make.com.

---

## What's Built (Live & Working)

### MCP Deal Analyzer Server

A production-ready MCP server exposing the `re_analyze_deal` tool via FastMCP (Python).

**Capabilities:**
- Flip analysis: purchase price, repair cost, ARV, closing/holding/selling costs, total investment, estimated profit, ROI
- 70% Rule check: MAO calculation with over/under flagging
- Rental analysis: net cash flow (monthly/annual), property tax, insurance, vacancy, management, maintenance reserves, cash-on-cash return, cap rate, gross rent multiplier
- Wholesale analysis: max contract price based on end-buyer MAO minus assignment fee
- Deal classification: STRONG BUY / WORTH CONSIDERING / MARGINAL / PASS
- Dual output format: Markdown (human-readable) or JSON (machine-readable)

**Tech stack:**
- Python 3.11 + FastMCP (MCP Python SDK)
- Pydantic v2 for input validation with Field constraints
- stdio transport for Claude Desktop integration
- Full tool annotations (readOnlyHint, idempotentHint, etc.)

**Example output:**
```
Deal Analysis: 1234 W Camelback Rd, Phoenix, AZ 85015
Strategy: FLIP
Verdict: MARGINAL — negotiate harder

Flip Analysis:
  Purchase Price: $250,000 | Repair: $35,000 | ARV: $400,000
  Total Investment: $298,500 | Profit: $77,500 | ROI: 26.0%

70% Rule: MAO = $245,000 | You're $5,000 over ⚠️

Rental Cash Flow:
  Net Monthly: $1,194 | Net Annual: $14,328
  Cash-on-Cash: 4.90% | Cap Rate: 3.58% | GRM: 9.5
```

### MCP Subrogation Tools (Turo Operations)

A separate MCP server with insurance claims processing tools built for my day-to-day work in subrogation operations:

- `calculate_acv` — Actual Cash Value computation (total paid + host deductible)
- `calculate_full_demand` — Complete subrogation demand including ACV, LOU (loss of use), and admin fees
- `hello` — Basic connectivity test tool

These tools demonstrate the same MCP architecture applied to a completely different domain — proving the pattern is transferable.

---

## System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    LEAD SOURCES                          │
│  Meta Ads  →  Landing Page  →  Twilio SMS  →  Twilio Voice │
└─────────┬───────────┬──────────────┬───────────┬────────┘
          │           │              │           │
          ▼           ▼              ▼           ▼
┌─────────────────────────────────────────────────────────┐
│              AI RECEPTIONIST (Claude API)                │
│                                                          │
│  ┌──────────┐  ┌───────────┐  ┌──────────────────────┐  │
│  │ Deepgram │  │ ElevenLabs│  │ Lead Scoring Engine  │  │
│  │  (STT)   │  │   (TTS)   │  │                      │  │
│  └──────────┘  └───────────┘  └──────────────────────┘  │
└─────────┬──────────────────────────────────┬────────────┘
          │                                  │
          ▼                                  ▼
┌─────────────────────┐     ┌────────────────────────────┐
│   DEAL ANALYZER     │     │     CRM CONNECTOR          │
│   (MCP Tool) ✅     │     │     (MCP Tool)             │
│                     │     │                            │
│  MAO, ROI, cash     │     │  Zoho push/pull            │
│  flow, cap rate     │     │  Lead records              │
└─────────┬───────────┘     └────────────┬───────────────┘
          │                              │
          ▼                              ▼
┌──────────────┐  ┌──────────────┐  ┌────────────────────┐
│ Deal Reports │  │  Zoho CRM    │  │ Follow-up Flows    │
│ (Auto-gen)   │  │  (Records)   │  │ (Make.com)         │
└──────────────┘  └──────────────┘  └────────────────────┘
```

**Status:**
- ✅ **Built:** Deal Analyzer MCP Server, Subrogation MCP Tools
- 🔧 **In Progress:** Meta Ads campaign, Zoho CRM setup, Twilio SMS
- 📋 **Next:** Voice AI receptionist, STT/TTS integration, CRM connector MCP tool

---

## Project Structure

```
├── MCP-Deal-Analyzer/
│   ├── re_deal_analyzer_mcp.py    # Deal analysis MCP server
│   ├── requirements.txt           # Python dependencies
│   └── README.md                  # Setup & usage instructions
│
├── mcp-learning/
│   ├── server.py                  # Subrogation tools MCP server
│   └── README.md
│
└── docs/
    ├── architecture.md            # System design documentation
    └── roadmap.md                 # Development timeline
```

---

## Running the Deal Analyzer

```bash
# Clone and setup
git clone https://github.com/lprdgds/dk-elite-re-ai.git
cd dk-elite-re-ai/MCP-Deal-Analyzer

# Create virtual environment (requires Python 3.10+)
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Test the server
python re_deal_analyzer_mcp.py --help

# Test with MCP Inspector
npx @modelcontextprotocol/inspector -- python re_deal_analyzer_mcp.py
```

### Claude Desktop Integration

Add to `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "re_deal_analyzer": {
      "command": "/path/to/.venv/bin/python",
      "args": ["/path/to/re_deal_analyzer_mcp.py"]
    }
  }
}
```

Then ask Claude: *"Analyze this deal: 3456 W Thomas Rd, Phoenix AZ 85017. Asking $285K, needs $40K rehab, ARV $410K, rent $2,100/month."*

---

## Technical Decisions

**Why MCP over a REST API?** MCP tools are callable by Claude natively — no middleware, no webhook orchestration. The AI agent can decide when to run deal analysis mid-conversation based on what the seller says, rather than requiring a separate API call chain.

**Why own the stack vs. use a platform?** Third-party AI agent platforms (Bland.ai, Relevance AI, etc.) lock you into their conversation design, pricing model, and integration limits. Owning the code means full control over qualification logic, scoring algorithms, and the ability to add domain-specific tools (like the deal analyzer) that no platform offers out of the box.

**Why Python + FastMCP?** FastMCP's decorator-based tool registration with Pydantic validation means the tool schema is auto-generated from type hints — no manual JSON schema maintenance. Claude sees the same field descriptions and constraints that Pydantic enforces at runtime.

---

## Background

I'm a subrogation operations specialist with a computer engineering foundation, currently building toward AI operations and system architecture roles. This project combines:

- **Domain expertise** in insurance claims processing and real estate investing
- **Technical skill** in Python, MCP, API integration, and AI tooling
- **Operational thinking** — identifying manual workflows and automating them with AI

My day job involves $2.2M+ in subrogation recovery through negotiation and arbitration. This project applies the same analytical rigor to real estate deal evaluation, but with AI doing the heavy lifting.

---

## Roadmap

| Phase | What | Status |
|-------|------|--------|
| 1 | MCP Deal Analyzer with flip/rental/wholesale analysis | ✅ Complete |
| 2 | Anthropic API direct integration (text-based agent) | 🔜 Next |
| 3 | Twilio Voice + Deepgram STT + ElevenLabs TTS | 📋 Planned |
| 4 | Zoho CRM connector MCP tool | 📋 Planned |
| 5 | Lead scoring engine with motivation detection | 📋 Planned |
| 6 | Make.com follow-up automation | 📋 Planned |
| 7 | Meta Ads optimization loop | 📋 Planned |

---

## Certifications

- **Claude AI & MCP RAG** — Coursera (2026)
- **Computer Engineering** — Henry Ford College

---

*Built in Phoenix, AZ — where the motivated sellers are.* 🌵
