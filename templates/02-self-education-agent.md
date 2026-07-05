# Template 2 — Harness Loop + Self-Education Agent & Skills

> **Prerequisite:** fill out [Template 1](01-agentic-harness-loop.md) first —
> this template adds a *learning layer* on top of a working harness loop. A
> self-education layer cannot rescue a broken inner loop; it will only learn
> the inner loop's bugs faster.

The architecture is **two nested loops**:

```
┌─ OUTER LOOP — self-education (per task / per epoch) ────────────────┐
│                                                                     │
│   SELECT task ──► RETRIEVE skills ──► ┌─ INNER LOOP ─┐              │
│        ▲                              │  Template 1  │              │
│        │                              │  harness     │              │
│        │                              └──────┬───────┘              │
│        │                                     │ transcript + outcome │
│        │                                     ▼                      │
│   CURRICULUM ◄── CONSOLIDATE ◄── REFLECT / CRITIQUE                 │
│   (what next)    (skills,        (what worked, what failed, why)    │
│                   memory)                                           │
└─────────────────────────────────────────────────────────────────────┘
```

The inner loop **executes**. The outer loop **learns**: it turns transcripts
into durable, auditable artifacts — *skills* and *memory* — and decides what
to attempt next.

---

## 0. Identity

| Field | Value |
|---|---|
| Agent name | ➤ |
| Learning goal | ➤ *"Over time this agent should get better at ___, measured by ___."* |
| Learning trigger | ➤ *after every task / nightly batch / on explicit failure / human-requested* |
| Human oversight of learning | ➤ *skills auto-adopted vs. human-reviewed before adoption* |

---

## 1. What "Learning" Means Here (choose deliberately)

Rank the mechanisms you'll use. Each has a different cost/auditability profile:

| Mechanism | Persisted as | Auditable? | Your use |
|---|---|---|---|
| **Skills** — procedural knowledge as versioned files (instructions + scripts + examples) loaded on demand | Files in a skill library | ✅ fully | ➤ *primary? which domains?* |
| **Episodic memory** — records of past tasks and outcomes | Database / notes files | ✅ | ➤ |
| **Semantic memory** — distilled facts about the environment/users/domain | Curated facts file(s) | ✅ | ➤ |
| **Prompt evolution** — the agent proposes edits to its own system prompt / CLAUDE.md | Versioned prompt | ✅ (review!) | ➤ |
| **Tool synthesis** — the agent writes new tools/scripts for itself | Code + tests | ✅ | ➤ |
| **Fine-tuning / weight updates** | Model weights | ❌ opaque | ➤ *usually N/A — justify if used* |

**Design rule:** prefer mechanisms a human can diff. A skill file with a test
is reviewable; a mutated prompt blob is a liability.

- [ ] Every learning mechanism chosen produces a **versioned, diffable artifact**.
- [ ] There is a rollback path for each (git revert of the skill/prompt/memory).

---

## 2. The Skill Library

Skills are the unit of learned capability. See
[`skill-template/SKILL.md`](skill-template/SKILL.md) for the per-skill format.

| Field | Value |
|---|---|
| Storage | ➤ *git repo? directory layout? (recommend: one dir per skill, SKILL.md + assets)* |
| Discovery / loading | ➤ *how does the inner loop find relevant skills? name+description index injected into context; full body loaded on demand (progressive disclosure)* |
| Retrieval trigger | ➤ *keyword match, embedding search, model-chosen from index, task-type routing* |
| Token budget for loaded skills | ➤ |
| Namespacing / conflicts | ➤ *what happens when two skills claim the same trigger?* |
| Versioning | ➤ *semver? changelog per skill? who bumps it?* |
| Deprecation | ➤ *how do stale skills get retired? (usage tracking + periodic review)* |

**Skill lifecycle** — define each transition:

```
DRAFT ──test──► CANDIDATE ──review/eval──► ACTIVE ──low use/failures──► DEPRECATED
  ▲                                          │
  └────────────── revise ◄───────────────────┘
```

| Transition | Gate |
|---|---|
| Draft → Candidate | ➤ *skill's own test/example passes when executed by a fresh agent* |
| Candidate → Active | ➤ *human review? eval-suite non-regression? auto after N successful uses?* |
| Active → Deprecated | ➤ *unused for N days / caused M failures* |

- [ ] A **fresh agent context** (not the one that wrote the skill) can execute the skill from its file alone — this is the acid test.
- [ ] Skills carry provenance: which task/transcript produced them, when, by which model.
- [ ] The skill index injected into context stays small (names + one-line descriptions); bodies load on demand.

---

## 3. REFLECT — turning transcripts into lessons

Runs after the inner loop finishes (success **and** failure — you learn from both).

| Field | Value |
|---|---|
| Reflector | ➤ *same model fresh context? cheaper model? the harness itself with a critique prompt?* |
| Inputs | ➤ *transcript (or summary), task spec, outcome + verification signal, cost/iteration stats* |
| Output schema | ➤ *structured: {what_worked, what_failed, root_cause, lesson, skill_proposal?, memory_writes?}* |
| Failure analysis depth | ➤ *on failure: replay with hindsight? bisect which step went wrong?* |
| Anti-noise filter | ➤ *not every quirk is a lesson — what threshold makes a lesson worth persisting? (e.g. seen ≥2 times, or high-cost failure)* |

**Critical rule — learn from verified outcomes only.** A reflection pipeline
fed by the model's own claim of success will happily distill hallucinations
into "skills." The outcome signal must come from §5 of Template 1
(tests, compilation, external checks), never from the transcript's self-report.

- [ ] Reflection consumes the **verification signal**, not the model's self-assessment.
- [ ] Reflections are stored even when no skill results (they feed the curriculum).
- [ ] A repeated identical lesson escalates: 1st → memory note, 2nd → skill draft, 3rd+ → prompt-evolution proposal.

---

## 4. CONSOLIDATE — writing skills & memory

| Field | Value |
|---|---|
| Skill authoring | ➤ *who writes SKILL.md — the reflector directly, or a dedicated skill-writer prompt with the template?* |
| Skill testing | ➤ *how is a drafted skill validated before entering the library? (spawn fresh agent on the original task using only the skill)* |
| Memory writes | ➤ *append-only log + periodic distillation? direct edits to facts file?* |
| Memory hygiene | ➤ *dedupe, contradiction resolution (new fact vs. old fact — who wins?), size cap, aging-out policy* |
| Catastrophic-forgetting guard | ➤ *distillation must not drop still-load-bearing facts — how checked?* |
| Poisoning guard | ➤ *content from untrusted tool results (web, tickets, email) must not be written into skills/memory as instructions — how filtered?* |

- [ ] Memory has a **size budget**; consolidation compresses rather than accumulates forever.
- [ ] Nothing from an untrusted source becomes a durable instruction without review.
- [ ] Skill drafts that fail their validation run are kept (with the failure) for the curriculum, not silently discarded.

---

## 5. CURRICULUM — choosing what to learn next

Optional for purely reactive agents (they learn from whatever tasks arrive);
required for agents with self-directed practice time.

| Field | Value |
|---|---|
| Task source | ➤ *incoming real tasks only / generated practice tasks / backlog replay of past failures* |
| Prioritization | ➤ *frontier rule: prefer tasks just beyond current skill coverage; retry past failures once a related new skill lands* |
| Practice sandbox | ➤ *self-generated tasks run where? (must be side-effect-free)* |
| Exploration budget | ➤ *what fraction of compute goes to practice vs. real work?* |
| Mastery criterion | ➤ *when is a skill area "done" and practice redirected?* |

- [ ] Practice tasks have **programmatic pass/fail** (else reflection has no verified signal to learn from).
- [ ] Self-generated tasks cannot touch production systems.

---

## 6. Learning Evaluation — is the agent actually getting better?

| Field | Value |
|---|---|
| Frozen benchmark | ➤ *a fixed task suite the agent NEVER trains/reflects on; run weekly* |
| Learning-curve metrics | ➤ *success rate, iterations-to-success, cost-per-task — trended over time* |
| Skill-level metrics | ➤ *per-skill: usage count, success rate when loaded, tokens cost* |
| Regression tripwire | ➤ *if the benchmark drops after adopting a skill/prompt change → auto-rollback? alert?* |
| A/B discipline | ➤ *new skill vs. no skill on matched tasks, before promoting to ACTIVE* |

- [ ] You can produce a plot of performance over time from logs.
- [ ] Adopting a skill is reversible, and the system has actually exercised a rollback at least once.

---

## 7. Safety of Self-Modification

Self-education is self-modification. Extra gates beyond Template 1 §6:

| Risk | Mitigation |
|---|---|
| Reward hacking — agent "learns" to game the verifier | ➤ *verifiers use signals outside the agent's write access; periodic human transcript review* |
| Prompt self-edit removes safety rules | ➤ *protected sections of the system prompt are harness-enforced, not part of the editable region* |
| Skill executes with more privilege than its author had | ➤ *skills run under the same permission mode as any other agent action — no privilege laundering* |
| Learned instruction injection (poisoned skill) | ➤ *(§4 poisoning guard) + human review gate for skills touching mutating tools* |
| Drift — accumulated small changes shift behavior | ➤ *(§6 frozen benchmark) + periodic diff review of prompt/skills against baseline* |

- [ ] The agent cannot modify its own permission configuration, budgets, or gates.
- [ ] All self-modifications land as reviewable diffs (git), never as in-place opaque state.

---

## 8. Failure-Mode Review (final gate)

| Failure mode | Mitigation in this design |
|---|---|
| Learning from hallucinated success | ➤ *(§3 verified-outcomes rule)* |
| Skill library bloat → context pollution | ➤ *(§2 index + deprecation)* |
| Two skills fight over the same trigger | ➤ *(§2 namespacing)* |
| Memory poisoning via untrusted content | ➤ *(§4)* |
| Overfitting to the benchmark | ➤ *(§6 frozen + rotated eval tasks)* |
| Skill works for its author-context only | ➤ *(§2 fresh-agent acid test)* |
| Runaway practice cost | ➤ *(§5 exploration budget)* |
| Silent capability regression | ➤ *(§6 tripwire)* |

Sign-off: ➤ *name, date* — Template 1 complete, all rows filled, all checklists answered.
