[简体中文](README.md) | English

> **LiangShuYuan (量枢院) Community Contribution** · Contributor: **易斋** · Program: Cohort 3 (LSY-03) (`TS-LSY03-011`)  
> [LiangShuYuan](https://lsy.quant789.com/) is an AI quantitative research co-creation community in the PandaAI ecosystem (independent of and not subordinate to QuantSkills). Full community showcase: [quantskills/LiangShuYuan](https://github.com/quantskills/LiangShuYuan).

# A2A Investor Roundtable Agent

A multi-agent A-share fundamental research application built on an Agent-to-Agent (A2A) deliberation architecture. A coordinator agent decomposes equity research requests, dispatches parallel evaluations to Buffett (moat/ROE/margin of safety), Peter Lynch (growth classification/PEG), and Philip Fisher (R&D/margins/management) sub-agents backed by PandaData APIs, and synthesizes disagreements into a structured report.

## Key Highlights

- Coordinator + specialist A2A deliberation workflow (`app/a2a/deliberation.py`) separating task routing from domain scoring.
- Multi-lens fundamental evaluation covering value quality, PEG growth, and qualitative business moat factors.
- FastAPI service & schema layer (`app/main.py`, `app/schemas.py`) with environment template (`.env.example`).

## Entrypoint & Repository Layout

- **Canonical Declaration**: [`AGENTS.md`](AGENTS.md)
- **Primary Chinese Documentation**: [`README.md`](README.md)

### Top-Level Files & Directories

- `app/`
- `.env.example`
- `.gitignore`
- `AGENTS.md`
- `buffett_agent.py`
- `LICENSE`
- `make_icon.py`
- `quant_billionaire.ico`
- `README.en.md`
- `README.md`
- `requirements.txt`
- `run.py`
- `server_keeper.py`

## Multi-Runtime Compatibility

| Runtime | Entrypoint | Notes |
|---|---|---|
| Claude Code | `AGENTS.md` | Load the root declaration and inspect local docs/scripts |
| Codex | `AGENTS.md` | Use root declaration and scripts for reproducible execution |
| Cursor | `AGENTS.md` | Reference root declaration alongside repository workflows |
| Hermes | `AGENTS.md` | Portable root declaration with explicit risk boundaries |
| OpenClaw | `AGENTS.md` | Invoked by declared catalog category and workflow stage |

## Quant Risk & Methodological Boundaries

- **Data Source**: A-share financial statements and market metadata retrieved via user-configured PandaData API credentials and LLM endpoints.
- **Assumptions**: Reported financial data is accurate as of retrieval date and classic value/growth heuristics provide informative comparative viewpoints.
- **Parameters**: API credentials, model selection, deliberation rounds, and framework scoring weights configured via environment variables and `app/config.py`.
- **Limitations**: Outputs depend on external PandaData availability and LLM reasoning quality; agent debates are analytical synthesis rather than audited financial ratings.
- **Risk Boundary**: Intended strictly for research exploration and educational comparison of investing frameworks; never treat simulated committee resolutions as trade instructions.

## Community Project Status & Disclaimer

- **Research & Education Only**: This repository is published strictly for quantitative research and education. It **does not constitute investment advice**, a solicitation, or a guarantee of future returns.
- **Community Project**: This is an independent community contribution from LiangShuYuan member **易斋** to the QuantSkills catalog (`maintainer_type: community`, `validation_level: listed`). It does not claim official QuantSkills verification or endorsement.
- **Third-Party Data**: Any external data accessed via PandaData or public sources remains subject to the respective provider's terms of use.

## License

This repository is licensed under the [GNU General Public License v3.0 only (GPL-3.0-only)](LICENSE).
