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
   → 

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
    → 

13. **Small state.** Byte size of your `hot_state.json`. Why does the budget matter for a system run once per shift, indefinitely?
    965 bytes

---

## Part 2 — Synthesis

*Graded on connecting two or more systems. Cite a named file/artifact from each.*

14. **Three layers.** Point to a file/artifact for each layer and justify.
    → Model:
    → Harness:
    → Orchestration:

15. **Deterministic vs prompt.** Cite one behavior guaranteed in code (terminal tool, read-only allowlist, atomic write, byte budget) and one guided by prompt. When is each right?
    → 

16. **Context, two faces.** Compare context management in System 2 (intra-session) and System 4 (cross-session) with cited numbers from both. Same principle, different mechanism — how?
    → 

17. **Reliability you can't see in one run.** Name one behavior a test guarantees that a single successful run would not reveal. Why does it matter before shipping?
    → 

18. **Blast radius.** Pick one system. What's the blast radius if it misbehaves, and what's the kill switch? Ground it in that system's tools, enforcement points, and state.
    → 

---

## Part 3 — Honest assessment

19. **What broke.** One thing that failed first try in your environment, and how you fixed it. (If nothing, what you checked to be sure.)
    → not able to understand the code and how to repkcae TODO's also tests are fialing then I read carefully ne by one instruction then it worked

20. **What you'd change.** One architectural decision you'd make differently, grounded in what you observed.
    → 
