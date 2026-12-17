# Notion state and idempotency policy

Use the status property or explicit status text already established in the target workspace when possible. Do not create a new database or restructure existing pages just to support this Skill.

Recommended semantic states:
- 待分析
- 分析中
- 分析完成，待审核
- 已批准，待开发
- 开发中
- 待测试
- 已完成
- 不做处理
- 重复问题
- 等待补充
- 暂缓处理
- 重新分析

Rules:
1. Existing state labels take precedence; map their meaning without renaming the workspace's workflow.
2. `已完成`, `不做处理`, and `重复问题` are terminal for automatic analysis. Only explicit human reopening allows another analysis.
3. `分析完成，待审核`, `已批准，待开发`, `开发中`, and `待测试` are not eligible for fresh analysis.
4. `等待补充` is eligible only after missing information is supplied or a human explicitly reopens it.
5. If status is absent and there is no prior report, it may be treated as a new submission only if the page clearly contains a feedback item.
6. If status is absent but a prior report exists, ask before re-analysis.
7. Record why a feedback item was skipped. Do not alter its state merely to make it fit this policy.
8. For explicit re-analysis, preserve the previous report and add a new version/date plus a delta summary.
9. Never rely on a title-only match for identity. Use Notion page ID whenever possible.
10. Do not process unrelated pages just because they appear under the same parent.
