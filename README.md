# LOOP-PLAN — Universal Design Templates for LLM Agentic Harnesses

Fill-in-the-blank design templates for building agentic systems. Two levels:

| Template | What it designs | Use when |
|---|---|---|
| [`templates/01-agentic-harness-loop.md`](templates/01-agentic-harness-loop.md) | The core agentic harness **loop**: model ↔ tools ↔ environment, context management, termination, safety, observability | Any agent, from a one-shot coding assistant to a long-running autonomous worker |
| [`templates/02-self-education-agent.md`](templates/02-self-education-agent.md) | Everything in Template 1 **plus** a self-education layer: skill acquisition, a skill library, reflection, memory consolidation, curriculum | Agents that must improve over time — learn new skills, retain lessons across sessions, and expand their own capabilities |

Supporting material:

- [`templates/skill-template/SKILL.md`](templates/skill-template/SKILL.md) — a template for a single *skill* artifact (the unit of learned capability the self-education agent produces and consumes).
- [`reference/loop-pseudocode.md`](reference/loop-pseudocode.md) — reference pseudocode for the harness loop and the self-education outer loop, with the invariants each stage must hold.

## How to use these templates

1. **Copy** the template into your project (e.g. `design/harness.md`).
2. **Fill in** every `➤` field. Every field is there because skipping it is a known failure mode; if a field truly doesn't apply, write `N/A — <reason>` rather than deleting it.
3. **Answer the checklists** at the end of each section. Each unchecked box is a design risk you're accepting knowingly.
4. **Keep the document alive.** The filled template is your harness's design of record — update it when the loop changes.

## Design philosophy baked into the templates

- **The loop is the product.** Model quality matters, but most agent failures are harness failures: context overflow, silent tool errors, no termination criteria, no idempotency on retries.
- **Everything the model sees is part of the design.** System prompt, tool schemas, tool results, injected reminders — the templates force you to enumerate all of it.
- **Termination is a first-class feature.** Every loop needs explicit stop conditions: success, failure, budget, and human-escalation paths.
- **Learning must be legible.** In the self-education template, skills are versioned files with tests — not opaque weight updates or unstructured memory dumps — so a human can audit what the agent has taught itself.
- **Safety gates are structural, not behavioral.** Don't rely on the model choosing to be careful; put irreversible actions behind harness-enforced gates.

## Layout

```
LOOP-PLAN/
├── README.md
├── templates/
│   ├── 01-agentic-harness-loop.md      # Template 1: the harness loop
│   ├── 02-self-education-agent.md      # Template 2: loop + self-education
│   └── skill-template/
│       └── SKILL.md                    # Template for one skill artifact
└── reference/
    └── loop-pseudocode.md              # Reference pseudocode + invariants
```
