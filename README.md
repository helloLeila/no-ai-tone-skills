# no-ai-tone-skills

三个技能可以分别安装。改写文章用 HumanWrite，准备 GitHub PR 用 PR Submit，讲解技术或设计技术文档用 Scene Explain。

## 技能选择

| 技能 | 适用场景 | 入口文件 |
|---|---|---|
| HumanWrite | 中英文改稿、笔记整理、技术博客和部署实战、README 与说明文、评论和分析稿 | [humanwrite/SKILL.md](humanwrite/SKILL.md) |
| PR Submit | GitHub PR 标题、PR 正文、验证报告、维护者风格对齐 | [pr-submit/SKILL.md](pr-submit/SKILL.md) |
| Scene Explain | 场景讲解、源码调用链、技术文档设计、架构方案与故障分析 | [scene-explain/SKILL.md](scene-explain/SKILL.md) |

## 目录结构

    no-ai-tone-skills/
    ├── README.md
    ├── GITHUB-LAUNCH.md
    ├── humanwrite/
    │   ├── SKILL.md
    │   ├── agents/
    │   │   └── openai.yaml
    │   └── references/
    │       ├── ai-patterns.md
    │       ├── analysis-lenses.md
    │       ├── examples.md
    │       ├── forbidden-phrases.md
    │       ├── scoring.md
    │       └── tutorial.md
    ├── scene-explain/
    │   ├── SKILL.md
    │   ├── agents/
    │   │   └── openai.yaml
    │   └── references/
    │       └── examples.md
    └── pr-submit/
        ├── SKILL.md
        ├── agents/
        │   └── openai.yaml
        └── references/
            └── pr-examples-and-pitfalls.md

仓库根目录只放项目说明和发布资料，不是技能入口。各技能目录分别以自己的 SKILL.md 为入口。

agents/openai.yaml 是技能客户端识别的界面元数据，包含显示名称、短介绍和默认提示语。它不存放要执行的 Agent，也不属于写作规则。为兼容技能客户端，保留约定的 agents/ 路径。

### HumanWrite 参考资料

- forbidden-phrases.md 按语义识别套话、空转折和容易误伤原意的句式。
- ai-patterns.md 记录常见机器写作模式及处理方式。
- examples.md 提供改写、局部润色和引用边界示例。
- analysis-lenses.md 用于需要深入分析的稿件。
- scoring.md 定义五十分文本评分标准。
- tutorial.md 说明技术博客和部署教程的操作顺序、命令注释、输出判断与复现检查。

PR Submit 的专项案例位于 pr-submit/references/pr-examples-and-pitfalls.md。

## 安装

每个技能目录都是一个独立安装单元。安装时复制对应目录，保留其中的文件和子目录。

Codex 中的安装位置示例：

    ~/.codex/skills/humanwrite/SKILL.md
    ~/.codex/skills/pr-submit/SKILL.md
    ~/.agents/skills/scene-explain/SKILL.md

在仓库根目录运行以下命令即可为当前用户安装 Scene Explain。已有同名目录时命令会停止，方便先检查本地版本。

```sh
mkdir -p ~/.agents/skills &&
mkdir ~/.agents/skills/scene-explain &&
cp -R scene-explain/. ~/.agents/skills/scene-explain/
```

打开新的 Codex 会话，输入 `$scene-explain` 加上问题，或直接描述技术文档设计需求。

## 使用示例

    帮我把这段笔记整理成一篇能发博客的版本。
    帮我去掉这段中文里的 AI 味，保留原意。
    用 HumanWrite 写一篇本地部署教程，把每条命令和预期输出说清楚。
    使用 PR Submit 为当前改动撰写 PR 标题和正文，并核对验证结果。
    $scene-explain 为什么查到了十条制度，还是没说打车要交哪些材料？
    场景拆解：酒店查询失败后，谁决定重试还是换一个查询渠道？
    源码讲解：跟着一次登录请求，看看 401 响应在哪里处理。
    技术文档设计：把 Agent 何时重规划、何时直接重试写进计划，画出流程并补充验收条件。

想看实际回答，可以从 [知识检索为什么漏答](scene-explain/SKILL.md) 开始，也可以直接看 [研发计划原文节选与四组讲解示例](scene-explain/references/examples.md)。第一节从“是拒绝新计划的时候才会重规划吗？”讲到触发条件、流程图和验收清单。

## 可选的全局指令

希望在不同项目里默认使用这一讲法时，可将下面这段加入 `~/.codex/AGENTS.md`。

> 技术讲解、源码阅读、技术文档设计、架构方案、研发计划和故障分析默认采用场景驱动的讲法。“场景讲解”“场景拆解”“源码讲解”“场景设计”“技术文档设计”均可直接触发。先用一句话回答核心问题，再跟随一个真实请求，讲清谁在什么条件下调用谁、数据怎样变化、失败后怎么办。先说明为什么需要这个机制，再引入术语和关键代码。涉及 Agent 时说清哪些由程序固定、哪些由模型决定、何时需要用户确认。写方案时区分已有行为、拟议改动和待确认事项，给出可操作的验收方法。简单问题简答，复杂分支按需配图，避免重复和堆砌术语。
