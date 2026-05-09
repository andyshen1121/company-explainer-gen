# company-explainer-gen

一个 Claude **Skill**，用来生成"读懂 XX 公司"风格的单文件 HTML 深度解读页。输入一家上市公司，输出一份杂志式长文 + 数据可视化的网页，专门写给"没听过这家公司、但想花 10 分钟弄明白它"的读者。

## 它能做什么

给定任意一家上市公司，自动完成：

1. **研究** — 联网搜集创始人故事、业务模式、最新财报、护城河、风险点
2. **结构化** — 按 5 个章节组织内容（创始故事 / 它在做什么 / 怎么赚钱 / 护城河 / 前景与风险）
3. **生成** — 输出一份单文件 HTML，无 JS 依赖，纯 CSS 图表，开箱即看

输出特点：

- 编辑部杂志风：暖色奶油底 + 衬线大标题 + Mono 数字
- 含 hero、时间线、产品卡、纯 CSS 柱状图、护城河强度徽章、风险清单、深色 verdict 总结
- 响应式，手机和桌面都好看
- 中英文皆可，跟随用户对话语言

## 文件结构

```
.
├── SKILL.md                       # Skill 定义（触发条件 + workflow）
├── references/
│   └── template-guide.md          # 完整设计系统：字体、配色、组件库、CSS 模板
└── example-pltr.html              # 一个完整产出样例：读懂 Palantir
```

## 怎么用

### 在 Claude Code / Claude Desktop 中安装

把这个仓库 clone 到你本地的 skills 目录：

```bash
# Claude Code 用户级 skill 目录
git clone https://github.com/<your-name>/company-explainer-gen ~/.claude/skills/company-explainer-gen
```

或者放到项目级 `.claude/skills/` 下也行。

### 触发方式

直接用自然语言告诉 Claude，下面这类话都会触发这个 skill：

- "帮我做一个读懂 Palantir 的 HTML"
- "生成一个公司介绍页面，目标公司 NVDA"
- "make a page like the PLTR one, for SNOW"
- "做一个 XX 公司的深度解读"

Claude 会自动联网调研 → 组织内容 → 生成 `{ticker}-explainer.html`。

### 自定义

你可以在请求时附加要求，例如：

- **加章节**：「再加一个估值分析章节」
- **改风格**：「改成深色模板」「更偏数据少叙事」
- **指定语言**：「用英文写」

如果你已经有现成的研究材料，直接把材料丢给 Claude 并说"按这个 skill 的模板生成一份"，会跳过调研直接出页面。

## 样例展示

仓库里的 `example-pltr.html` 是给 **Palantir (PLTR)** 生成的完整样例。在浏览器里打开就能看：

- 暗色 Hero + 4 个核心数字（市值 / 增速 / 现金 / 成立年份）
- 5 个章节带编号 eyebrow + 衬线大标题
- PayPal 黑帮的故事 + 创始时间线
- 4 张产品卡（Gotham / Foundry / Apollo / AIP）
- Q1 收入构成纯 CSS 柱状图
- 4 条护城河带 STRONG/MEDIUM 强度徽章
- 5 项风险带高/中等图标
- 深色 verdict 总结 box

直接 `open example-pltr.html` 就能预览效果。

## 设计原则

写给"聪明但不懂这家公司的朋友"。所以：

- 先讲故事，再上数据
- 用类比把抽象概念落地（"如果说 NVIDIA 卖 AI 时代的电力，Palantir 卖的就是电网"）
- 每段写到能停就停，不堆数据
- 最后必须给一个**诚实**的 verdict——不吹不黑

完整的设计系统、配色变量、组件代码模板见 [`references/template-guide.md`](references/template-guide.md)。

## License

MIT
