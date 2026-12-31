# Reflection Brief — Harness Engineering Capstone

**Name:*Shweta Goel*
**Date:*12/28/2026*

Replace each `→` with your answer. **Every answer cites at least one artifact from your own runs** — a run ID, file path, token count, claim outcome, or test count. Uncited answers do not pass. 3–6 sentences each unless noted. Paste short artifact snippets where they help.

**Environment**

- Model(s):
- OS / Python:
- Approx. API spend:

---

## Part 1 — Per-system

### System 1 — Agentic loop

1. **Loop control.** Quote the `stop_reason` sequence from one trace. Name the file and function that decides continue-vs-stop, and how.
    loop.py 
    if response.stop_reason == "end_turn":
            working_messages.append({"role": "assistant", "content": response.content})
            return FinalState(
                messages=working_messages,
                total_input_tokens=total_input,
                total_output_tokens=total_output,
                turn_count=turn,
                final_content=list(response.content),
            )

        if response.stop_reason == "tool_use":
            working_messages.append({"role": "assistant", "content": response.content})
            tool_results: list[dict[str, Any]] = []
            for block in response.content:
                if getattr(block, "type", None) != "tool_use":
                    continue
                result_content = tool_executor(block.name, dict(block.input))
                tool_results.append(
                    {
                        "type": "tool_result",
                        "tool_use_id": block.id,
                        "content": result_content,
                    }
                )
            working_messages.append({"role": "user", "content": tool_results})
            continue


2. **Anti-pattern.** Name one anti-pattern `test_antipatterns.py` checks for. What would break in your run if the loop used it?
    test_no_string_membership_against_text_in_loop

3. **Tool design.** Pick two tools with overlapping inputs. How do the descriptions prevent misrouting? What did a structured tool error let the agent do that a generic string would not?
   → .

4. **Your numbers.** Quote the turn count and cost for one claim. How does it differ from the README sample, and why?
   → 08

### System 2 — Context strategy

5. **The reduction.** From `budget.json`: baseline tokens, assembled tokens, reduction %. Which section dominates the assembled context, and why keep it verbatim?
    the baseline was 52,347 tokens, the assembled context was 22,696 tokens, and the reduction was 56.64%. The section that dominates the assembled context is active at 21,374 tokens.

That section should stay verbatim because it contains the live part of the conversation/case the agent is actively working from, where exact wording, recent turns, and unresolved details matter most. Compressing that too aggressively would save tokens, but it would also raise the risk of losing the precise context needed to answer correctly in the current interaction.

6. **Summarize vs preserve.** State the rule for what gets summarized vs kept byte-exact, citing your per-section token numbers.
   → 

7. **Facts block.** Compare `eval.jsonl` to `eval_control.jsonl`. Which question regressed, and what does that prove?
   Q1 and Q6

### System 3 — Claude Code config

8. **Path-scoped rules.** Quote the glob frontmatter from one rule file. Why is it better than a directory-level CLAUDE.md for cross-cutting conventions?
   paths:
  - "src/api/**/*"
  hat glob frontmatter is better than a directory-level CLAUDE.md for cross-cutting conventions because it targets files by pattern, not just by where a file happens to live. In a monorepo, that means the same API rule can apply consistently across matching files without forcing unrelated files in the same directory to inherit the rule, and without duplicating the guidance in multiple folder-level CLAUDE.md files.


9. **Forked skill.** Quote the `context: fork` and `allowed-tools` lines. What does running forked + read-only buy you? What breaks without it?
   context: fork
   allowed-tools:
   The skill file explicitly includes context: fork and allowed-tools:. Running it forked and read-only gives the team a safe side-analysis space: the skill can inspect deployment context and think through checks without polluting the main conversation or changing anything in the repo. Without that isolation, exploratory details would get mixed into the parent context and waste context budget, and without the read-only restriction the skill could potentially make file or environment changes that a check-only workflow is not supposed to make.

10. **Scope.** From the validator output: project-level vs user-level scope. Give one example of each from this config.
    Project-level scope is the .claude/ configuration that lives in the repo, like the project’s rule files under .claude/rules/, which are versioned with this config. User-level scope is the Claude Code user configuration the validator refers to as not versioned, meaning it lives outside the project and applies across projects for that user.

### System 4 — Orchestration

11. **Push work down.** Defects the SQL query returned vs warm-tier total. Name the indexed query. Why does the model never see the full history?
    → 

12. **Crash recovery.** The resume-vs-fresh decision and its staleness threshold (`recovery.py`). Why is a fresh start with an injected summary sometimes more reliable than resuming?
    → For System 4, the idea is that recovery.py decides whether the previous session state is still fresh enough to resume; if it is too old past the staleness threshold, the system starts a new session instead.

A fresh start with an injected summary can be more reliable than resuming because old session state may carry stale assumptions, partial progress, or broken conversational momentum from before the crash. Injecting a compact summary preserves the important facts the next shift needs, while avoiding hidden baggage from an outdated session, so recovery is more predictable and easier to bound.

13. **Small state.** Byte size of your `hot_state.json`. Why does the budget matter for a system run once per shift, indefinitely?
    965 bytes

---

## Part 2 — Synthesis

*Graded on connecting two or more systems. Cite a named file/artifact from each.*

14. **Three layers.** Point to a file/artifact for each layer and justify.
    System 1 — Agentic loop → Model: the model’s turn-level outputs in the run trace under runs/.../traces/, because that is where you can see what the model produced at each step. → Harness: the loop implementation and its run artifacts such as summary.md plus the per-turn trace, because the harness manages the stop_reason-driven control flow, tool calling, and termination behavior around the model. → Orchestration: the queue and escalation artifacts like queues/*.jsonl and escalations.jsonl, because they show the system-level routing and case-handling outcomes beyond a single model turn.

    System 2 — Context strategy → Model: eval.jsonl, because it shows how the model answered evaluation questions from the assembled context. → Harness: context.md, because that is the assembled prompt/context package the harness constructs and hands to the model. → Orchestration: budget.json (and the control comparison in eval_control.jsonl), because these artifacts show the higher-level policy for compression, token budgeting, and evaluation of whether the strategy works.

System 3 — Claude Code config → Model: the skill artifact with context: fork, because it defines how Claude should operate in an isolated model context for that task. → Harness: the .claude/ configuration itself — especially rule files, commands, and skills — because this layer shapes how Claude behaves on repo tasks without changing the underlying model. → Orchestration: the validator OK output, because it verifies that the whole configuration works together as an enforceable system rather than just a set of isolated instructions.

System 4 — Multi-shift quality monitoring → Model: fixtures/recorded_responses/shift_C_2026-04-30.json, because it contains the model response used during the shift run. → Harness: data/shift_scratchpad.jsonl, because it holds the bounded working memory used during investigations and forked analysis. → Orchestration: data/hot_state.json plus the warm-tier database data/warm.sqlite, because together they show the tiered state design, cross-shift continuity, and crash-recovery structure.

15. **Deterministic vs prompt.** Cite one behavior guaranteed in code (terminal tool, read-only allowlist, atomic write, byte budget) and one guided by prompt. When is each right?
    → For System 4, a deterministic behavior guaranteed in code is the hot-state size limit on data/hot_state.json: the system keeps that state bounded and testable so cross-shift memory stays small and predictable. A prompt-guided behavior is the model’s defect analysis / shift summary reasoning from the recorded response and scratchpad flow, where the model has to interpret the relevant defects rather than follow a single fixed branch.

The code-enforced behavior is right when the system needs something reliable and non-negotiable, like keeping state under a byte budget or preserving crash-safe state handling. The prompt-guided behavior is right when the task needs judgment — for example deciding what matters in the current shift and how to summarize it clearly from the filtered evidence.

16. **Context, two faces.** Compare context management in System 2 (intra-session) and System 4 (cross-session) with cited numbers from both. Same principle, different mechanism — how?
    → System 2 manages context within one session by shrinking what the model sees before inference: your budget.json shows a reduction from 52,347 baseline tokens to 22,696 assembled tokens, a 56.64% cut. The mechanism is selective assembly and compression of conversation sections, keeping the active portion large (21,374 tokens) while compressing resolved material heavily.

System 4 manages context across sessions by keeping only a tiny hot state and pushing the rest into warm storage, so each new shift starts with bounded carry-forward context instead of the full history. Same principle: keep only the information that is still decision-relevant in the model-adjacent context. Different mechanism: System 2 does it by token compression inside a single prompt, while System 4 does it by tiered state across runs with a small hot layer and a larger queryable warm layer.

17. **Reliability you can't see in one run.** Name one behavior a test guarantees that a single successful run would not reveal. Why does it matter before shipping?
    → A good example is crash recovery / state continuity: one successful shift run only shows that the happy path worked once, but a test can guarantee the system restores or preserves the right state across interruptions and resumes correctly afterward. That matters before shipping because production systems fail in messy ways, and without that guarantee you could lose progress, duplicate work, or carry forward the wrong context even though a single demo run looked fine.

18. **Blast radius.** Pick one system. What's the blast radius if it misbehaves, and what's the kill switch? Ground it in that system's tools, enforcement points, and state.
    → Pick System 4. If it misbehaves, the blast radius is limited because it works from a filtered defect slice, keeps only a small hot_state.json, and uses isolated scratchpad state rather than exposing or mutating the full history. So the likely damage is a bad shift summary, a missed or misprioritized defect, or a noisy forked investigation — not corruption of the entire long-term record.

The kill switch is at the harness/orchestration boundary: stop the run-shift process, prevent further model turns, and discard or inspect the current scratchpad/fork output before it is used operationally. The enforcement points are the bounded hot state, the warm-tier query that limits what enters the run, and the isolated fork/read-only investigation path, which together keep failures contained.

---

## Part 3 — Honest assessment

19. **What broke.** One thing that failed first try in your environment, and how you fixed it. (If nothing, what you checked to be sure.)
    → not able to understand the code and how to repkcae TODO's also tests are fialing then I read carefully ne by one instruction then it worked

20. **What you'd change.** One architectural decision you'd make differently, grounded in what you observed.
    → NA
