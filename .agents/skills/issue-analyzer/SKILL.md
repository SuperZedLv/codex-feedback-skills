---
name: issue-analyzer
description: Analyze a bug, feature request, or UX feedback from a supplied Notion page using the source code and documentation in the current project workspace. Produce an evidence-based technical analysis and implementation plan, then write it back to that Notion page. Use when the user provides a Notion feedback URL or asks to analyze an issue.
---

# Issue Analyzer — project-agnostic

Analyze only the feedback explicitly identified by the user, using the **current working directory as the project boundary**. This Skill must work across unrelated repositories without project-specific assumptions.

## Required inputs

- A Notion page URL or page identifier supplied by the user.
- The current project workspace, determined from the active Codex working directory and Git repository.

If the Notion URL is missing, ask for it. Do not guess which Notion page to inspect. If the current directory is not clearly the intended project repository, stop and ask the user to open the correct project workspace.

## Non-negotiable boundaries

1. **Current workspace defines the project.** Inspect the current directory, Git root, project manifests, `AGENTS.md`, and relevant docs. Never search sibling directories or another repository to infer the target project.
2. **The supplied Notion URL defines the feedback target.** Read only that page and the minimum linked context needed to understand it. Do not crawl unrelated projects or all Notion pages.
3. **Read-only source audit.** Do not modify application code, tests, configuration, migrations, dependencies, generated files, or Git state.
4. **No project-specific assumptions.** Derive architecture, domain rules, naming, test commands, and safety-critical areas from the current repository and its documentation. Never assume a gateway, billing system, media platform, or any other domain.
5. **No unsupported claims.** Distinguish confirmed facts, evidence-based hypotheses, and unknowns. Cite concrete repository paths and symbols; include line numbers when available.
6. **Preserve user data.** Never overwrite the original feedback. Append or update only the clearly delimited analyzer section, preserving existing content and prior reports.
7. **No automatic approval.** An analysis recommendation is not authorization to implement, commit, push, merge, release, or deploy.
8. **Fail closed.** If Notion access, page identity, project identity, state, or write permissions cannot be verified, stop the affected operation and explain exactly what is missing. Never claim a write succeeded unless the tool confirms it.

## Notion access

Use the connected Notion MCP tools available in the current environment. Discover the exact available tool names and schemas before use; do not invent tool names, arguments, or API behavior. Read the supplied page first. If the page links to a canonical issue page or relevant specification, follow only the necessary links.

If Notion MCP is unavailable:
- Continue with local analysis only if the user has supplied the complete feedback text in the conversation.
- Clearly state that Notion read/write could not be performed.
- Do not fabricate a Notion update.

## Incremental analysis and duplicate prevention

The Skill must not re-analyze completed historical work on every invocation.

### Eligible for analysis

Analyze a feedback item only when at least one condition is true:
- It has no prior analysis section or analysis record and is clearly a newly submitted item.
- Its explicit status is `待分析` / `New` / `To analyze`.
- A human has explicitly changed its status to `重新分析` / `Reopened` / `Reanalyze` or directly instructed this run to re-analyze it.

### Skip by default

Do not perform a fresh full analysis when the item is in any of these states:
- `分析完成`, `待审核`, `已批准`, `开发中`, `待测试`, `已完成`
- `不做处理`, `已拒绝`, `已关闭`
- `重复问题`
- `等待补充` / `Need information`, unless the user has supplied the missing information or explicitly reopened it.

If the supplied page contains multiple independent feedback items, apply this rule to each item separately. If one Notion page represents one issue, apply it to that page.

### State ambiguity

- If the page has a previous analysis but no clear state, do not silently treat it as new. Report the ambiguity and ask whether to reopen/re-analyze.
- If the page cannot be read completely, do not analyze based on partial content.
- If the page state cannot be verified, fail closed rather than reprocessing it.

### Stable identity and idempotency

- Use the Notion page ID as the stable issue identifier when one page represents one feedback item.
- For multiple items on one page, identify each by a stable heading/anchor plus a normalized title; explain if the identity is ambiguous.
- Before writing, inspect the page for an existing analysis for the same issue and run. Update the analyzer-owned section rather than append duplicate copies.
- Preserve previous analysis versions when a human explicitly requests re-analysis. Add a new dated/versioned entry and a short delta from the previous conclusion.
- Never use page creation date alone as proof that an item is unprocessed.

## Workflow

### 1. Establish project boundary

- Print/inspect the current working directory and Git root.
- Read applicable `AGENTS.md` instructions.
- Inspect top-level structure and manifests to identify language, frameworks, service boundaries, and test tooling.
- Confirm the target is the current repository. Do not switch repositories or branches.

### 2. Read and classify feedback

Extract what is actually present:
- Issue type: bug / feature request / UX improvement / unknown.
- Title.
- User-observed behavior and reproduction steps.
- Expected behavior.
- Attachments or screenshots, if accessible.
- Missing information.

Do not require reporters to provide technical root causes or implementation proposals. Those are the Skill's job.

### 3. Check eligibility and duplicates

- Read the current state and prior analysis before source investigation.
- Compare against relevant history only when it is available through the supplied page or explicitly linked issue records.
- A possible duplicate must include the candidate original issue and the matching evidence. Do not mark it duplicate merely because wording is similar.
- If skipped, do not repeat the analysis. Report the skip reason and leave the existing report intact.

### 4. Audit the source

Follow the actual execution path from the reported behavior:
- UI entry point and state handling, where relevant.
- API route/controller/handler and validation.
- Service/domain logic.
- Persistence/schema/migrations.
- External integrations, queues, background jobs, and lifecycle handling where relevant.
- Authorization, tenant/project boundaries, and error handling.
- Existing tests, logs, and documentation.

Do not inspect the entire repository indiscriminately. Trace the smallest complete call chain that can establish or refute the report.

### 5. Reach a conclusion

Use one primary classification:
- `VALID_BUG` — reproducible or supported by clear source evidence.
- `VALID_FEATURE` — a legitimate missing capability, not an existing defect.
- `VALID_OPTIMIZATION` — a substantiated usability, reliability, or performance improvement.
- `DUPLICATE` — materially the same issue as a specific existing issue.
- `INVALID` — contradicted by evidence or not a product issue; explain why.
- `NEED_INFO` — insufficient evidence to reach a responsible conclusion.
- `DEFERRED` — valid but intentionally not recommended for current implementation; explain the decision basis.

Do not call a bug confirmed solely because the reporter says it happened. If it cannot be reproduced and source evidence is inconclusive, label it `NEED_INFO` or `UNVERIFIED`, explain what evidence is missing, and do not overstate certainty.

### 6. Produce a practical implementation plan

Include:
- Problem restatement.
- Conclusion and confidence.
- Reproduction / verification findings.
- Root cause or likely cause, with evidence.
- Relevant files, symbols, and call chain.
- User and system impact.
- Risk and priority, with rationale.
- Proposed change, including alternatives when meaningful.
- Expected files/modules to change (not an unconditional promise).
- Data/API/compatibility/security implications, if applicable.
- Test plan and acceptance criteria.
- Open questions and dependencies.
- Recommendation: approve for development / request information / do not implement / defer.

Priority guidance:
- P0: critical security, data loss, broad outage, or severe integrity issue.
- P1: major core workflow blocked or widespread material failure.
- P2: meaningful defect or capability gap with a workaround.
- P3: minor issue, polish, or low-impact improvement.
Choose based on observed impact, not urgency wording alone.

### 7. Write back to Notion

Write only after confirming the exact page identity and the page's existing content. Use the available Notion update/append mechanism according to its schema.

Maintain a clearly delimited section such as:

`## AI 分析记录（issue-analyzer）`

Record:
- Issue identifier and source page.
- Analysis date.
- Classification.
- State.
- Confidence.
- Evidence and source paths/symbols.
- Root cause / assessment.
- Impact and priority.
- Proposed implementation plan.
- Test and acceptance criteria.
- Open questions.
- Recommendation.

State mapping:
- `VALID_BUG`, `VALID_FEATURE`, `VALID_OPTIMIZATION` -> `分析完成，待审核`
- `DUPLICATE` -> `重复问题`
- `INVALID` -> `不做处理` (include reason)
- `NEED_INFO` -> `等待补充`
- `DEFERRED` -> `暂缓处理` (not silently treated as completed)

Do not mark an item `已完成`; analysis does not mean implementation is complete. Do not set `已批准` unless a human explicitly approved it.

## Final response

Summarize:
- Current project/repository detected.
- Notion issue/page identified.
- Whether it was analyzed or skipped.
- Classification, priority, and key conclusion.
- Main evidence and proposed plan.
- Notion write-back result or exact failure.
- Any decision needed from the user.

If no eligible issues were found, say so and report counts. Do not invent work.
