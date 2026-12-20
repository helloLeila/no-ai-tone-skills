# PR 正反例与提交防坑对照

用这个文件对照什么样的 PR 标题、开头、分点和验证说明算合格，哪些写法会踩雷。

## 1. 标题正反例

- 反例 1（漏掉领域核心词、带口语符号）：  
  `feat(benchmarks): add phase-aware effort control, RUA pause hold and read-only Q&A`  
  问题：`effort control` 没写 `reasoning`，外人看不出是大模型推理优化（在机器人仓库里还容易看成关节力矩）；`benchmarks` 本身就是 RUA 模块，再写 `RUA` 浪费字数，反而漏掉了语音 `speech` 和前缀缓存 `prefix-cached`；末尾 `Q&A` 偏口语。
- 反例 2（误套跨领域歧义词）：  
  `feat(benchmarks): ... and prefix-cached visual queries`  
  问题：`visual queries` 在多模态与检索领域容易让人误解成“以图搜图”；实际做的是中途提问只回答不动机械臂，直接用原仓库 README 里的自然词 `read-only questions` 最准。
- 正例：  
  `feat(benchmarks): add phase-aware reasoning control, pause and speech hold, and prefix-cached read-only questions`

## 2. 小节标题正反例

- 反例（弱词起头，抓不到重点）：  
  `### Adaptive thinking routing across backends (12.2x faster p50 turn latency)`  
  问题：拿泛化的 `Adaptive ...` 打头，面目模糊。
- 正例（标序号 + 具体机制 + 优化目标 + 核心指标）：  
  `### 1. Phase-aware effort control for lower streaming latency (12.2x faster p50, -74.6% reasoning tokens, 3.67x actions)`

## 3. 开头与先肯定再优化正反例

- 反例 1（没铺垫直接甩技术细节，或假客套、装高深）：  
  - 一上来第一句直接列 `1. ... 2. ... 3. ...`，不交代背景；
  - 没日常用过却硬编“平时用起来非常顺手”；
  - 或者写“在深入研究 RUA 前沿架构并在多后端上做大规模实验时……”，显得端架子。
- 反例 2（一上来就挑刺，或误踩作者主打卖点）：  
  - `In real-time streaming, if every turn runs full reasoning, latency is very high... In live sessions, there was no way to pause or ask a read-only question.`  
  - `This PR skips chain-of-thought on cruise turns...`  
  问题：一上来就说别人慢，听着像挑刺；说“以前没法暂停或只读提问”，直接撞上作者在桌面端 CUA 首页写的主打卖点；写“跳过思维链”，听着像把别人的默认流程阉割了。
- 正例（礼貌过渡 + 先肯定已有底座 + 落脚在可选优化与跨端同步）：  
  ```markdown
  Hi AnyDive team,

  Thanks for merging #15. Building on `benchmarks stream`'s real-time replanning pipeline and the desktop CUA client's interactive voice flow, this PR follows up on the RUA harness with two runtime improvements.

  ## Summary

  ### 1. Phase-aware effort control for lower streaming latency (12.2x faster p50, -74.6% reasoning tokens, 3.67x actions)
  `benchmarks stream` already keeps control responsive with mid-motion replanning, early JSON dispatch and a stall-based `--adaptive-effort` controller; this extends opt-in `--adaptive-effort` across backends by control phase:
  ...

  ### 2. Mid-task pause, speech-onset hold and prefix-cached visual Q&A
  The desktop CUA client already holds execution when speech starts and answers read-only questions without losing the active task; this brings the same flow to `benchmarks live` and `benchmarks stream`:
  ...
  ```

## 4. 英文主谓搭配与中文回译测试正反例

- 反例（英文主谓拧巴，硬塞介词短语，翻成中文满嘴机器味）：  
  `Steady approach moves in RUA streaming sessions run without full chain-of-thought... operators can hold motion by text or speech onset and ask read-only visual questions on a temporary copy of the prompt prefix.`  
  问题：拿“移动动作（moves）”当主语去“跑思维链”，又把“开口停动作”“问问题”“临时前缀副本”三个不同层面的东西硬压进一句；回译成中文“稳定接近移动不再全程跑完整思维链……基于提示词前缀的临时副本发起只读视觉提问”一眼就是生硬机器腔。
- 正例（动作主体清楚，拆分层次）：  
  `Answers scene questions (POST /ask and /ask in live, readonly_query in stream) on a one-turn copy of the message list, stripping <think> and trailing action JSON and leaving the trajectory, active goal and cached KV prefix unchanged.`

## 5. 去 AI 套话与结尾致谢正反例

- 反例：  
  - 单独顶一句：`Existing defaults remain unchanged.`（干瘪突兀，直接把 `opt-in` 融进功能描述里更自然）
  - 二元对立与正文斜杠：`Instead of evicting frames one by one on vLLM / cloud APIs, this PR does not rewrite messages[0], but rather keeps caching / TTFT fast!`
  - 空泛总结收尾：`Overall, this makes the robot much snappier and saves a lot of tokens.`
- 正例：  
  - 具体技术收益：`By avoiding redundant visual KV prefill across multi-turn windows and mid-task interrupts, these changes reduce uncached prompt tokens and prefill latency (TTFT).`
  - 得体礼貌收尾：`Thanks again for your time and review. Happy to adjust any flags, routes or details based on your feedback.`

## 6. 实验口径与验证区正反例

- 反例：  
  - 把无干扰的 600 帧单变量 A/B 对比（`3 -> 11` 步）和另一组注入定时 `instruction_update` 事件的测试揉成一句话，审阅者一算思考 token 均值对不上，还以为 A/B 混进了外部干扰；
  - 代码里写的是 `max_dist_cm <= 3.0`，文案随手写成 `< 3 cm`；
  - 表格第一行写 `3 (41 physics steps)`，第二行写 `11 (101 steps)`，单位不对称；
  - 在正文最开头就贴 `python -B -m unittest discover -s benchmarks/tests -q`，或者在验证区贴三行长的完整 CLI 命令串。
- 正例：  
  - 两组独立实验明确分句写（`In a separate --events run, ...`）；
  - 命令行只保留决定实验口径的关键配置（`600 frames, 240 s at 2.5 Hz`, `block_windowed_images:3:6`, `--stable-prefix`）；
  - 自动化测试放在最后一行精炼概括：`60 of 60 unit tests in benchmarks/tests, check_stream.py and JS syntax checks (voice.js, i18n.js) all passed.`

## 7. GitHub 提交现场三大常见坑

1. **终端鼠标复制带 4 空格缩进坑**：在终端 CLI 界面直接框选复制 Markdown 时，每行前面会带上终端的 4 空格左边距，粘进 GitHub `Write` 框后整篇变成代码块，`##` 和表格全部渲染失败。定稿后必须单独写一个 0 缩进、无外层包装的 `PR_BODY.md` 文件，从编辑器全选复制，并点 `Preview` 检查。
2. **单 Commit 超 72 字符自动截断坑**：分支只有 1 个 commit 且 commit 标题较长时，GitHub 网页提 PR 会自动把标题框末尾截断成 `…`，并把后半截单词和 commit 备注塞进描述框。填表时务必先全选清空标题框和描述框，提交后再看一眼页面顶部大标题末尾有没有 `…`。
3. **企业组织禁用第三方 OAuth CLI 写权限坑**：当目标组织（如 `jd-opensource`）开启了第三方 OAuth 应用限制，`gh pr create` 和 `gh api -X PATCH` 都会报错拦截，但浏览器第一方网页登录态可正常提交和编辑。遇到该报错时，推好个人 Fork 分支后走网页端提交，并确认左侧 `base repository` 指向目标主仓库而非个人 Fork。
