---
name: skill-name-in-kebab-case
description: >
  One or two sentences: what this skill does AND when to use it. This line is
  what appears in the skill index the agent sees — it is the retrieval surface,
  so include the trigger words a model would match on. State when NOT to use
  it if there's a commonly-confused neighbor skill.
version: 0.1.0
status: draft            # draft | candidate | active | deprecated
provenance:
  created_by: ➤          # model/agent id or human
  source_task: ➤         # task/transcript id this skill was distilled from
  created_at: ➤          # ISO date
  verified_by: ➤         # what verification signal proved the procedure works
permissions:
  tools_required: []     # tools this skill needs (e.g. Bash, Write)
  mutating: false        # does following this skill cause side effects?
  review_required: false # true if mutating — human must review before ACTIVE
---

# <Skill Name>

## When to use

➤ Concrete trigger conditions. Bullet list of situations, error messages,
task types. If retrieval is keyword-based, these ARE the keywords.

## When NOT to use

➤ Boundary conditions and the neighbor skill or default behavior to use
instead. (Prevents over-triggering — the most common skill-library disease.)

## Prerequisites

➤ Environment assumptions: tools installed, credentials available, files
present. The skill must FAIL FAST with a clear message if these don't hold,
not degrade silently.

## Procedure

➤ Numbered steps. Each step states:
1. **Do X** — the action, exact commands/code where possible.
   - *Expect:* what success looks like at this step.
   - *If instead you see Y:* the known failure and its fix.
2. …

Keep steps executable by a fresh agent with no memory of this skill's
creation. No "as before", no references to the authoring session.

## Worked example

➤ One real input → the exact steps applied → the verified output.
Copied from the source task where possible.

## Verification

➤ How the agent confirms the skill worked THIS time (command to run,
expected output, invariant to check). A skill without a verification step
teaches confident failure.

## Known limitations

➤ Cases where this procedure is known to break; link follow-up skill drafts
or open questions.

## Changelog

- 0.1.0 (➤ date): distilled from ➤ task. Initial draft.
