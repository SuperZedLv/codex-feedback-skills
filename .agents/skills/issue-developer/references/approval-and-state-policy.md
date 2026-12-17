# Approval and state policy

## Approval sources
Valid:
- Explicit user instruction in the current conversation to implement the identified plan.
- Explicit human approval recorded on the target Notion issue (approval property, status, or human comment) that clearly covers this scope.

Not valid:
- AI-generated recommendation.
- “分析完成，待审核”.
- “建议开发”.
- Ambiguous status or a historical approval for a different scope.

## State handling
- `待审核`: do not implement.
- `已批准，待开发`: eligible after verifying approval and repository identity.
- `开发中`: inspect whether this same task is being resumed; do not start a duplicate implementation.
- `待测试`: do not reimplement; report or help with verification if requested.
- `已完成`, `不做处理`, `重复问题`: skip unless the user explicitly requests a reopening and new scope.
- `等待补充`: do not implement until the blocking information is resolved.
- If states differ in the user's workspace, preserve existing labels and map their meaning conservatively.

## Separate authorizations
Implementation approval does not automatically authorize:
- Git commit or push.
- Pull request creation, merge, release, or deployment.
- Production database changes or data deletion.
- Sending messages, spending money, or other external side effects.
