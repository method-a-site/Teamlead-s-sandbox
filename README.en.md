# TeamLead's Sandbox

**TeamLead's Sandbox** is an open-source collection of real-world management cases for practicing IT team lead skills.

[Русская версия](./README.md)

You can use the repository on your own (in Obsidian or any Markdown editor) or together with an **AI agent** (Claude Code, Cursor, Codex, Gemini CLI, etc.) that acts as a mentor and a roleplay partner.

## How to start practicing with an AI agent

1. **Clone or download the repository:**
   ```bash
   git clone <REPOSITORY_URL>
   cd "TeamLead's Sandbox"
   ```
2. **Open the folder in your AI tool** (Claude Code, Cursor, Codex, etc.). The agent will automatically read [`AGENTS.md`](./AGENTS.md) and [`CLAUDE.md`](./CLAUDE.md).
3. **Write to the agent in English**, for example:
   - *"Help me pick a case on delegation"*
   - *"Let's go through Case 01 in mentor mode, and then rehearse the conversation in a roleplay"*

   The agent detects your language and uses the English cases from [`cases/en/`](./cases/en/).
4. **Save your work** — the agent will write your drafts, debriefs, and reflections to the [`solutions/`](./solutions/) folder.

## What's inside

- [`cases/en/`](./cases/en/) — 11 cases for team leads in English. Cases 01–10 are for new managers (`0–6 months` of management experience, `base` level); Case 11 opens the `working` level.
- [`cases/ru/`](./cases/ru/) — the same cases in Russian.
- [`competency-matrix.en.md`](./competency-matrix.en.md) — a model of management roles and competencies with behavioral indicators.
- [`AGENTS.md`](./AGENTS.md) and [`CLAUDE.md`](./CLAUDE.md) — ready-made instructions for the AI agent (mentor mode + roleplay mode, no-spoilers rule). The instructions are written in Russian, but the agent works with you in English.
- [`solutions/`](./solutions/) — your personal space for conversation drafts, agreements, and reflections.

## Case catalog (`cases/en`)

| # | Case | Role | Competencies |
| --- | --- | --- | --- |
| 00 | [How TeamLead's Sandbox works](./cases/en/00%20—%20How%20TeamLead%27s%20Sandbox%20works.md) | — | Introduction and format |
| 01 | [A performance dip ahead of the review](./cases/en/01%20—%20Case%2001.%20A%20performance%20dip%20ahead%20of%20the%20review/) | Team lead | Feedback, Difficult conversations |
| 02 | [A peer yesterday, a manager today](./cases/en/02%20—%20Case%2002.%20A%20peer%20yesterday%2C%20a%20manager%20today/) | Team lead | Feedback, Difficult conversations, Influence without authority |
| 03 | [An urgent release and a stuck junior](./cases/en/03%20—%20Case%2003.%20An%20urgent%20release%20and%20a%20stuck%20junior/) | Team lead | Operational management, Delegation, People management |
| 04 | [A strong senior ignores team agreements](./cases/en/04%20—%20Case%2004.%20A%20strong%20senior%20ignores%20team%20agreements/) | Team lead | Difficult conversations, Feedback, Influence without authority |
| 05 | [Tech debt vs. the deadline](./cases/en/05%20—%20Case%2005.%20Tech%20debt%20vs.%20the%20deadline/) | Team lead | Cross-functional collaboration, Operational management, Influence without authority |
| 06 | [The product manager changes priorities mid-sprint](./cases/en/06%20—%20Case%2006.%20The%20product%20manager%20changes%20priorities%20mid-sprint/) | Team lead | Cross-functional collaboration, Operational management, Difficult conversations |
| 07 | [A junior who can't grow without constant help](./cases/en/07%20—%20Case%2007.%20A%20junior%20who%20can%27t%20grow%20without%20constant%20help/) | Team lead | People management, Delegation, Feedback |
| 08 | [An overloaded tech lead loses focus](./cases/en/08%20—%20Case%2008.%20An%20overloaded%20tech%20lead%20loses%20focus/) | Team lead | Operational management, Delegation |
| 09 | [Nothing changed after the training](./cases/en/09%20—%20Case%2009.%20Nothing%20changed%20after%20the%20training/) | Head of department | People management, Feedback, Operational management |
| 10 | [It's faster to do it myself](./cases/en/10%20—%20Case%2010.%20It%27s%20faster%20to%20do%20it%20myself/) | Team lead | Delegation, People management |
| 11 | [The AI agent broke prod, and the senior says it's not his problem](./cases/en/11%20—%20Case%2011.%20The%20AI%20agent%20broke%20prod%2C%20and%20the%20senior%20says%20it%27s%20not%20his%20problem/) | Team lead | Hybrid team management (AI agents), Operational management, Difficult conversations |

## Structure of a case

Each case folder contains 5 files:
1. `01 — Case XX. ...md` — the situation, the dilemma, and an open question.
2. `02 — Case XX. Strategy check.md` — 4 realistic courses of action (no spoilers).
3. `03 — Case XX. Strategy debrief.md` — the debrief, a management tool, and a drafting task.
4. `04 — What to do next.md` — a step into real work and a reflection form.
5. `agent-key.md` — the answer key, assessment criteria, and a roleplay scenario for the AI agent.

## Feedback and contributing

- **Comments, ideas, and notes on the cases:** leave them in **GitHub Issues** (the *Фидбэк по кейсу* / case feedback template) or in **GitHub Discussions** for this repository. English is welcome.
- **Personal management stories and ideas for new cases:** send a direct message on Telegram: [@sabelnikova_ai](https://t.me/sabelnikova_ai) (you can stay anonymous — we will carefully remove any identifying details).
- More on pull requests and case templates (in Russian): [`CONTRIBUTING.md`](./CONTRIBUTING.md).
