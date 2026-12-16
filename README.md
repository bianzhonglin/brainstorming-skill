# brainstorming

Claude Code 的 brainstorming（想法 → 设计）技能，从 [obra/superpowers](https://github.com/obra/superpowers) v6.4.1 抽取出来的独立版本。

上游把 brainstorming 和 TDD、systematic-debugging、subagent-driven-development 等十几个技能打包在同一个插件里。这里只保留 brainstorming 一个，去掉插件依赖，装成个人技能即可全局使用。

## 安装

把本仓库放到 Claude Code 的个人技能目录（Windows 默认 `%USERPROFILE%\.claude\skills\`，macOS/Linux 为 `~/.claude/skills/`）：

```bash
git clone https://github.com/bianzhonglin/brainstorming-skill.git ~/.claude/skills/brainstorming
```

重启 Claude Code 后生效，可用 `/brainstorming` 显式触发，或按描述自动触发（做新功能、改行为之前）。

## 技能内容

| 文件 | 作用 |
|---|---|
| `SKILL.md` | 主文件：三条路径（spike / bounded / architectural）、提问流程、设计评审门、spec 自检 |
| `visual-companion.md` | 可视化伴侣的操作指南（只在问题真的"看起来"比"说出来"更清楚时才用） |
| `spec-document-reviewer-prompt.md` | 派发 spec 评审子代理时用的提示词 |
| `scripts/` | visual companion 的 node 服务（`start-server.sh` / `stop-server.sh` / `server.cjs`） |
| `LICENSE` | 上游 MIT 许可与版权声明 |

## 相对上游的改动

只改了两类会因脱离 superpowers 而失效的引用，核心流程未动：

1. 原来的终态是"调用 writing-plans 技能生成实施计划"——该技能随插件一起没了，改为"自己写出实施计划交人确认"。涉及 `SKILL.md` 的硬门说明、路径定义、检查清单第 9 项、流程图的两个节点、终态说明与 Implementation 段。
2. 文件尾指向 `skills/brainstorming/visual-companion.md` 的路径改为同目录相对路径 `visual-companion.md`。

未改动的部分：spec 落盘路径仍是 `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`，visual companion 的会话目录仍是项目下的 `.superpowers/brainstorm/`。这两处只是目录约定，不依赖插件。

## 许可

MIT，见 `LICENSE`。版权归原作者 Jesse Vincent (c) 2025。
