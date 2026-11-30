# Thinking Toolkit

跨 Agent 技能已放到：

```text
.cursor/skills/tools-*     # Cursor
.claude/skills/tools-*     # Claude Code
.codex/skills/tools-*      # Codex
.agents/skills/tools-*     # 通用标准
```

全局副本（本机所有项目可用）：

```text
~/.claude/skills/tools-*
~/.codex/skills/tools-*
~/.hermes/skills/tools-*
```

在对应 Agent 里输入 `/tools` 即可筛选。Hermes 新装技能后执行一次 `/reload-skills`。

另外装了 [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)（MIT）的 26 个工程流程技能，同样放在上面四个目录里，例如 `using-agent-skills`、`test-driven-development`、`code-review-and-quality`。动手前先读 `using-agent-skills`，再打开对应技能。入口规则在 `.cursor/rules/agent-skills.mdc`。
