---
name: my-plan
description: Create easy-to-understand, reviewable implementation plans with concise diagrams, then execute an explicitly selected plan with real verification and a detailed, readable build log. Invoke explicitly with "$my-plan create ..." or "$my-plan execute docs/plans/...md". Never implement in create mode.
---

# my-plan — Plan → Review → Execute → Verify → Build Log

This skill has two modes. `create` and `execute` are arguments to the skill, **not built-in Codex CLI subcommands**:

- `$my-plan create <需求>`: inspect the repository and **only generate a Plan**.
- `$my-plan execute <docs/plans/xxx.md>`: implement the **specified, user-reviewed Plan**, verify the result and write a Build Log.

If the mode is missing, ask which mode the user wants. Never treat `create` as permission to implement. Work from the repository root and follow applicable `AGENTS.md` / repository instructions.

## 0. Readability (mandatory for both modes)

The reader is the user: he owns the project but reads these documents **without opening the code**, to judge whether the plan is right and what actually changed.

Read **`assets/writing-guide.md` before writing** a Plan or Build Log. It holds all the writing rules; this section only names the ones that most often go wrong.

**Hard length limits.** These are ceilings, not targets. Count them in the finished document, not by feel.

| Object | Limit |
| --- | --- |
| Paragraph | 4 lines or 150 characters, whichever comes first |
| Sentence | 60 characters up to a full stop |
| Table cell | 60 characters |
| Section 1 ("30 秒读懂") | 6 lines of prose |
| Key details (`3.2`) | At most 4 details, each at most 3 short paragraphs |

**What makes a document hard to read, and what to do instead:**

- **A paragraph that answers five questions.** Split it by the question each part answers. If the parts are peers, use a short list.
- **Code identifiers used as prose.** Keep a backticked identifier only when the reader must find it in the repo, could confuse it with something else, or must type it as a command. Otherwise say what it does in Chinese.
- **A table cell that carries a paragraph.** Leave the conclusion in the cell and move the explanation below the table.
- **Several validation results merged into one table row.** One check per row; put changes between runs in the prose under the table.
- **Filling every section to look complete.** A section that does not apply gets one sentence saying so (for example "本次没有访问外部系统") and its table is dropped.

**Rules that still hold:**

1. **Conclusion first.** The first sentence of each section is its conclusion. Reading only first sentences should give the whole thread.
2. **Explain terms at first use.** Example: `检查点（checkpoint）：把当前任务进度保存下来，重启后可以接着执行。`
3. **One small diagram per question.** 3–8 nodes, Chinese labels, one sentence under it saying what to notice. Never draw modules that do not exist; mark planned ones `新增`.
4. **Layer the detail.** Summary → visible behavior → design → files and tests.
5. **Testable claims only.** Prefer “失败后保留进度，重新启动能继续执行” over “提升可靠性”.

Priority order: understandable → accurate → complete → concise. **Compress the wording, never the information.** Design details, boundaries, tests and risks all stay; they are rewritten in a readable form.

**Measure before finishing.** A document that breaks the limits is not finished, however complete its content is.

1. After writing, check its paragraphs, sentences and table cells against the limits above.
2. Fix every overrun: split, break, or move out of the cell.
3. Then run the checklist at the end of the writing guide.

Use Context7 proactively whenever the task needs library or API documentation, code generation with a library or platform, or setup and configuration instructions.

- Resolve the dependency and check the version the project actually uses.
- If Context7 is unavailable, rate-limited, or missing that version, consult official documentation or pinned upstream source.
- Record the fallback when it affects the result.

The default document language is **clear, accurate Simplified Chinese** unless the user requests otherwise. Keep code identifiers, paths, flags and API names exactly as in the repository.

## 1. Files and naming

- Plan: `docs/plans/YYYY-MM-DD-NN-short-kebab-title.md`
- Build Log: `docs/build-logs/YYYY-MM-DD-NN-short-kebab-title.md`
- Full changes: `docs/build-logs/YYYY-MM-DD-NN-short-kebab-title-changes.md`
- Each execution produces these two Markdown files. Keep the Plan's basename in both filenames. Link the log to the Plan and full changes, and link the full changes back to the log.
- Use the environment's local date. `NN` is the next unused two-digit sequence for that date across both directories; do not overwrite existing files. For later execution, reuse the Plan's original basename/date for the log.
- All references to repository files use repository-relative paths. Don't rename or relocate existing artifacts silently.

## 2. Create mode — plan only

1. **Inspect first.** Read the request, relevant code entry points, current behavior, tests, `AGENTS.md`, and Git status where available. Distinguish repository observations from assumptions. Never fabricate file paths, APIs, test commands or diagrams. Do not edit application code or tests in create mode.
2. **Define the change.** State the goal, observable before/after behavior, what's included and excluded, implementation approach, important design reasons, phases, affected files, tests, risks, rollback and manual steps. Prefer a small coherent solution.
3. **Sketch before detailing.** Create a grounded before/after diagram. For nontrivial flows, add a separate compact main-flow/exception-flow diagram **near the explanation it supports**, not as an appendix of decorative diagrams.
4. **Write the plan.** Read `assets/plan-template.md` and use its section order. Fill it with what you found in the repository:
   - In `3.2 关键细节`, one detail per sub-heading, in the `做什么 → 怎么做 → 边界` form. This is the section that turns into a wall of text; do not merge several details into one paragraph.
   - Keep the file table to one line per file. Anything longer goes in the paragraph under the table.
   - Mark a genuine unknown as `待确认` and say how it will be verified. Put `status: draft` and the intended build-log path in frontmatter; **never mark approved automatically**.
5. **Measure and fix.** Check the finished Plan against the length limits in section 0. Split every long paragraph, break long sentences, move explanations out of table cells. Then run the checklist at the end of the writing guide.
6. **Finish and stop.** Return the created Plan path, the one-sentence core approach and any blocking review question. **Do not implement, commit, install dependencies, migrate data, deploy or generate a fake Build Log.**

A Plan must remain usable by a new session with repository access. The clear-language rule does **not** excuse missing function-level responsibilities, boundaries, steps or test criteria.

## 3. Review gate

The user may review/edit the Markdown or request revisions. **Only** `$my-plan execute <specific-plan-path>` or an equally unambiguous user request to implement that same plan authorizes execution. Changing `status` to `approved` alone does not.

On execution, always re-read the **current on-disk Plan**, including user edits. If a blocking ambiguity, destructive operation or new high-impact architectural decision lacks approval, ask for that decision before proceeding with the affected action.

## 4. Execute mode — implement, verify, log

1. **Reopen and baseline.** Confirm the Plan exists and is actionable. Read current repository instructions and relevant code. If Git is available, record branch, `HEAD`, status and pre-existing edits/untracked files. Do not erase, reset, stash or misattribute prior work. If changes overlap and cannot be separated safely, stop and ask.
2. **Follow the approved scope.** Implement in the Plan's phases and keep its acceptance criteria. Small necessary deviations are allowed **only when documented**. New architecture, destructive edits, incompatible schema/API changes and external side effects outside the Plan require approval; do not self-authorize.
3. **Implement and check incrementally.** Apply Ponytail principles. Reuse existing entry points, contracts, helpers and dependencies, and finish the approved scope with the smallest complete change. Before editing a fix, verify all affected callers, fixtures and setup paths. Run relevant focused checks after meaningful phases where possible. Do not automatically commit, push, deploy, rotate credentials or run destructive migrations without explicit permission.

   For every new or modified source file, including production code and tests:

   - Add or update a file-level comment. It states the file's role, where it fits in the flow, and which dependencies it uses or which behavior it verifies.
   - Describe what each function or method does. Include relevant inputs, results, side effects and failure behavior. One sentence is enough for a simple method.
   - Add comments at key steps. Say why the step exists, which data or dependencies it touches, and any important constraints or failure paths.
   - For tests, explain the scenario, how test data or faults are set up, and what the assertions prove.

   Keep these comments readable, and limited to information the code alone does not convey.

4. **Verify using evidence.** Run prescribed tests/build/lint where feasible. Record **actual commands, actual results**, and significant failure messages. For checks not run, write `未运行` plus reason. Compare final diff/status against baseline and exclude unrelated pre-existing modifications.
5. **Write the Build Log and full changes.** Read `assets/build-log-template.md` and `assets/writing-guide.md`. Create both Markdown files even for partial or failed execution if file writes remain possible.

   In the Build Log:
   - Explain the change by module first, so the reader understands it without the diff. Then give a one-line-per-file table.
   - In the test table, one check per row. Put changes between runs, key error messages and skipped cases in the prose under the table.
   - Fill the environment-and-data table only when this run touched a database, cache, MQ, external service or temp files. Otherwise write one sentence saying nothing external was touched and drop the table.
   - Record Plan deviations, failed or unrun tests, risks and manual follow-up. Mention temporary experiment scripts only in the narrative, including their role in verification.

   In the `-changes.md` file:

   - State the comparison baseline at the top.
   - Group files with headings, links, change type and a brief description.
   - Show all added and removed lines in fenced `diff` blocks. Fold unusually long blocks if the renderer supports it.
   - Compare against the execution baseline: include new or untracked files and all subagent changes, and exclude unrelated pre-existing edits.
   - Review the real working tree even when the app shows a turn summary.

   Then check the Build Log against the length limits in section 0 and fix every overrun, the same way as for the Plan.

6. **Close honestly.** Update only the Plan status, link to Build Log and optionally completion checkboxes (`completed` / `partial` / `blocked` / `failed`); preserve the user's design/review notes. If logging fails, clearly state the blocker. Return links to the Build Log and the full changes, the verified outcome, and remaining work.

## 5. Non-negotiable evidence rules

- **Plan = intent; Build Log = facts.** “预计实现” is never “已经实现”.
- **Per-file accountability.** For each material file, record operation (新增/修改/删除), concrete changed logic/symbol, why, and impact. Lockfiles/generated assets may be grouped with explanation. Include the verified diff for all in-scope code, tests, configuration and documentation. Reconcile modified, added and removed files and avoid including credentials or user changes.
- **Test honesty.** `PASS` only for commands actually executed successfully; `FAIL` and `未运行` must be explicit, including relevant limitations.
- **No fake code evidence.** If file paths/functions/commands aren't confirmed, label `待确认` (Plan) or `无法核实` (Log) instead of making them up.
- **No implicit side effects.** Keep users' existing edits; never discard work or perform unapproved production actions.
- **No secrets.** Never include tokens, credentials, PII or secret environment values in either document.

## References (read from this skill directory)

- `assets/writing-guide.md` — writing rules, hard length limits, good/bad examples, diagram patterns and the final checklist
- `assets/plan-template.md` — Plan structure
- `assets/build-log-template.md` — factual implementation record
