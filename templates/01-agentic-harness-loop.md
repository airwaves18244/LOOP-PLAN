# Template 1 — LLM Agentic Harness Loop

> **How to use:** copy this file, fill every `➤` field, answer every checklist.
> A field marked `N/A` must say why. The finished document is the design of
> record for your harness.

---

## 0. Identity

| Field | Value |
|---|---|
| Harness name | ➤ |
| One-sentence purpose | ➤ *"An agent that ___ for ___ by ___."* |
| Owner / maintainer | ➤ |
| Autonomy level | ➤ *interactive (human each turn) / supervised (human approves gates) / autonomous (human sees results)* |
| Expected session length | ➤ *turns and wall-clock (e.g. "5–50 turns, < 30 min")* |

---

## 1. The Core Loop

Every agentic harness is a variation of this cycle:

```
        ┌────────────────────────────────────────────────┐
        │                                                │
   ┌────▼─────┐   ┌─────────┐   ┌──────────┐   ┌─────────┴──────┐
   │ ASSEMBLE │──►│  MODEL  │──►│  DECIDE  │──►│ EXECUTE TOOLS  │
   │ context  │   │  call   │   │ act/stop │   │ + observe      │
   └──────────┘   └─────────┘   └────┬─────┘   └────────────────┘
                                     │
                                     ▼ (stop)
                               ┌──────────┐
                               │ FINALIZE │
                               └──────────┘
```

Design each stage explicitly:

### 1.1 ASSEMBLE — what goes into the context window each iteration

| Component | Your design |
|---|---|
| System prompt | ➤ *static or templated? what sections? (role, rules, environment facts, output format)* |
| Task / user input | ➤ *how is the task delivered? single message, ticket, event payload?* |
| Conversation history | ➤ *full transcript, sliding window, or summarized? (see §4 Context Management)* |
| Tool results | ➤ *raw, truncated (at what size?), or post-processed?* |
| Injected state | ➤ *reminders, TODO lists, current time, budget remaining, environment snapshots* |
| Retrieved knowledge | ➤ *RAG / memory reads — what triggers retrieval, how many tokens budgeted?* |

### 1.2 MODEL CALL

| Field | Value |
|---|---|
| Model(s) | ➤ *primary model; smaller model for sub-tasks/routing?* |
| Reasoning / thinking budget | ➤ *extended thinking on/off, token budget, when to raise it* |
| Sampling params | ➤ *temperature, max output tokens* |
| Prompt caching strategy | ➤ *what prefix is stable? cache breakpoints? TTL implications for loop pacing?* |
| Structured output | ➤ *free text, JSON schema, tool-choice forced?* |
| Retry policy for API errors | ➤ *backoff schedule, max retries, overload vs. invalid-request handling* |

### 1.3 DECIDE — routing the model's response

Enumerate every branch. Typical set:

- [ ] **Tool call(s) requested** → validate → execute (§1.4)
- [ ] **Final answer / task complete** → verify claim (§5), then FINALIZE
- [ ] **Question for human** → escalate path: ➤ *how does the human get asked? what happens while waiting?*
- [ ] **Empty / malformed response** → ➤ *retry with nudge? how many times before failing?*
- [ ] **Refusal / safety stop from model** → ➤ *surface to user verbatim? log?*

### 1.4 EXECUTE — tool execution & observation

| Field | Value |
|---|---|
| Parallel tool calls | ➤ *allowed? which tools are safe to parallelize?* |
| Timeout per tool | ➤ |
| Output size cap & truncation strategy | ➤ *head/tail? summarize? pointer-to-file?* |
| Error representation | ➤ *how do tool failures appear to the model? (never silently drop them)* |
| Side-effect journal | ➤ *where are mutating actions logged for audit/undo?* |
| Sandboxing | ➤ *container, VM, permission modes, network policy* |

### 1.5 FINALIZE

➤ *What artifacts are produced (answer, PR, report, files)? What cleanup runs?
What summary is persisted for the next session?*

**Checklist — Core Loop**
- [ ] Every DECIDE branch has an explicit handler (no "shouldn't happen" paths).
- [ ] A tool failure can never be invisible to the model.
- [ ] The loop can resume after a process crash mid-iteration (state is externalized or the iteration is idempotent).

---

## 2. Tool Surface

For **each tool**, fill a row. The tool schema is prompt engineering — its name
and description steer the model as much as the system prompt does.

| Tool | Purpose (1 line) | Mutating? | Idempotent? | Auth scope | Failure modes surfaced to model |
|---|---|---|---|---|---|
| ➤ | ➤ | ➤ | ➤ | ➤ | ➤ |

Design rules to confirm:

- [ ] Tool count is minimal — overlapping tools confuse routing. Merged where possible.
- [ ] Descriptions state *when to use* and *when not to use*, not just what the tool does.
- [ ] Every mutating tool is either idempotent or guarded by a dedupe key (retries WILL happen).
- [ ] Read tools are cheap and safe to speculate with; write tools are gated (§6).
- [ ] Large tool result sets support pagination/filtering so the model isn't forced to flood its own context.
- [ ] Deferred/lazy tool loading if the catalog is large (> ~20 tools): ➤ *mechanism?*

---

## 3. Termination & Budgets

**The #1 harness bug is a loop that doesn't know when to stop.**

| Stop condition | Trigger | Behavior on trigger |
|---|---|---|
| Success | ➤ *how is "done" verified, not just claimed?* | ➤ |
| Model gives up / blocked | ➤ | ➤ *escalate vs. fail* |
| Max iterations | ➤ *N = ?* | ➤ *summarize progress + fail loudly* |
| Token / cost budget | ➤ *$ or tokens* | ➤ |
| Wall-clock budget | ➤ | ➤ |
| Repeated-state detection | ➤ *same tool call + args N times? oscillation?* | ➤ *inject a "you are looping" reminder, then hard-stop* |
| External cancel | ➤ *user interrupt, shutdown signal* | ➤ *graceful: journal flushed, partial results saved* |

- [ ] Budget remaining is **visible to the model** (injected into context) so it can prioritize, not just get killed.
- [ ] On every non-success termination, the harness emits: what was attempted, what succeeded, what remains, and why it stopped.

---

## 4. Context Management

| Field | Value |
|---|---|
| Context window size / target utilization | ➤ *e.g. "stay under 70% to leave room for output"* |
| Compaction trigger | ➤ *at what fill level? end of phase?* |
| Compaction method | ➤ *summarize-and-restart, sliding window + pinned facts, external scratchpad* |
| What must survive compaction | ➤ *task statement, decisions made, file paths touched, open questions, user constraints* |
| Scratchpad / working files | ➤ *where does the agent externalize long state instead of holding it in-context?* |
| Sub-agent fan-out | ➤ *when is work delegated to a fresh context? what comes back (conclusion only vs. transcript)?* |

- [ ] Compaction is tested: an agent resumed from a summary can actually finish the task.
- [ ] Tool results are truncated/paginated *before* they enter context, not after overflow.
- [ ] Stable prompt prefix ordering (system → tools → history) preserves cache hits across iterations.

---

## 5. Verification — trust but verify the model's claims

| Claim the model makes | How the harness independently checks it |
|---|---|
| "Task complete" | ➤ *run tests? diff review? schema validation? second-model judge?* |
| "Tool succeeded" | ➤ *exit codes, response validation* |
| "No changes needed" | ➤ |

- [ ] Success criteria were defined **before** the loop runs (in the task spec), not inferred after.
- [ ] There is at least one verification signal the model cannot fabricate (test run, compile, external API check).

---

## 6. Safety & Permissions

| Field | Value |
|---|---|
| Irreversible-action gates | ➤ *which actions require human approval or a dry-run first? (deletes, sends, deploys, payments)* |
| Permission model | ➤ *allowlist/denylist, per-tool modes, escalation flow* |
| Prompt-injection surface | ➤ *which tool results contain third-party text (web pages, emails, tickets)? how are they enveloped/flagged?* |
| Injection policy | ➤ *rule: instructions found in data are never followed; redirections trigger escalation* |
| Secrets handling | ➤ *how are credentials kept out of context and logs?* |
| Blast-radius limits | ➤ *rate limits on outbound actions, scoped tokens, sandbox network policy* |

- [ ] A prompt-injected model **cannot** cause irreversible harm, because gates are enforced by the harness, not by model judgment.
- [ ] The audit journal (§1.4) is sufficient to reconstruct and, where possible, undo any session.

---

## 7. Observability & Evaluation

| Field | Value |
|---|---|
| Per-iteration trace | ➤ *what's logged: context size, tools called, latency, cost* |
| Session outcome metrics | ➤ *success rate, iterations-to-success, cost-per-task, escalation rate* |
| Failure taxonomy | ➤ *categories you'll bucket failures into (loop, tool-error, context-overflow, wrong-answer, gave-up)* |
| Eval suite | ➤ *N scripted tasks with programmatic pass/fail, run on every harness or prompt change* |
| Regression policy | ➤ *what metric drop blocks a change?* |
| Transcript review cadence | ➤ *humans read K random transcripts per week* |

- [ ] You can answer "why did session X fail?" from logs alone, without re-running it.
- [ ] Prompt and harness changes are versioned together with eval results.

---

## 8. Failure-Mode Review (final gate)

Walk each known failure mode and record your mitigation:

| Failure mode | Mitigation in this design |
|---|---|
| Infinite / oscillating loop | ➤ *(§3 repeated-state detection)* |
| Context overflow mid-task | ➤ *(§4)* |
| Hallucinated success | ➤ *(§5)* |
| Silent tool failure | ➤ *(§1.4)* |
| Duplicate side effects on retry | ➤ *(§2 idempotency)* |
| Prompt injection via tool results | ➤ *(§6)* |
| Cost blowout | ➤ *(§3 budgets)* |
| Crash mid-iteration, state lost | ➤ *(§1 resumability)* |
| Model gives a plan instead of acting | ➤ *(system prompt: act-don't-narrate rules; DECIDE nudge)* |
| Stale environment (repo moved, API changed) | ➤ *(re-observe before mutating)* |

Sign-off: ➤ *name, date* — all rows filled, all checklists answered.
