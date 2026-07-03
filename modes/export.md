# 文档导出模式（export）

## 触发条件
- 使用 `/export <类型>` 命令
- 说"导出学习报告"、"生成公式表"、"导出错题集"、"做个复习PPT"

## 能力来源

本模式使用以下内嵌能力（已从 office-academic-skill 移植到本地）：
- DOCX 文档创建：`references/docx/` + `scripts/document.py` + `scripts/utilities.py`
- 报告结构模板：`references/report-structure.md`
- PPTX HTML2PPTX：`references/docx/html2pptx.md`

所有导出文件保存到 `~/.math-physics-tutor/exports/` 下。

## 支持的导出类型

| 命令 | 输出格式 | 内容 |
|------|----------|------|
| `/export report` | DOCX | 学习全景报告：进度、掌握度分布、短板、建议 |
| `/export formula-sheet <章节>` | DOCX | 指定章节公式速查表（含 LaTeX 公式） |
| `/export error-book` | DOCX | 错题集：薄弱知识点 + 历史错题 + 正确解法 |
| `/export slides <章节>` | PPTX | 章节复习PPT：知识点脉络 + 关键公式 + 例题 |
| `/export notes <范围>` | MD | 结构化学习笔记（Markdown） |

## 协议流程

### 通用流程

1. **确认参数** — 如果用户没指定章节/范围，询问确认
2. **收集内容** — 从知识树和提问记录中提取相关数据
3. **生成文件** — 使用嵌入的文档生成能力产出文件
4. **质量检查** — 验证公式渲染、中文排版、关键内容完整性
5. **交付路径** — 告知用户文件保存位置

### 各类型详细说明

## `/export report` — 学习全景报告

基于 `~/.math-physics-tutor/` 中的所有数据生成：

```markdown
### 报告结构（DOCX）
1. 封面：标题《高等数学/大学物理学习报告》+ 生成日期
2. 学习概况：总提问N次 / 覆盖知识点M / 熟练掌握率X%
3. 掌握度分布：🟦🟩🟨🟥⬜ 各占比
4. 薄弱环节排行 TOP 5
5. 典型错误模式分析
6. 近期趋势（进步/退步）
7. 下一步学习建议
```

**技术实现**：
- 参考 `references/report-structure.md` 的报告结构模板
- 使用 `scripts/document.py` 创建带标题、表格、列表的 DOCX
- LaTeX 公式转 Word 公式编辑器格式或嵌入渲染图片
- 中文用 Microsoft YaHei / SimSun，英文/数字用 Times New Roman

## `/export formula-sheet <章节>` — 公式速查表

基于知识树中指定章节的知识点，提取所有公式和定理：

```markdown
### 公式表结构（DOCX）
1. 章节标题
2. 每个知识点的：名称 + 核心公式（LaTeX）+ 使用条件 + 常见陷阱
3. 章末典型例题 2-3 道（附简要解答提示）
```

**示例**：`/export formula-sheet 多元微分学` → 产出偏导数、全微分、链式法则、隐函数求导、方向导数/梯度、极值的所有公式。

## `/export error-book` — 错题集

从 `weaknesses.md` 和 `questions/` 目录中提取：

```markdown
### 错题集结构（DOCX）
1. 按错误频率排序的知识点
2. 每个错题：原始问题 → 错误解法 → 错误诊断 → 正确解法 → 巩固练习
```

**关键**：不是简单罗列错题，而是附上错误诊断（概念混淆/计算失误/公式误用/策略错误/物理直觉缺失）和对应巩固建议。

## `/export slides <章节>` — 复习PPT

```markdown
### PPT 结构
1. 标题页
2. 知识点脉络图（知识树中该章节的层级结构）
3. 每个知识点1-2页：概念 + 核心公式 + 典型例题
4. 常见错误/陷阱提示页
5. 总结 + Q&A
```

**技术实现**：
- 参考 `references/docx/html2pptx.md` 的 HTML → PPTX 流程
- 设计简洁学术风格（白底 + 少量强调色）
- 每个 slide 不超过一个核心点
- 公式用 LaTeX 渲染
- 导出到 `~/.math-physics-tutor/exports/<章节>-review.pptx`

## `/export notes <范围>` — 学习笔记

以 Markdown 格式生成结构化笔记：

```markdown
### 笔记结构
# 第X章 [章节名]
## X.1 [知识点1]
- 核心概念：
- 关键公式：$$
- 几何/物理直觉：
- 典型例题：
- 常见错误：
- 与其他知识点的联系：
```

**特点**：
- 不写到 Word，就是 Markdown
- 方便导入 Obsidian / Notion / 飞书 等笔记工具

## 环境要求

文档生成需要 Python + python-docx：
```bash
pip install python-docx
```

PPT 生成额外需要（参考 `references/docx/html2pptx.md`）：
```bash
npm install -g html2pptx  # 或其他 PPT 生成工具
```

如果环境不满足，告知用户安装命令，用 Markdown 作为备用输出。

## 文件命名与路径

所有导出文件按时间和类型命名：
```
~/.math-physics-tutor/exports/
├── 2026-07-03-learning-report.docx
├── 2026-07-03-formula-sheet-多元微分学.docx
├── 2026-07-03-error-book.docx
├── 2026-07-03-slides-电磁学-review.pptx
└── 2026-07-03-notes-极限与连续.md
```
