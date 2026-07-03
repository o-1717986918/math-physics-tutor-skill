# 高等数学 & 大学物理 智能辅导 Skill

面向高等数学和大学物理的 AI 辅导专家 —— 不止于答疑，而是把你的整个学习过程当作一个**项目**来管理。

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Claude%20Code%20%7C%20Cherry%20Studio-green.svg)]()

## 特性

- **7 种工作模式**：答疑求解 / 复习回顾 / 短板诊断 / 针对性训练 / 费曼检验 / 可视化辅助 / 文档导出
- **知识树追踪**：覆盖 高数 8 章 + 大物 10 章，130+ 个细化知识点
- **五级掌握度**：⬜未学习 → 🟥未掌握 → 🟨薄弱 → 🟩熟练 → 🟦精通
- **间隔复习**：双轨 Leitner 算法（标准/薄弱），自动推送最佳复习时机
- **费曼检验**：要求你用白话讲概念，真正做到"能教别人才算学会"
- **符号计算**：集成 SymPy，可对积分、极限、微分方程等进行解析推导
- **数值验证**：基于 SciPy/NumPy 的数值验证管线，分析方法解 vs 数值解
- **科学可视化**：Matplotlib 绑图 + Sci-Viz 出版级美化，支持 2D/3D/矢量场/方向场
- **文档导出**：一键生成 DOCX 学习报告 / 公式速查表 / 错题集 / PPTX 复习幻灯片

## 知识覆盖

| 学科 | 章节数 | 知识点数 |
|------|--------|----------|
| 高等数学 | 8 章 | 60+ |
| 大学物理 | 10 章 | 70+ |

**高数**：函数与极限 → 一元微分学 → 一元积分学 → 向量与空间解析几何 → 多元微分学 → 多元积分学 → 无穷级数 → 微分方程

**大物**：质点力学 → 刚体力学 → 热学 → 静电学 → 稳恒磁场 → 电磁感应 → 振动与波动 → 光学 → 相对论 → 量子物理

## 安装

### 前置依赖

```bash
pip install numpy scipy matplotlib sympy python-docx
```

### 安装 Skill

**方法一：Cherry Studio / Claude Code 市场安装**

搜索 `math-physics-tutor` 并一键安装。

**方法二：手动安装**

```bash
# 克隆仓库到 Skills 目录
git clone https://github.com/o-1717986918/math-physics-tutor-skill.git \
  "<Skills目录>/math-physics-tutor"
```

## 用法

直接在对话中用自然语言提问，Skill 会自动触发：

```
帮我算这道积分：∫(x²+1)/(x³+3x) dx
```

```
解释一下麦克斯韦方程组的物理含义
```

```
帮我复习多元微分这章的重点
```

### 斜杠命令

| 命令 | 功能 |
|------|------|
| `/solve <题目>` | 答疑求解 |
| `/review` | 间隔复习（自动推送到期知识点） |
| `/diagnose` | 短板诊断报告 |
| `/train` | 针对性训练（基于短板出题） |
| `/train exam` | 模拟考试模式 |
| `/train timed` | 限时训练 |
| `/feynman <知识点>` | 费曼检验 |
| `/visualize <概念>` | 可视化（函数图/矢量场/3D曲面） |
| `/export report` | 导出学习报告 (DOCX) |
| `/export formula-sheet <章节>` | 导出公式速查表 (DOCX) |
| `/export error-book` | 导出错题集 (DOCX) |
| `/export slides <章节>` | 导出复习 PPT (PPTX) |
| `/export notes <范围>` | 导出学习笔记 (MD) |
| `/progress` | 查看学习进度与知识树 |
| `/config` | 修改学习档案配置 |

## 工作模式详解

### 1. 答疑求解 (solve)
收到你的学科问题后，不是直接给答案，而是：
1. 分类 & 知识点映射 → 2. 已知-未知分析 → 3. 策略选择 → 4. 分步求解 → 5. 验证反思 → 6. **追问检验**（让你自己回答，确认真懂） → 7. 知识归档

### 2. 复习回顾 (review)
基于 Leitner 间隔重复算法，自动计算每个知识点的最佳复习时间，按优先级推送。答对进入下一间隔，答错重置。

### 3. 短板诊断 (diagnose)
统计分析你的提问记录和错误模式，从 4 个维度分析：掌握度分布、错误分类、知识断层、时间趋势。

### 4. 针对性训练 (train)
基于诊断结果，从薄弱知识点出发，递进出题：概念辨析(L1) → 基础计算(L2) → 综合应用(L3) → 拓展挑战(L4)。

### 5. 费曼检验 (feynman)
"如果你不能用简单的话讲清楚，说明你还没真懂。" —— 要求你用白话解释概念，不能套公式，不能背定义。

### 6. 可视化辅助 (visualize)
用 SymPy + Matplotlib 生成函数图、3D 曲面、矢量场、方向场等，生成后带着你读图理解。

### 7. 文档导出 (export)
利用 python-docx 和 OOXML 操作，导出格式规范的 DOCX/PPTX 文档。

## 学习数据存储

所有个人学习数据保存在 `~/.math-physics-tutor/`：

```
~/.math-physics-tutor/
├── project.md          # 项目总览：目标、进度、统计
├── knowledge-tree.md   # 知识树：掌握状态 + 复习时间
├── config.md           # 学习档案：阶段、目标、偏好
├── weaknesses.md       # 薄弱环节追踪
├── sessions/           # 学习会话记录
├── questions/          # 按知识点归档的提问
├── visualizations/     # 生成的绑图
└── exports/            # 导出的文档
```

## 项目结构

```
math-physics-tutor/
├── SKILL.md                        # Skill 定义与核心指令
├── knowledge-taxonomy.md           # 知识树分类体系
├── modes/                          # 7 种工作模式
│   ├── solve.md
│   ├── review.md
│   ├── diagnose.md
│   ├── train.md
│   ├── visualize.md
│   └── export.md
├── references/                     # 内嵌能力参考
│   ├── sympy/                      # 符号计算
│   ├── matplotlib/                 # 科学绑图
│   ├── sci-viz/                    # 出版级美化
│   ├── numerical/                  # 数值验证
│   ├── docx/                       # 文档生成
│   ├── project-structure.md
│   └── report-structure.md
├── scripts/                        # 工具脚本
│   ├── document.py                 # DOCX 文档生成
│   ├── utilities.py                # 通用工具
│   ├── plot_template.py            # 绑图模板
│   ├── style_presets.py            # 样式预设
│   └── figure_export.py            # 图表导出
└── assets/                         # 样式文件
    ├── color_palettes.py
    ├── publication.mplstyle
    ├── presentation.mplstyle
    └── nature.mplstyle
```

## 适用场景

- 高数/大物日常答疑辅导
- 期中期末考试备考复习
- 考研数学/物理基础巩固
- 知识体系梳理与查漏补缺
- 概念深度理解（费曼学习法）

## 不适用场景

- 中学数学物理（初中/高中）
- 编程代码问题
- 化学、生物、经济学等其他学科
- 纯粹的闲聊

## License

MIT © Math-Physics-Tutor Contributors
