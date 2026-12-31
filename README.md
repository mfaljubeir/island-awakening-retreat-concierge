# Island Awakening — Retreat Concierge
### Advanced Agentic AI Systems Engineering · Final project

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mfaljubeir/island-awakening-retreat-concierge/blob/main/Island_Awakening_Retreat_Concierge_V3.ipynb)
A bilingual, branded concierge for Island Awakening's Surf & Flow retreat, Sri Lanka, **22–29 January 2027**. This is an independent, read-only extension of the earlier assistant; it does not query or modify actual guest bookings.

## Problem and target users
Retreat guests repeatedly ask about their itinerary, inclusions, surfing, workshops and arrival/departure. Fixed FAQs do not handle personalized schedule variants and generic chatbots can invent answers. Four specialized roles separate routing, factual schedule retrieval, guide retrieval and independent review. Guests and the organizer can use a source-grounded answer and inspect the execution trace.

## Run the actual web interface

**Repository files:** [self-contained Colab notebook](Island_Awakening_Retreat_Concierge_V3.ipynb) and [complete source code archive](Island_Awakening_Retreat_Concierge_GitHub.zip). Download and extract the archive to access all Python modules, HTML/CSS/JS, data, tests, and assets. For local commands below, open a terminal in the extracted project directory.

Python 3.9+ for offline demonstration (Python 3.11+ recommended for live packages):
```sh
python3 start.py --demo
```
Open http://127.0.0.1:8765. Offline mode is explicitly labelled; it uses deterministic test logic and no API calls.
For live inference, install the optional dependencies:
```sh
python3 -m pip install -r requirements.txt
python3 start.py --live
```
Enter your own Groq API key in the hidden terminal prompt or set the environment variable beforehand. It is not saved in the app. Live mode uses real Groq and LangGraph. Never put a key into a repository. Local demo binds to loopback only; do not expose this demo server to the public internet.

The self-contained Colab notebook launches the same interface privately via a kernel callback, without a public tunnel. [Open the Colab notebook](https://colab.research.google.com/github/mfaljubeir/island-awakening-retreat-concierge/blob/main/Island_Awakening_Retreat_Concierge_V3.ipynb). Run cells 1–4, then cell 7 (Open the Concierge) with Offline demo selected. For live mode, create your own Colab secret named `GROQ_API_KEY`, enable notebook access, enable configuration in cell 5, and select Live Groq in cell 7. Cell 6 is an optional live evaluation that consumes provider quota. No separate file upload is needed. The official logo is included in the packaged assets.

## Features
- Chat in English or Arabic; eight-day itinerary, guest surfing preferences and selected-date context.
- 39 activity records and 11 guide sections with immutable citations; time-pending entries explicitly marked.
- Guest calendar showing all eight days and both participant variants.
- Agents & workflow: agent branching diagram, activated path and measured event durations from the actual request; source IDs and independent review.
- Separate read-only API (`GET /api/metadata`, `GET /api/calendar`, `POST /api/ask`, `GET /health`).
- Source data is versioned JSON. No guest identity, room assignment, payment records or live booking integration.

## Roles
| Agent | Responsibility | Inputs / outputs |
|---|---|---|
| Planner | Determine schedule vs knowledge/clarification route | Validated question, explicit surfing preference, selected-date context → structured plan |
| Schedule Specialist | Retrieve permitted itinerary data and select verified record IDs | Plan → `get_schedule` results → extractive cited draft |
| Guide Specialist | Retrieve practical knowledge and select verified record IDs | Plan → `search_guide` result → extractive cited draft |
| Reviewer | Independently assess relevance, support, and citations | Draft + evidence → approve or request one revision |

The live agents make separate Groq calls. Planner suggestions are constrained by deterministic intent/date/preference rules; vague follow-ups can use the model's route with a user-selected date. The specialists select source IDs; code renders exact bilingual evidence so no model can fabricate factual text. A valid partial selection is repaired to retain every server-selected record (including pending times), and the correction is recorded in the audit trace. An invented ID or malformed selection fails closed. The native offline test double is not real AI.

## Workflow
```mermaid
flowchart TD
  Q[Guest question] --> G{Security gateway}
  G -->|safe| P[Planner Agent]
  G -->|blocked or invalid| F[Safe final response]
  P -->|schedule| S[Schedule Specialist]
  P -->|guide| K[Guide Specialist]
  P -->|clarify or identity| F
  S --> T1[get_schedule]
  K --> T2[search_guide]
  T1 --> E{Evidence available?}
  T2 --> E
  E -->|yes| D[Exact cited draft]
  E -->|no or pending| F
  D --> R[Reviewer Agent]
  R -->|approved| F
  R -->|reject, one retry| D
  R -->|retry exhausted| F
```
Plan-and-Execute and Reflection are implemented. The state machine supports native Python and LangGraph conditional branching. The UI visualizes the recorded execution; it does not manufacture agent statuses. Each request has a unique ID.

## Architecture
```mermaid
flowchart LR
  UI[Branded browser interface] --> API[Local HTTP API or Colab callback]
  API --> G[Guardrails]
  G --> LG[LangGraph: four agent roles]
  LG --> Tools[Allowlisted read-only tools]
  Tools --> KB[(Versioned retreat JSON)]
  LG --> Model[Groq]
  LG --> Audit[(JSONL event log)]
  Audit --> Trace[Request-level workflow view]
  Trace --> UI
```

## Security and privacy
Input size/type and explicit preference validation; bilingual injection screening; PII/contact identifier and number masking; allowlisted read-only tools; no booking mutations; evidence ID validation; false-write output filtering; independent review with bounded retry and abstention. The HTTP API rejects unknown fields, oversized JSON and foreign origins, applies a local rate limit and serves loopback only. Logs include only structured stage metadata, not raw prompts, API keys or guest records. These are layered educational safeguards, not full production security.

## Tests

Current release: 42/42 workflow and HTTP tests passed locally with zero skips. Earlier Colab run: 41/41 before source-completeness hardening. LangGraph parity: 8/8. Live evaluation reached 11/11 after the correction, but a later run completed 7/11 with four Groq rate-limited cases. Live availability depends on provider quota. See `docs/test_results.txt` inside the source archive.
```sh
python3 -m unittest discover -s tests -v
```
Coverage includes source-completeness repair, all eight days, full schedule, conditional surfing variant, Arabic queries, updated dinner times, catamaran day, pending times, unknown info, invalid dates/types, input injection, mutations, PII masking, invalid routes/citations, model failure, reflection and request trace. HTTP tests cover actual loopback endpoints, origin rejection and request validation; environments that prohibit socket binding skip those HTTP checks explicitly.

## Data and production next steps
- The user's latest schedule and amendments were approved for use on 31 December 2026. The source file is `retreat_assistant/data/retreat.json`. All pending times (including farewell dinner conflict) need final organizer confirmation before the trip. No invented time is supplied.
- For real guest use, deploy through a properly authenticated backend with rate limits, service-side secrets, stronger privacy and operational controls. Integrate a read-only approved-schedule feed after reviewing the guest app access model. The current prototype consumes a snapshot, not automatic live updates.
- Course deliverables/requirements traceability: see `docs/requirements_matrix.md`. Course submission is separate from repository publication.

## Source archive structure

The full source tree below is preserved inside the ZIP archive.
```
start.py                   Local launch and hidden credential prompt
server.py                  Loopback API and static frontend
static/                    HTML, CSS and JS, concierge/calendar/workflow
assets/                    Original Island Awakening logo
retreat_assistant/         Agents, tools, state graph, guardrails, audit, Colab adapter
retreat_assistant/data/    Versioned full itinerary and knowledge
tests/                     Workflow and HTTP integration tests
docs/                      Test records, architecture, requirement traceability
```
### SDAIA Academy — Advanced Agentic AI Systems Engineering

This project was developed as the final project for the Advanced Agentic AI Systems Engineering program at SDAIA Academy.

**Course Reference:** [SDAIA Academy GitHub](https://github.com/SDAIAAcademy)
