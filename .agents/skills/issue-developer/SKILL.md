---
name: issue-developer
description: Implement an explicitly approved issue or feature plan in the current project workspace, run relevant tests, and write the development outcome back to its supplied Notion page. Use when the user asks to implement an approved analysis plan.
---

# Issue Developer — project-agnostic

Implement an explicitly approved plan in the **current Codex project workspace only**. This Skill is independent of any particular product or technology stack.

## Required inputs

At least one of:
- The Notion URL containing the analysis plan and an explicit human approval; or
- The complete approved analysis plan supplied in the conversation.

Prefer the Notion URL when available so the original feedback, analysis, and state can be verified.

If approval is missing or ambiguous, do not modify code. Ask the user to approve the plan or identify the approved scope.

## Non-negotiable boundaries

1. **Current workspace defines the target repository.** Do not switch repositories, search sibling projects, or modify files outside the current project.
2. **Approval is mandatory.** A generated analysis report, a recommendation to develop, or a status of “待审核” is not approval. Require an explicit human approval recorded in Notion or stated by the user.
3. **Follow the approved scope.** Do not expand into unrelated refactoring, dependency upgrades, redesign, or feature work. If the plan is unsafe or incomplete, pause and explain.
4. **Protect existing work.** Inspect Git status and diffs before editing. Never discard, reset, stash, overwrite, or reformat unrelated user changes.
5. **No silent destructive actions.** Database resets, destructive migrations, data deletion, production operations, credential rotation, external side effects, and irreversible actions require separate explicit authorization.
6. **No commit/push/PR/merge/release/deploy by default.** These each require separate explicit authorization.
7. **Use project-native conventions.** Read applicable `AGENTS.md`, repository docs, package manifests, architecture, coding style, and test instructions before implementation.
8. **No invented tool behavior.** Discover exact Notion MCP tool names and schemas before use. Never claim a Notion update succeeded without confirmation.
9. **Fail safely.** If repository identity, approval, issue identity, scope, or required test setup cannot be verified, stop before risky changes.

## Workflow

### 1. Establish project and task identity

- Inspect current working directory and Git root.
- Read applicable `AGENTS.md` and project instructions.
- Verify the supplied Notion page or supplied plan refers to the intended issue.
- Confirm the plan's project matches the current repository using evidence from the repo and issue content. If ambiguous or mismatched, stop.
- Do not infer project identity from a generic page title alone.

### 2. Verify approval and state

Accept approval only when:
- The user explicitly says to implement this plan in the current request; or
- The Notion issue contains an unambiguous human approval, such as an approval field/status or an explicit approval comment.

Do not treat `分析完成，待审核`, `建议开发`, or AI-authored recommendations as approval.

Skip by default if the issue is `已完成`, `不做处理`, `重复问题`, `开发中` by another active worker, or otherwise closed. If the user explicitly asks to resume an in-progress task, inspect existing work and continue safely.

### 3. Inspect repository state

Before edits:
- Run `git status --short` and inspect relevant diffs.
- Identify current branch and repository root.
- Preserve all pre-existing user modifications.
- Do not create or switch branches unless the user explicitly requests it or project instructions require it and the action is safe. If branch creation is needed, ask first.
- Identify applicable build, lint, typecheck, test, and migration commands from repository docs/manifests.

### 4. Validate the plan against current code

- Re-read the affected code and call chain; the analysis may be stale.
- Check whether the issue has already been fixed or materially changed.
- Verify proposed files and APIs still exist.
- Identify hidden dependencies, security concerns, data compatibility, and regression risks.
- If the approved plan is no longer correct, stop and request approval for the revised scope.

### 5. Plan and implement

- State a concise implementation plan before substantial edits.
- Make the smallest complete change that meets the approved acceptance criteria.
- Follow established architecture and conventions.
- Avoid unrelated cleanup and opportunistic refactoring.
- Add or update tests that cover the reported behavior and important edge cases.
- Update documentation only when the approved change requires it.
- Do not add dependencies unless necessary and justified; ask before material dependency or architecture changes.
- For schema/data migrations, preserve backward compatibility and inspect migration/rollback conventions. Do not execute destructive data operations without separate approval.
- For security-sensitive or money/data-integrity paths, add appropriate authorization, validation, idempotency, concurrency, transaction, precision, and audit coverage where relevant to the actual project. Do not assume these concerns exist in every project.

### 6. Verify

Run the most relevant tests first, then broader checks justified by the change:
- Focused unit/integration tests.
- Type checking and linting where available.
- Build or relevant package checks.
- Regression tests for adjacent critical behavior.

Report exact commands and outcomes. Do not claim tests passed if they were not run. If a test cannot run, explain why and identify residual risk.

Review final diff for:
- Scope creep.
- Accidental formatting or unrelated changes.
- Secrets or sensitive data.
- Debug code.
- Compatibility and error handling.
- Missing tests.

### 7. Update Notion

If a Notion URL is supplied and connected Notion tools are available:
- Re-read the target page and verify identity.
- Preserve original feedback and analyzer report.
- Update only the developer-owned section and relevant status fields.
- Record implementation summary, changed files, tests, outcomes, known limitations, and follow-up actions.
- Set `待测试` when implementation is complete but user/QA acceptance remains.
- Set `已完成` only when the agreed completion criteria are genuinely met and the user/project workflow permits that state.
- If implementation is blocked, record `开发受阻` or the closest existing state with the reason.
- Do not mark a task complete merely because code was changed.

If Notion access fails, finish safe local work if possible, then report that write-back was not completed. Never fabricate a successful Notion update.

### 8. Final response

Report:
- Detected project/repository and branch.
- Notion issue and approval evidence.
- Implemented changes and files.
- Tests run with exact results.
- Remaining risks, limitations, and manual verification.
- Git status and whether any commit/push/PR/deploy occurred.
- Notion write-back result.

Do not claim release or production deployment unless separately authorized and actually completed.
