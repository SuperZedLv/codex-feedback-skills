# 通用 Codex 反馈分析与研发 Skills

本包包含两个不绑定具体产品、语言或框架的通用 Skill：

- `$issue-analyzer`：在当前项目工作区中，根据用户提供的 Notion 反馈链接分析问题，形成技术分析和研发规划。
- `$issue-developer`：在当前项目工作区中，根据已获人工批准的分析规划实施开发、测试并回写结果。

## 目录

```text
.agents/skills/
├── issue-analyzer/
│   ├── SKILL.md
│   └── references/
│       ├── analysis-output-template.md
│       └── notion-state-policy.md
└── issue-developer/
    ├── SKILL.md
    └── references/
        ├── development-checklist.md
        └── approval-and-state-policy.md
```

## 安装

将压缩包中的 `.agents/skills/` 目录复制到每个 Codex 项目仓库根目录。两个项目安装同一版本即可；不需要为不同项目改 Skill 内容。

```text
BEST-TOKEN-repository/
└── .agents/skills/...

SHORT-DRAMA-repository/
└── .agents/skills/...
```

如果 Codex 已经支持从共享目录加载 Skill，也可以将同一份目录作为共享来源；具体加载方式以当前 Codex 版本的 Skill 配置为准。

## 使用：分析问题

在目标项目自己的 Codex 工作区中调用：

```text
$issue-analyzer

请分析这个 Notion 反馈：
<粘贴该项目的 Notion 页面链接>

读取当前工作区源码，核查问题，给出技术原因、影响范围、
实施方案、测试计划和验收标准，并回写到该 Notion 页面。
```

同一个 Skill 在 BEST TOKEN 工作区分析 BEST TOKEN；在短剧项目工作区分析短剧项目。项目边界由当前工作区决定，任务边界由用户提供的 Notion 链接决定。

## 使用：研发执行

在同一个目标项目工作区中调用：

```text
$issue-developer

请根据这个 Notion 页面中已经由我批准的分析规划实施开发：
<粘贴该项目的 Notion 页面链接>

先验证审批、当前仓库和 Git 工作区，再按批准范围实施、
测试，并将研发结果回写到原 Notion 页面。
```

仅有 AI 分析报告或“待审核”状态不构成开发授权。

## Notion 连接前提

- Codex 环境必须已配置可用的 Notion MCP/连接器。
- 连接身份必须拥有目标页面的读取权限；回写时还必须拥有编辑权限。
- Skill 会要求先发现当前环境实际提供的 Notion 工具及参数，不会假设接口名称或接口行为。
- 若 Notion 连接不可用，Skill 不会伪造读取或写入成功。

## 增量分析规则

默认只分析：
- 新提交且没有分析记录的反馈；
- 明确标记为“待分析”的反馈；
- 人工明确重新开启的反馈。

默认跳过：
- 已分析/待审核/已批准/开发中/待测试；
- 已完成/不做处理/重复问题；
- 等待补充（除非补充信息后或人工重新开启）。

连续运行且没有新增或重新开启的问题时，第二次应分析 0 条。重新分析保留历史报告，不覆盖旧结论。

## 安全边界

- Analyzer 只读项目源码，不修改业务代码。
- Developer 必须验证人工审批，并只修改当前工作区、批准范围内的代码。
- 不自动提交、推送、合并、发布或部署。
- 不执行未经单独授权的破坏性数据操作。
- 任何项目身份、反馈状态、审批或 Notion 权限不明确时，采取保守停止策略。

## 重要说明

此 ZIP 提供 Skill 文件，不代表已经在用户的 Codex/Notion 环境中安装或实测。安装后建议先用一条测试反馈验证：页面读取、状态识别、源码分析、分析回写、审批拦截和研发回写。
