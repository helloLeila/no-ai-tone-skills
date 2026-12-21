# no-ai-tone-skills

仓库里有两个可以分别安装的写作技能。HumanWrite 用于笔记、博客、技术教程、README、评论和分析稿。PR Submit 只处理 GitHub Pull Request 标题、正文和验证说明。

## 两个技能

| 技能 | 适用场景 | 入口文件 |
|---|---|---|
| HumanWrite | 中英文改稿、笔记整理、技术博客和部署实战、README 与说明文、评论和分析稿 | [humanwrite/SKILL.md](humanwrite/SKILL.md) |
| PR Submit | GitHub PR 标题、PR 正文、验证报告、维护者风格对齐 | [pr-submit/SKILL.md](pr-submit/SKILL.md) |

两个技能互相独立。写博客时安装 HumanWrite。准备 PR 时安装 PR Submit。需要两类能力时分别安装两个目录。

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
    └── pr-submit/
        ├── SKILL.md
        ├── agents/
        │   └── openai.yaml
        └── references/
            └── pr-examples-and-pitfalls.md

仓库根目录只放项目说明和发布资料，不是技能入口。两个技能目录分别以自己的 SKILL.md 为入口。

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

每个技能目录都是一个独立安装单元。安装时复制对应目录，保留其中的 SKILL.md、agents 和 references。

Codex 中的安装位置示例：

    ~/.codex/skills/humanwrite/SKILL.md
    ~/.codex/skills/pr-submit/SKILL.md

只写博客时安装 humanwrite/。只写 PR 时安装 pr-submit/。客户端加载后，按技能名称调用对应能力。

## 使用示例

    帮我把这段笔记整理成一篇能发博客的版本。
    帮我去掉这段中文里的 AI 味，保留原意。
    用 HumanWrite 写一篇本地部署教程，把每条命令和预期输出说清楚。
    使用 PR Submit 为当前改动撰写 PR 标题和正文，并核对验证结果。

只查事实、不需要改写时，直接提问即可。
