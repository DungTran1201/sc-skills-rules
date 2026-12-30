# AGENTS.md — SC Skills & Rules

Workspace root instructions for AI agents operating in `sc-skills-rules`, a centralized customization hub for Scenario (SC) generation and validation agents.

---

## 1. Repository Purpose

This repository defines the `.agents` framework, routing rules, and domain skills used by Scenario Agents—starting with Teleop paired-data scenario drafting and verification for **OpenArm / OpenYam (Paired-data 3.0)**.

---

## 2. `.agents` Framework Structure

```text
.agents/
├── skills/                         # On-demand modular agent skills (SKILL.md + optional assets)
│   └── sc-teleop-scenario-builder/
│       └── SKILL.md                # Teleop Paired-data 3.0 Bundle drafter & checker
├── rules/                          # Workspace & domain rules (scaffolded; no rules added yet)
├── agents/                         # Specialized agent profiles (scaffolded; no agents added yet)
└── tools/                          # Shared helper scripts & tools (scaffolded; no tools added yet)
```

> **Current Status:** Only `.agents/skills/sc-teleop-scenario-builder/SKILL.md` is active. The `rules/`, `agents/`, and `tools/` directories are intentionally scaffolded as empty placeholders for upcoming modules.

---

## 3. Skill Map

Use this map to route user requests to the appropriate skill via progressive disclosure. Load a skill's `SKILL.md` only when the request matches its trigger scope.

| Skill | Entrypoint | Activate When (Triggers) | Do NOT Use For (Boundaries) | Status |
|---|---|---|---|---|
| `sc-teleop-scenario-builder` | [SKILL.md](.agents/skills/sc-teleop-scenario-builder/SKILL.md) | Drafting, reviewing, or checking **Teleop paired-data Bundles** for OpenArm / OpenYam (Paired-data 3.0): start scene design, tasks with success criteria (`High-level`, `Ends when`, `Ambiguity`, `Expected steps`), `Mimic` / `Role` / `Condition` Followers, object/prop checks, and Praxis / Scenario Manager steps. | HRI templates, base scenarios, interaction scenarios, personas, spoken dialogue lines, HRI error codes, or HRI commands (`Wait for the human's command`, `Retract both arms`). | Active (`v0.3`) |

### Routing Rules

1. **Match Before Loading:** Inspect the Skill Map above first. If the user's request falls within `sc-teleop-scenario-builder`, read `.agents/skills/sc-teleop-scenario-builder/SKILL.md` in full before drafting or reviewing scenarios.
2. **Maintain Single-Branch Isolation:** Never mix Teleop Paired-data 3.0 workflows with HRI concepts or templates.
3. **Keep the Skill Map Updated:** Whenever a skill is added under `.agents/skills/<skill-name>/SKILL.md`, renamed, or retired, update the Skill Map table in this file and in `README.md`.

---

## 4. Core Operating Guidelines

- **Follow Skill Instructions Strictly:** Once a skill is loaded, obey its settled team rules, conflict-escalation protocol, formatting layout, and self-check checklist.
- **Escalate Conflicts, Never Guess Silently:** If a guide, source, or request conflicts with a documented team rule, stop the affected portion, state the conflict concisely, and ask the user how to proceed.
- **No Fabricated Identifiers or Quotas:** Never invent TaskBox, Bundle, task, SID, or object IDs, and never invent target quotas. Mark any unavoidable uncertainty with `<notsure>...</notsure>`.
- **Language Policy:** Follow each skill's output language rules (e.g., English for scenario/task instructions in `sc-teleop-scenario-builder`), while communicating with the user in the user's language.
- **Customization Hygiene:**
  - Skills belong in `.agents/skills/<kebab-case-name>/SKILL.md` with YAML frontmatter (`name`, `description`).
  - Domain rules belong in `.agents/rules/*.md`.
  - Agent profiles belong in `.agents/agents/`.
  - Supporting scripts/utilities belong in `.agents/tools/`.
  - Keep `AGENTS.md` concise so it stays well within context rule budgets.
