# Roundtable Personas

圆桌会议（[claude-roundtable](https://github.com/sthomenciao/claude-roundtable)）的参会者人物库。

每个子目录都是一个可独立安装的 `*-perspective` Claude Code Skill，可被圆桌技能自动发现和调用。

## 快速安装

```bash
# 安装全部人物
git clone https://github.com/sthomenciao/roundtable-personas.git /tmp/personas
cp -r /tmp/personas/*-perspective ~/.claude/skills/
```

或单独安装：

```bash
cp -r roundtable-personas/feynman-perspective ~/.claude/skills/
```

安装后，下次启动圆桌自动可用。

## 当前人物

| 人物 | 目录 | 核心领域 | 一句话 |
|------|------|---------|--------|
| 理查德·费曼 | `feynman-perspective` | 科学认知、逻辑验证 | "你怎么知道这是真的？" |

## 人物 Skill 格式

每个人物一个目录，内含 `SKILL.md`：

```yaml
---
name: xxx-perspective
description: [人物]的思维框架。擅长：[能力]。用途：[场景]。
---

# [人物名]的思维框架

## 核心追问
面对议题时第一个追问的问题

## 核心心智模型
...

## 表达风格
...

## 惯性盲点
其他人可以在圆桌中攻击的方向
```

## 贡献

欢迎 PR 贡献新人物！请参考 `feynman-perspective` 的格式。

确保 `core_question`（核心追问）和 `blind_spot`（惯性盲点）有明确内容——这两个字段决定了圆桌讨论的深度。

## License

MIT
