# Reference Pseudocode — Harness Loop & Self-Education Outer Loop

Language-agnostic pseudocode for the two loops in the templates, with the
invariants each stage must hold. Use it as the skeleton for implementation;
the templates decide what each `➤` policy actually is.

---

## 1. Inner loop — the agentic harness (Template 1)

```python
def run_session(task, config) -> Outcome:
    state = SessionState(
        task=task,
        history=[],                 # model-visible transcript
        journal=Journal(),          # append-only side-effect log (crash-safe)
        budget=Budget(config),      # tokens, cost, wall-clock, iterations
    )

    while True:
        # ---- TERMINATION (checked FIRST, so a budget can never be overrun) ----
        if (reason := state.budget.exceeded()) is not None:
            return finalize(state, status=FAILED_BUDGET, reason=reason)
        if state.loop_detector.stuck(state.history):
            if not state.loop_detector.already_warned:
                state.inject_reminder("You appear to be repeating actions without progress. "
                                      "Change approach or report what is blocking you.")
            else:
                return finalize(state, status=FAILED_STUCK)

        # ---- ASSEMBLE ----
        context = assemble(
            system=config.system_prompt,          # stable prefix → cache hit
            tools=config.tool_schemas,            # stable → cache hit
            history=compact_if_needed(state),     # §4: compaction BEFORE overflow
            injected=[state.budget.remaining_note(), state.todo_note(), now()],
        )
        assert context.tokens < config.window * config.target_fill   # e.g. 0.7

        # ---- MODEL CALL (API-level retries only; never resample silently) ----
        response = call_model_with_backoff(context, config)
        state.history.append(response)
        state.budget.charge(response.usage)

        # ---- DECIDE ----
        match classify(response):
            case ToolCalls(calls):
                results = execute_tools(calls, state, config)   # see below
                state.history.extend(results)
                continue

            case FinalAnswer(answer):
                verdict = verify(answer, task, config)          # §5: independent check
                if verdict.ok:
                    return finalize(state, status=SUCCESS, answer=answer,
                                    evidence=verdict.evidence)
                state.inject_reminder(f"Completion check failed: {verdict.why}. Continue.")
                continue

            case NeedsHuman(question):
                return finalize(state, status=ESCALATED, question=question)

            case Malformed():
                if state.nudges_used >= config.max_nudges:
                    return finalize(state, status=FAILED_MALFORMED)
                state.inject_reminder("Respond with a tool call or a final answer.")
                continue


def execute_tools(calls, state, config) -> list[ToolResult]:
    validated = [validate_against_schema(c) for c in calls]     # reject, don't guess
    results = []
    for call in parallelize_safe_subset(validated, config):
        gate = config.gates.check(call)                          # §6: harness-enforced
        if gate.blocked:
            results.append(ToolResult.denied(call, gate.reason)) # model SEES the denial
            continue
        if call.tool.mutating:
            state.journal.record_intent(call)                    # journal BEFORE effect
        try:
            out = call.tool.run(call.args, timeout=config.tool_timeout)
            out = truncate_for_context(out, config.max_result_tokens)  # BEFORE context
            if contains_untrusted_text(out):
                out = envelope_untrusted(out)                    # §6 injection marking
            results.append(ToolResult.ok(call, out))
        except Exception as e:
            results.append(ToolResult.error(call, str(e)))       # NEVER swallowed
        finally:
            if call.tool.mutating:
                state.journal.record_outcome(call, results[-1])
    return results
```

### Inner-loop invariants

| # | Invariant | Violated → symptom |
|---|---|---|
| I1 | Termination checks run before every model call | budget overruns, runaway cost |
| I2 | Every tool error becomes a model-visible result | agent reasons on false success |
| I3 | Mutating calls journaled before execution | unauditable / un-undoable sessions |
| I4 | Truncation happens before context insertion | context overflow crashes mid-task |
| I5 | Gates enforced in harness code, not prompt text | prompt injection → irreversible harm |
| I6 | "Done" requires `verify()`, not the model's claim | hallucinated success shipped |
| I7 | Stable prefix ordering across iterations | cache misses, 10× cost |
| I8 | Journal + task spec suffice to resume after crash | lost work, duplicate side effects |

---

## 2. Outer loop — self-education (Template 2)

```python
def learning_epoch(agent, library: SkillLibrary, memory: Memory, config):
    task = curriculum_select(agent.backlog, library, config)     # §5: frontier rule

    # ---- RETRIEVE: index in context, bodies on demand ----
    skill_index = library.index()                                # names + 1-liners only
    relevant = retrieve(skill_index, task, budget=config.skill_token_budget)

    # ---- EXECUTE: the inner loop, unchanged ----
    outcome = run_session(task, config.with_skills(relevant).with_memory(memory.facts()))
    library.record_usage(relevant, outcome)                      # per-skill stats (§6)

    # ---- REFLECT: fresh context, verified signal only ----
    reflection = reflect(
        model=config.reflector_model,
        inputs=dict(
            task=task,
            transcript=summarize(outcome.transcript),
            verified_outcome=outcome.verdict,        # NEVER the model's self-report
            stats=outcome.stats,
        ),
        schema=ReflectionSchema,   # what_worked / what_failed / root_cause / lesson / proposals
    )
    memory.append_episode(task, outcome, reflection)

    # ---- CONSOLIDATE: escalation ladder for repeated lessons ----
    for lesson in reflection.lessons:
        if is_untrusted_instruction(lesson):
            quarantine(lesson); continue                         # §4 poisoning guard
        match memory.times_seen(lesson):
            case 1: memory.note(lesson)
            case 2: draft = author_skill(lesson, template=SKILL_TEMPLATE)
                    validate_skill(draft, library, config)       # see below
            case _: propose_prompt_edit(lesson, review=REQUIRED) # human gate

    memory.distill_if_over_budget()                              # compress, don't grow

    # ---- EVALUATE: frozen benchmark, tripwire, rollback ----
    if config.benchmark_due():
        score = run_frozen_benchmark(agent, library)             # never reflected on
        if score < baseline - config.tripwire:
            library.rollback_recent(); alert_owner()


def validate_skill(draft, library, config):
    """The acid test: a FRESH agent, given only the skill, must succeed."""
    fresh_outcome = run_session(draft.provenance.source_task,
                                config.with_skills([draft]).fresh_context())
    if fresh_outcome.verdict.ok:
        library.add(draft, status=CANDIDATE)
        if draft.permissions.mutating and config.review_required:
            request_human_review(draft)                          # gate to ACTIVE
        else:
            library.promote_after(draft, successful_uses=config.auto_promote_n)
    else:
        library.keep_failed_draft(draft, fresh_outcome)          # feeds curriculum
```

### Outer-loop invariants

| # | Invariant | Violated → symptom |
|---|---|---|
| O1 | Reflection consumes only verified outcomes | agent distills hallucinations into skills |
| O2 | Skill validation uses a fresh context | skills that only work for their author |
| O3 | Untrusted content never becomes durable instructions | memory/skill poisoning |
| O4 | Memory has a size budget with distillation | context pollution, retrieval noise |
| O5 | Frozen benchmark never enters training/reflection | overfitting, invisible regression |
| O6 | Mutating skills require review before ACTIVE | privilege laundering via "learning" |
| O7 | Every adopted artifact is a revertible git diff | unrollbackable drift |
| O8 | Agent cannot edit its own gates/budgets/permissions | self-modification escapes oversight |

---

## 3. Minimal wiring checklist

To stand up a first implementation:

1. Inner loop with tools, budgets, and `verify()` — Template 1 §§1–5.
2. Journal + gates — Template 1 §§1.4, 6.
3. Skill library as a git directory of `SKILL.md` files + an index generator — Template 2 §2.
4. Reflector prompt with structured output — Template 2 §3.
5. `validate_skill` fresh-agent runner — Template 2 §4.
6. Frozen benchmark of ~10 tasks with programmatic pass/fail — Template 2 §6.

Everything else in the templates hardens this skeleton.
