# resume-coach

一个 Claude Code skill：把你的简历当作上下文，做 mock interview、简历打磨、面试复盘——并把每次 mock 的弱点累积下来，下次复问。

## 为什么不是 ChatGPT 网页端就够了

- **简历常驻**：每次进来不用重传，直接读本地 `resume.tex` / `.md` / `.pdf`
- **transcript 常驻**：历次 mock 的提问、回答、你被问倒的点都存在本地
- **弱点累积**：被问倒的点打 tag，下次 mock 优先复问；polish 简历时反向引用这些 tag 给出 A 级建议
- **隐私**：你的简历、回答、薪资期望、内部信息全都在本地，不上云

## 三种模式

| 触发关键词 | 模式 | 做什么 |
|---|---|---|
| `mock interview` / `面试我` / `练面试` | **interview** | 基于简历出题，逐题问 + 追问 + 打 weakness tag |
| `polish` / `改简历` / `打磨简历` | **polish** | 写 `resume.draft.{ext}` 到原文件旁，每条建议标 A 级（来自 mock 历史）或 B 级（通用启发） |
| `debrief` / `面试历史` / `我练得怎么样` | **debrief** | 列最近 mock、统计高频弱点、扫描"从没被问过的简历点" |

## 安装

```bash
# 1. clone 到 Claude Code skills 目录
git clone https://github.com/<your-username>/resume-coach.git ~/.claude/skills/resume-coach

# 2. 把简历放进去（任选一种）
cp ~/path/to/your/resume.tex ~/.claude/skills/resume-coach/resume/
# 或者就放在 cwd 里，skill 会按 cwd → resume/ 顺序找

# 3. 在 Claude Code 里触发
# 输入：面试我
```

Windows 下路径是 `%USERPROFILE%\.claude\skills\resume-coach\`。

## 文件结构

```
resume-coach/
├── SKILL.md          ← skill 本体（全部逻辑，纯 prompt）
├── resume/           ← 你放简历的地方（gitignore，不会被 push）
├── sessions/         ← 历次 mock transcript（gitignore）
└── state/
    └── weaknesses.md ← 弱点累积（gitignore）
```

`sessions/` `state/` `resume/` 三个目录都在 `.gitignore` 里——这是隐私边界，不要去掉。

## 关键不变量

skill 内置 5 条硬约束：

1. 永不覆盖原始简历（polish 只写 `resume.draft.{ext}`）
2. 永不替你 git commit
3. 每条 polish 建议必须标 A/B 级
4. 面试题必须挂在简历具体 bullet 上（禁止"你最大的缺点"这种通用题）
5. 中文简历用中文，英文简历用英文

## 支持的简历格式

- `.md` — 直接读
- `.tex` — 直接读（不解析，让 LLM 看懂语义结构）
- `.pdf` — 需要本地装 `pdftotext`（poppler / Xpdf）

## License

MIT
