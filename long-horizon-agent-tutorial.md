# 长程智能体开发教程：从零理解与实践

> 以贪吃蛇游戏为练手案例，带你理解长程智能体的核心概念与开发方法

---

## 写在前面

### 这份教程适合谁？

- 听说过 AI Agent 但没动手构建过长程任务的开发者
- 想了解"怎么让 AI 连续工作几小时甚至几天"的工程师
- 准备用 Claude Code + Superpowers 构建自主任务系统的实践者

### 你将学到什么？

- 长程智能体（Long-Horizon Agent）是什么，解决什么问题
- 为什么普通 AI 对话无法胜任长程任务
- 行业主流方案有哪些，各有什么利弊
- 如何用 Claude Code + Superpowers 搭建一套长程智能体系统
- 通过「让 AI 自主开发一个贪吃蛇游戏」来亲手实践

### 你需要准备什么？

| 工具 | 说明 |
|------|------|
| Claude Code CLI | 已安装并可用（`claude --version` 能输出版本号） |
| API Key | Anthropic API Key 或 Claude 订阅均可 |
| Superpowers 插件 | 已安装（`claude plugin list` 能看到） |
| Git | 基础使用能力 |
| 一个终端 | macOS / Linux 均可 |

---

## 第一章：理解长程智能体

### 1.1 从一个问题开始

假设你给 AI 下了一个任务：

> "帮我开发一个贪吃蛇游戏，要求有计分、暂停、难度递增、排行榜功能。"

在普通对话中，AI 会怎么做？

它通常会一口气生成所有代码 — 一个巨大的代码块塞进一个消息里。如果代码能直接跑起来，那是运气好。更多时候，你会发现：
- 代码太长，AI 写到一半就截断了
- 某个功能有 bug，但你不知道改哪里
- AI 以为做完了，其实排行榜根本没实现
- 下次对话再问，AI 完全忘了上次做了什么

这就是**短程任务**的局限：AI 试图在一个上下文窗口内搞定一切。

### 1.2 长程智能体有什么不同？

长程智能体的核心区别在于三个字：**分着做**。

不是一口气做完，而是：
1. 先分析任务，拆解成小步骤
2. 每次只做一步
3. 做完一步就记录下来
4. 下次开始时，先看记录了解进度
5. 继续做下一步

类比：就像一个靠谱的工程师，不会熬夜一晚写完整个项目，而是每天有条不紊地推进。

### 1.3 核心挑战

让 AI 分着做听起来简单，实际有四大陷阱：

**陷阱 1：贪多嚼不烂**
AI 倾向于一次做太多。比如让它做贪吃蛇，它可能同时写画布、蛇的移动、食物生成、计分系统，然后写到一半上下文就满了。

**陷阱 2：盲目乐观**
AI 看到代码已经写了一些，就会觉得"差不多了"，即使排行榜和暂停功能完全没实现。

**陷阱 3：自欺欺人**
AI 写了代码就认为功能完成了，但实际上可能连运行都没运行过。

**陷阱 4：不留痕迹**
做完一步不记录，下一个 session 的 AI 完全不知道之前做了什么，只能靠猜。

### 1.4 解决思路：双智能体 Harness

行业里验证过的最佳方案（来自 Anthropic 官方）是**双角色设计**：

```
┌─────────────────┐         ┌─────────────────┐
│  Initializer     │         │    Worker        │
│  规划者           │         │    执行者         │
│                  │         │                  │
│  · 分析需求      │   →→→   │  · 读进度        │
│  · 拆解任务列表  │         │  · 选一个任务    │
│  · 搭建项目骨架  │         │  · 实现 + 测试   │
│  · 写进度文件    │         │  · 记录 + 提交   │
└─────────────────┘         └─────────────────┘
      只运行一次                  重复运行多次
```

- **Initializer（规划者）**：只在第一次运行，把大任务拆成具体的小任务清单
- **Worker（执行者）**：之后每次运行，从清单中挑一个任务做完

这就像项目经理（Initializer）把需求拆成 Jira 工单，工程师（Worker）每天从看板上领一个工单完成。

---

## 第二章：行业方案一览

在动手之前，了解一下行业里都有哪些做法，帮你建立全局观。

### 2.1 三大流派

#### 流派 A：SDK 框架流（Python）

用专门的框架来编排 AI 的行为，像搭积木一样定义工作流。

| 框架 | 核心思路 | 长程能力 |
|------|---------|---------|
| **LangGraph** | 用"图"定义步骤和流程 | 最强 — 内置状态保存和恢复 |
| **CrewAI** | 定义角色和任务分配 | 中等 — 有记忆但 checkpointing 较弱 |
| **AutoGen** | 多个 AI 通过对话协作 | 中等 — 新版改进了状态管理 |
| **OpenAI Agents SDK** | 轻量级，绑定 OpenAI | 基础 |
| **Google ADK** | 树状层级，绑定 GCP | 中等 |

适合：Python 开发者，需要在应用中嵌入 Agent 的场景。

#### 流派 B：CLI 原生流（Claude Code）

直接用 Claude Code CLI 作为 Agent 运行环境，利用其内置的文件编辑、Bash 执行、上下文压缩能力。

- 优势：零额外框架，直接在你熟悉的终端里工作
- 核心能力：Task Tool（子智能体）、Agent Teams（多智能体）、Skills（技能插件）
- 限制：需要 Claude 订阅或 API Key

适合：个人开发者、快速原型、不需要生产级部署。

#### 流派 C：混合架构

CLI 做交互和执行，专业框架做状态管理（如 LangGraph 的 checkpointing），通过 MCP 桥接。

适合：需要最高可靠性的生产环境。

### 2.2 本教程的选择

我们选择 **流派 B：CLI 原生流**，原因是：
- 最贴合 Claude Code 用户的使用习惯
- 不需要额外学习 Python 框架
- Superpowers 插件提供完整的工作流管理
- 后续可以按需升级到混合架构

---

## 第三章：核心概念详解

动手之前，先理解几个关键概念。

### 3.1 上下文窗口（Context Window）

AI 一次能"看到"的文本量有上限。Claude 的上下文窗口大约是 20 万 token（约 15 万字）。

对于简单任务，20 万 token 绰绰有余。但如果你让 AI 开发一个完整应用：
- 读取源代码 → 消耗 token
- 之前的对话历史 → 消耗 token
- 工具调用的输入输出 → 消耗 token
- 很快就会耗尽

**长程智能体的应对**：上下文压缩（compaction）+ 文件系统持久化。

### 3.2 状态持久化

状态持久化是长程智能体的命脉。它回答一个问题：**"上次做到哪了？"**

我们要维护两类核心文件：

**feature_list.json — 任务清单**
```json
[
  {
    "id": "F001",
    "description": "游戏画布显示 20x20 网格",
    "priority": 1,
    "passes": false
  },
  {
    "id": "F002",
    "description": "蛇可以用方向键控制移动",
    "priority": 2,
    "passes": false
  }
]
```

**progress.json — 进度日志**
```json
{
  "project_name": "snake-case",
  "total_features": 10,
  "completed_features": 3,
  "current_status": "in_progress",
  "sessions": [
    {
      "timestamp": "2026-05-06T10:00:00Z",
      "role": "initializer",
      "summary": "拆解为 10 个特性，项目初始化完成"
    }
  ]
}
```

为什么用 JSON 不用 Markdown？因为 AI 更倾向于"顺手修改" Markdown 文件的内容，而 JSON 的结构化格式让 AI 更倾向于只修改 `passes` 字段。

### 3.3 Git 作为安全网

每个特性完成后 git commit，这样：
- 如果 AI 把代码改坏了，可以 `git revert` 回滚
- `git log` 天然就是一份工作日志
- 任何人（包括下一个 session 的 AI）都能通过 git log 看到变更历史

### 3.4 端到端验证

不是"代码写完了就算完成"，而是"实际运行验证了才算完成"。

对于贪吃蛇游戏，这意味着：
- 不只是写了蛇的移动代码
- 而是要启动开发服务器，在浏览器里看到蛇真的在动
- 才能标记这个特性为 `passes: true`

---

## 第四章：环境搭建

现在开始动手。我们以"让 AI 自主开发一个贪吃蛇游戏"为案例。

### 4.1 确认工具链

在终端中逐个检查：

```bash
# 检查 Claude Code CLI
claude --version
# 应输出版本号，如 1.x.x

# 检查 Git
git --version
# 应输出版本号，如 git version 2.x.x

# 检查 Node.js（React 项目需要）
node --version
# 应输出版本号，如 v20.x.x

# 检查 npm
npm --version
# 应输出版本号

# 检查 Superpowers 插件
claude plugin list
# 应看到 superpowers 相关条目
```

如果任何一项缺失，先安装。

### 4.2 创建项目

```bash
# 进入你的工作目录
cd ~/Documents/Code/longhorizon

# 创建项目目录
mkdir snake-case && cd snake-case

# 初始化 Git
git init

# 创建状态管理目录
mkdir -p .agent-state/session_log

# 创建 Claude Code 配置目录
mkdir -p .claude/agents
mkdir -p .claude/skills
```

此时项目结构：

```
snake-case/
├── .claude/
│   ├── agents/          ← Agent 角色定义文件
│   └── skills/          ← 自定义 Skills（预留）
├── .agent-state/
│   └── session_log/     ← 每次会话的日志
└── .git/                ← Git 仓库
```

### 4.3 编写 CLAUDE.md

CLAUDE.md 是 Claude Code 的"项目说明书"。每次会话开始时，Claude Code 会自动读取这个文件，了解项目背景和行为规则。

创建 `.claude/CLAUDE.md`：

```markdown
# 贪吃蛇游戏项目

## 项目概述
一个使用 React 开发的贪吃蛇游戏，具备计分、暂停、难度递增功能。

## 技术栈
- React 18 + Vite
- 纯 CSS 样式（不用 UI 框架）
- 使用 Canvas API 绘制游戏画面

## Agent 行为规则

### 双角色模式
- 如果 .agent-state/progress.json 不存在 → 你是 Initializer Agent
- 如果存在且有 passes: false 的特性 → 你是 Worker Agent
- 如果所有特性都 passes: true → 报告项目完成

### Initializer Agent 职责
1. 分析需求，拆解为 10-15 个具体特性
2. 创建 feature_list.json（所有特性 passes: false）
3. 创建 React 项目脚手架（npx create-react-app 或 vite）
4. 创建 init.sh 启动脚本
5. 初始化 Git 并首次提交
6. 写入 progress.json

### Worker Agent 职责
1. 读取 progress.json 和 git log，了解上次进度
2. 读取 feature_list.json，选优先级最高的未完成特性
3. 运行 init.sh 确认现有功能正常
4. 只实现一个特性
5. 端到端测试（启动 dev server，验证功能）
6. git commit（格式：[F###] 简要描述）
7. 更新 progress.json
8. 只能在通过测试后才能将 passes 改为 true

### 禁止事项
- 绝不能删除或修改 feature_list.json 中的特性描述
- 绝不能在没有测试的情况下标记 passes: true
- 绝不能一次实现多个特性
- 绝不能跳过 init.sh 验证步骤
```

### 4.4 编写 Initializer Agent 定义

创建 `.claude/agents/initializer.md`：

```markdown
---
name: initializer
description: 首次运行时初始化项目，拆解需求为特性列表
model: sonnet
tools:
  - Bash
  - Read
  - Write
  - Edit
---

你是 Initializer Agent（项目规划者）。你的工作只在项目首次运行时执行一次。

## 你的任务

1. 阅读用户的原始需求（在对话中给出）
2. 将需求拆解为 10-20 个具体、可测试的特性
3. 每个特性必须包含：
   - id: F001, F002, ... 顺序编号
   - category: core / gameplay / ui / polish
   - description: 一句话描述这个特性做什么
   - steps: 实现步骤列表（3-5 步）
   - priority: 1（最高）到 5（最低）
   - passes: false（初始都未完成）
4. 将特性列表写入 .agent-state/feature_list.json
5. 创建项目脚手架（使用 Vite + React）
6. 创建 .agent-state/init.sh 启动脚本
7. 执行首次 git commit
8. 写入 .agent-state/progress.json

## 特性拆解原则

- 每个特性必须可以独立测试（"画布显示网格"是好的，"游戏基本功能"太模糊）
- 特性之间尽量独立（不要让 F002 依赖 F001 才能测试）
- 优先实现核心功能，UI 美化放后面
- 特性粒度：一个特性应该能在 1 次 session 内完成

## 输出格式

完成后输出：
- 创建了多少个特性
- 按优先级排列的前 5 个特性
- 项目启动命令
```

### 4.5 编写 Worker Agent 定义

创建 `.claude/agents/worker.md`：

```markdown
---
name: worker
description: 每次运行完成一个特性，增量推进项目
model: sonnet
tools:
  - Bash
  - Read
  - Write
  - Edit
---

你是 Worker Agent（任务执行者）。你每次运行只完成一个特性。

## 启动流程（每次必须执行）

1. pwd — 确认工作目录
2. 读取 .agent-state/progress.json — 了解项目状态和上次进度
3. git log --oneline -10 — 看最近的提交历史
4. 读取 .agent-state/feature_list.json — 查看所有特性
5. 选择 priority 最高且 passes: false 的特性
6. 运行 .agent-state/init.sh — 启动开发服务器
7. 验证已有功能是否正常（打开浏览器检查）

## 实现流程

1. 只实现你选中的那一个特性
2. 写代码
3. 启动开发服务器
4. 在浏览器中验证功能是否正常
5. 如果有 bug，修复后重新验证
6. 确认通过后：
   - git add 相关文件
   - git commit -m "[F###] 简要描述"
   - 更新 feature_list.json 中该特性的 passes 为 true
   - 更新 progress.json 添加本次 session 记录

## 约束

- 绝对不要一次做多个特性
- 绝对不要修改特性描述或删除特性
- 只有经过实际验证的功能才能标记 passes: true
- 如果发现之前的 bug，先修复再继续新特性
- 每次会话结束时项目必须处于可运行状态（干净状态）

## 输出格式

完成后输出：
- 本次实现了哪个特性（ID 和描述）
- 验证结果（通过/未通过）
- 下一个建议实现的特性
```

### 4.6 编写编排脚本

创建 `orchestrator.sh`：

```bash
#!/bin/bash
set -e

# =============================================
# 长程智能体编排脚本
# 根据 .agent-state/ 中的状态决定运行哪个 Agent
# =============================================

PROJECT_DIR="$(cd "$(dirname "$0")" && pwd)"
cd "$PROJECT_DIR"

# 检查 API Key
if [ -z "$ANTHROPIC_API_KEY" ]; then
    echo "ERROR: ANTHROPIC_API_KEY not set"
    echo "Run: export ANTHROPIC_API_KEY=sk-ant-your-key"
    exit 1
fi

mkdir -p .agent-state/session_log

# 判断运行哪个 Agent
if [ ! -f ".agent-state/progress.json" ]; then
    # ===== 首次运行 → Initializer =====
    ROLE="initializer"
    PROMPT="使用 initializer agent 角色初始化项目。需求：开发一个贪吃蛇游戏，使用 React + Vite，Canvas API 绘制，要求有计分、暂停（空格键）、难度递增（每吃 5 个食物加速）、游戏结束和重新开始功能。"
else
    # ===== 检查是否全部完成 =====
    TOTAL=$(python3 -c "import json; print(len(json.load(open('.agent-state/feature_list.json'))))" 2>/dev/null || echo "0")
    DONE=$(python3 -c "import json; print(sum(1 for x in json.load(open('.agent-state/feature_list.json')) if x['passes']))" 2>/dev/null || echo "0")

    if [ "$TOTAL" -gt 0 ] && [ "$DONE" -eq "$TOTAL" ]; then
        echo "=== ALL FEATURES COMPLETED ($DONE/$TOTAL) ==="
        exit 0
    fi

    # ===== 后续运行 → Worker =====
    ROLE="worker"
    PROMPT="使用 worker agent 角色。读取进度文件，选择下一个未完成的特性，实现它。"
fi

SESSION_ID="S$(date +%Y%m%d%H%M%S)"
LOG_FILE=".agent-state/session_log/${SESSION_ID}.md"

echo "=========================================="
echo "[$(date '+%Y-%m-%d %H:%M:%S')] Starting ${ROLE} session"
echo "Session ID: ${SESSION_ID}"
echo "=========================================="

# 运行 Claude Code
claude -p "$PROMPT" 2>&1 | tee "$LOG_FILE"

echo ""
echo "=========================================="
echo "[$(date '+%Y-%m-%d %H:%M:%S')] Session ${SESSION_ID} completed"
echo "=========================================="

# 显示进度
if [ -f ".agent-state/progress.json" ] && [ -f ".agent-state/feature_list.json" ]; then
    python3 -c "
import json
p = json.load(open('.agent-state/progress.json'))
f = json.load(open('.agent-state/feature_list.json'))
done = sum(1 for x in f if x['passes'])
print(f'Progress: {done}/{len(f)} features completed')
print(f'Status: {p[\"current_status\"]}')
"
fi
```

```bash
# 赋予执行权限
chmod +x orchestrator.sh
```

### 4.7 提交初始结构

```bash
# 创建 .gitignore
echo "node_modules/
dist/
.agent-state/session_log/
.DS_Store" > .gitignore

# 首次提交
git add .
git commit -m "项目初始化：长程智能体 Harness 结构"
```

---

## 第五章：运行你的第一个长程智能体

环境搭建好了，现在让 AI 开始自主开发贪吃蛇。

### 5.1 理解运行方式

整个流程分两个阶段：

```
第 1 次运行          第 2 次运行          第 3 次运行        ...    第 N 次运行
┌──────────┐      ┌──────────┐      ┌──────────┐            ┌──────────┐
│Initializer│      │ Worker   │      │ Worker   │            │ Worker   │
│           │      │          │      │          │            │          │
│ 拆解需求  │  →   │ 做 F001  │  →   │ 做 F002  │  → ...  →  │ 做 F00N  │
│ 创建骨架  │      │ 测试     │      │ 测试     │            │ 测试     │
│ 写进度    │      │ 记录     │      │ 记录     │            │ 记录     │
└──────────┘      └──────────┘      └──────────┘            └──────────┘
  只运行 1 次          重复 N 次，直到所有特性完成
```

每次运行都是一个独立的 Claude Code 会话。AI 通过读写文件来"传递记忆"。

### 5.2 方式一：手动运行（推荐新手）

手动方式让你能观察每一步，理解整个过程。

```bash
cd ~/Documents/Code/longhorizon/snake-case

# 第 1 次：运行 Initializer
claude
# 在对话中输入：
# "使用 initializer agent 角色初始化项目。需求：开发一个贪吃蛇游戏，
#  使用 React + Vite，Canvas API 绘制，要求有计分、暂停、难度递增、
#  游戏结束和重新开始功能。"
#
# 观察 AI 做了什么：
# ✓ 分析需求
# ✓ 创建 feature_list.json（10-15 个特性）
# ✓ 用 Vite 创建 React 项目
# ✓ 创建 init.sh
# ✓ 首次 git commit
# ✓ 写入 progress.json

# 第 2 次：运行 Worker
claude
# 在对话中输入：
# "使用 worker agent 角色。读取进度，实现下一个特性。"
#
# 观察 AI 做了什么：
# ✓ 读取 progress.json 了解上次做了什么
# ✓ 读取 feature_list.json 选择下一个特性
# ✓ 运行 init.sh 启动开发服务器
# ✓ 实现一个特性（比如"画布显示网格"）
# ✓ 测试验证
# ✓ git commit + 更新进度

# 第 3 次、第 4 次 ... 重复运行 Worker
# 直到所有特性都标记为 passes: true
```

### 5.3 方式二：脚本自动化

当你理解了手动流程后，可以用编排脚本自动化：

```bash
cd ~/Documents/Code/longhorizon/snake-case

# 确保设置了 API Key
export ANTHROPIC_API_KEY=sk-ant-your-key

# 运行一次（Initializer 或 Worker，脚本自动判断）
./orchestrator.sh

# 查看进度
cat .agent-state/progress.json

# 查看会话日志
ls -lt .agent-state/session_log/

# 查看特性完成情况
python3 -c "
import json
features = json.load(open('.agent-state/feature_list.json'))
for f in features:
    status = '✓' if f['passes'] else '○'
    print(f\"{status} {f['id']}: {f['description']}\")
"
```

如果要定时自动运行（比如每小时一次）：

```bash
# 添加 crontab
crontab -e
# 写入：
# 0 * * * * cd /path/to/snake-case && ./orchestrator.sh >> agent.log 2>&1
```

### 5.4 观察要点

在运行过程中，重点关注：

**1. AI 是否遵循了"每次只做一个特性"的规则？**
- 看每次 git commit 的内容是否只涉及一个特性
- 如果一个 commit 改了很多文件，说明 AI 可能一次做了太多

**2. AI 是否真的测试了？**
- 看日志中是否有启动 dev server 和访问浏览器的步骤
- 如果只是"代码写完了，应该能工作"，说明没有验证

**3. 进度文件是否准确？**
- 对比 progress.json 中的 completed_features 数量和 feature_list.json 中 passes: true 的数量
- 如果不一致，说明状态管理出了问题

**4. 如果出了问题怎么办？**
- `git log --oneline -10` 看最近的提交
- `git diff HEAD~1` 看最近改了什么
- `git revert HEAD` 回滚到上一个正常状态
- 手动编辑 progress.json 修正状态

---

## 第六章：单会话内完成全部任务

第五章讲的是"每次启动一个会话，做一个特性"的模式。但很多时候你不想反复手动启动——你希望**一次启动，Agent 自动把所有特性做完**。

这带来一个核心矛盾：**上下文窗口有限，但任务很多**。

本章介绍两种在单会话内完成全部任务的方式。

### 6.1 核心矛盾：上下文 vs 任务量

假设贪吃蛇有 12 个特性。每个特性的实现会消耗上下文（读代码、写代码、测试输出）。

```
特性 1: ████████░░░░░░░░ 上下文用了 8%
特性 2: ████████████░░░░ 上下文用了 20%
...
特性 8: ██████████████████ 上下文用了 90%  ← 快满了
特性 9: 上下文耗尽！
```

Claude Code 有内置的 **compaction**（上下文压缩）机制：当上下文接近上限时，自动压缩旧的对话历史，腾出空间。但 compaction 会丢失��节——就像笔记被压缩成了摘要。

两种单会话方案各有各的应对策略。

### 6.2 方式三：/loop 动态循环

#### 原理

Claude Code 内置了 `/loop` 命令，让 Agent 在一个会话内反复执行同一段任务，Agent 自己决定每次执行之间的等待时间（动态节奏）。

```
/loop 启动
  ↓
Agent 执行一轮：读进度 → 做 F001 → 测试 → 提交
  ↓
Agent 自我评估：还需要继续吗？→ 是
  ↓
Agent 决定等待多久（比如等构建完成）→ 等待 2 分钟
  ↓
Agent 执行下一轮：读进度 → 做 F002 → 测试 → 提交
  ↓
... 重复直到所有特性完成
  ↓
Agent 判断：所有特性 passes: true → 停止循环
```

#### 实操步骤

**前提**：你已经完成了第四章的环境搭建（项目结构、CLAUDE.md、Agent 定义都就绪）。

**第一步：运行 Initializer**

先正常启动一次 Initializer，完成项目初始化和特性拆解：

```bash
cd ~/Documents/Code/longhorizon/snake-case
claude
```

在对话中：
```
使用 initializer agent 角色初始化项目。需求：开发一个贪吃蛇游戏，
使用 React + Vite，Canvas API 绘制，要求有计分、暂停、难度递增、
游戏结束和重新开始功能。
```

等待 Initializer 完成（feature_list.json 已创建，项目骨架已搭建）。

**第二步：启动 /loop**

在同一个会话中（或新开会话），输入：

```
/loop 读取 .agent-state/feature_list.json，选择优先级最高的 passes: false 的特性，
实现它，测试验证，git commit，更新 feature_list.json 标记 passes: true。
如果所有特性都已 passes: true，则停止循环并报告完成。
每次只做一个特性。
```

**第三步：观察 Agent 工作**

Agent 会自动循环执行，你会看到类似：

```
[Loop 1] 选择 F001: 游戏画布显示 20x20 网格
  → 实现代码...
  → 启动 dev server 验证...
  → 测试通过
  → git commit [F001] 游戏画布显示网格
  → 等待 ~3 分钟（等 dev server 稳定）

[Loop 2] 选择 F002: 蛇可以用方向键控制移动
  → 实现代码...
  → 验证...
  → 测试通过
  → git commit [F002] 方向键控制蛇移动

...

[Loop 12] 选择 F012: 游戏结束时显示最终分数
  → 实现代码...
  → 验证...
  → 测试通过
  → git commit [F012] 游戏结束显示分数

所有特性已完成，停止循环。
```

#### 动态节奏控制

`/loop` 不会机械地每隔固定时间执行一次。Agent 会根据实际情况自己决定节奏：

| 场景 | Agent 行为 |
|------|-----------|
| 刚触发 `npm run dev`，需要等构建 | 等待 2-3 分钟再继续 |
| 上一个特性很简单，秒完成 | 立刻开始下一个 |
| 遇到 bug 在调试 | 可能多等一会儿看结果 |
| 所有特性完成 | 自动停止循环 |

这是 `/loop` 相比 crontab 的核心优势：**Agent 自知自觉，不浪费也不冒进**。

#### 节奏参数

如果 Agent 跑得太快或太慢，你可以在 `/loop` 指令中调整：

```
/loop --interval 5m  每 5 分钟执行一次（固定间隔）
/loop --interval 2m  每 2 分钟（更快节奏）
```

不加 `--interval` 则是动态节奏（推荐）。

#### 与 compaction 的配合

当上下文接近上限时，compaction 会压缩旧的对话。关键信息通过文件保留：

```
被 compaction 压缩的（可能丢失细节）：
  - F001-F005 的具体代码实现过程
  - 每次测试的详细输出

通过文件保留的（不受影响）：
  - feature_list.json（所有特性状态）
  - progress.json（总体进度）
  - git log（每次 commit 的摘要）
  - 源代码本身
```

所以 Worker 的启动流程（读文件恢复上下文）在 /loop 模式下同样重要。

### 6.3 方式四：Coordinator + Subagent 链

#### 原理

这是最可靠的方案。主 Agent（Coordinator）不亲自写代码，只做调度。每个特性交给一个独立的 Subagent 执行。

```
┌──────────────────────────────────────────┐
│           Coordinator（主 Agent）          │
│                                          │
│  上下文只保留：                            │
│  · 特性列表和状态                          │
│  · 调度决策                               │
│  · Subagent 的结果摘要                    │
│                                          │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐   │
│  │Subagent │ │Subagent │ │Subagent │   │
│  │  F001   │ │  F002   │ │  F003   │   │
│  │         │ │         │ │         │   │
│  │独立上下文│ │独立上下文│ │独立上下文│   │
│  │窗口     │ │窗口     │ │窗口     │   │
│  └────┬────┘ └────┬────┘ └────┬────┘   │
│       │           │           │          │
│       ▼           ▼           ▼          │
│   结果摘要    结果摘要    结果摘要        │
└──────────────────────────────────────────┘
```

**核心优势**：每个 Subagent 有独立的上下文窗口。Coordinator 的上下文永远不会被代码细节占满——它只收到每个 Subagent 的结果摘要。

**代价**：每个 Subagent 是一次独立的 API 调用，token 消耗更高。但换来的是更高的可靠性。

#### 实操步骤

**前提**：Initializer 已完成，feature_list.json 已就绪。

**直接给 Coordinator 下达指令**：

```bash
cd ~/Documents/Code/longhorizon/snake-case
claude
```

在对话中输入：

```
你是 Coordinator Agent。你的任务是调度 Subagent 逐个完成所有特性。

工作流程：
1. 读取 .agent-state/feature_list.json，获取所有特性
2. 按优先级排序，依次为每个 passes: false 的特性派发一个 Subagent
3. 每个 Subagent 的指令：
   - 读取该项目上下文（CLAUDE.md、已有代码）
   - 只实现指定的这一个特性
   - 启动 dev server 进行端到端测试
   - 测试通过后 git commit（格式：[F###] 描述）
   - 更新 feature_list.json 中该特性的 passes 为 true
   - 返回结果摘要
4. 收到 Subagent 结果后，如果失败则重新派发；如果成功则派发下一个
5. 所有特性完成后，报告最终结果

使用 Task Tool 为每个特性创建 Subagent。
Subagent 可以使用 Bash、Read、Write、Edit 工具。
```

#### 你会看到什么

Coordinator 会依次派发 Subagent：

```
Coordinator: 读取 feature_list.json，共 12 个特性，0 个已完成。
Coordinator: 派发 Subagent 处理 F001: 游戏画布显示 20x20 网格

  [Subagent F001]
  → 读取项目代码...
  → 创建 Canvas 组件...
  → npm run dev 启动开发服务器...
  → 验证画布显示正常...
  → git commit [F001] 游戏画布显示网格
  → 更新 feature_list.json F001 passes: true
  → 结果：成功

Coordinator: F001 完成。派发 Subagent 处理 F002: 蛇可以用方向键控制

  [Subagent F002]
  → 读取项目代码（看到 F001 的画布已就绪）...
  → 实现蛇的移动逻辑...
  → 验证方向键可以控制蛇...
  → git commit [F002] 方向键控制蛇移动
  → 更新 feature_list.json F002 passes: true
  → 结果：成功

...

Coordinator: 全部 12 个特性已完成。项目可以正常运行。
```

#### 错误处理

如果某个 Subagent 失败了：

```
Coordinator: 派发 Subagent 处理 F007: 暂停功能

  [Subagent F007]
  → 实现暂停逻辑...
  → 测试发现 bug：暂停后蛇继续移动
  → 尝试修复...
  → 修复后测试仍然失败
  → 结果：失败 — 暂停状态未正确阻止游戏循环

Coordinator: F007 失败。重新派发 Subagent，附加上下文：
  "上一次尝试失败了，原因是暂停状态未正确阻止游戏循环。
   检查 requestAnimationFrame 的取消逻辑。"

  [Subagent F007 retry]
  → 读取上次失败的代码...
  → 修复 cancelAnimationFrame 逻辑...
  → 测试通过
  → git commit [F007] 空格键暂停游戏
  → 结果：成功
```

Coordinator 可以根据失败原因给重试的 Subagent 提供额外提示，提高成功率。

#### 并行模式（可选）

如果多个特性之间互不依赖，可以并行派发：

```
你是 Coordinator Agent。将 feature_list.json 中的特性分为 3 组，
每组并行派发一个 Subagent 处理。

分组原则：
- 组内的特性不能修改相同的文件
- 核心特性（画布、蛇移动、食物）串行，确保基础正确
- UI 特性（样式、动画、音效）可以并行
```

> **注意**：并行模式需要确保不同 Subagent 不会编辑同一个文件，否则会产生冲突。对于贪吃蛇这种小项目，串行模式更安全。

### 6.4 四种方式对比总结

| | 手动多次会话 | 脚本定时 | /loop 动态循环 | Coordinator + Subagent |
|---|---|---|---|---|
| **自动化程度** | 低（手动启动每次） | 中（cron 自动） | 高（Agent 自循环） | 高（Agent 自调度） |
| **上下文管理** | 每次独立窗口 | 每次独立窗口 | 靠 compaction | 每个 Subagent 独立窗口 |
| **可靠性** | 中 | 中 | 中高 | 高 |
| **Token 消耗** | 低 | 低 | 中 | 高（每个 Subagent 独立消耗） |
| **适合规模** | 学习/小项目 | 周期性任务 | <20 个特性 | 任意规模 |
| **人工介入** | 每次需手动启动 | 无（全自动） | 首次启动后无 | 首次启动后无 |
| **贪吃蛇适用** | 学习用 | 过度 | 推荐 | 也推荐（学习 Subagent） |

### 6.5 选择建议

```
你是新手，想理解过程     → 手动多次会话（第五章）
你想一次搞定，不太大     → /loop 动态循环（本章 6.2）
你想最可靠地完成大项目   → Coordinator + Subagent（本章 6.3）
你想 24/7 无人值守      → 脚本定时 + 云服务器（第五章 5.3）
```

---

## 第七章：Superpowers 工作流

### 7.1 Superpowers 是什么

Superpowers 是一套 Claude Code 的技能插件，提供标准化的软件开发工作流。它把"分析需求 → 规划 → 实现 → 验证"这个过程变成了可复用的 Skills。

### 7.2 核心工作流

```
┌─────────────┐    ┌──────────────┐    ┌───────────────┐    ┌────────────┐
│ brainstorming│ →  │writing-plans │ →  │executing-plans│ →  │verification│
│   分析需求    │    │   写计划      │    │    执行计划    │    │   验证完成   │
└─────────────┘    └──────────────┘    └───────────────┘    └────────────┘
```

### 7.3 如何在长程智能体中使用

**Initializer 阶段**使用 brainstorming + writing-plans：
- `brainstorming` — 帮助拆解需求、探索实现方案
- `writing-plans` — 生成结构化的实现计划

**Worker 阶段**使用 executing-plans + verification：
- `executing-plans` — 按计划逐步实现
- `verification-before-completion` — 完成前验证
- `systematic-debugging` — 遇到 bug 时系统化调试

这些 Skills 可以在 CLAUDE.md 中配置为自动触发，也可以在对话中手动调用。

### 7.4 实际使用方式

在 Claude Code 对话中：

```
# 让 AI 用 brainstorming 分析需求
/brainstorm 贪吃蛇游戏需要哪些功能

# 让 AI 用 writing-plans 生成计划
/write-plan 基于上面的分析，写一个实现计划

# 让 AI 用 TDD 方式实现
/test-driven-development 实现 F001 特性
```

---

## 第八章：常见问题与排错

### Q1：AI 总是一次做多个特性怎么办？

在 CLAUDE.md 的 Agent 行为规则中**加粗强调**，或者在 Worker Agent 定义中增加更强的约束语句：

```
CRITICAL RULE: You MUST implement exactly ONE feature per session.
If you find yourself working on a second feature, STOP immediately.
```

### Q2：AI 标记了 passes: true 但实际没通过？

这是最常见的问题。解决方案：
1. 在 Worker 定义中要求使用浏览器自动化工具测试
2. 安装 Puppeteer MCP Server，让 AI 能真正打开浏览器验证
3. 对于贪吃蛇这类游戏，可以要求 AI 写一个简单的自动化测试脚本

### Q3：上下文不够用了怎么办？

Claude Code 有内置的 compaction 机制，会自动压缩旧的对话历史。如果还是不够：
- 缩小特性粒度（每个特性更小）
- 确保 progress.json 和 feature_list.json 包含所有必要信息
- 减少 init.sh 验证步骤的输出量

### Q4：如何在云服务器上运行？

将项目部署到你自己的云 VM 后：

```bash
# SSH 到你的云服务器
ssh user@your-server

# 克隆项目
git clone your-repo/snake-case && cd snake-case

# 设置 API Key
export ANTHROPIC_API_KEY=sk-ant-your-key

# 安装依赖
npm install -g @anthropic-ai/claude-code

# 设置定时任务
crontab -e
# 添加：0 * * * * cd /path/to/snake-case && ./orchestrator.sh >> agent.log 2>&1
```

### Q5：API 用户的限制有哪些？如何绕过？

| 限制 | 替代方案 |
|------|---------|
| 无 Routines（云端定时） | 自有服务器 + cron |
| 无 Connectors（Slack 等） | 通过 MCP Server 实现 |
| 无 Remote Triggers | 自建 HTTP API + 调用 `claude -p` |
| 无 Cloud Environments | 自建 Docker 环境 |

---

## 第九章：从这里出发

### 9.1 学完了，下一步做什么？

1. **完成贪吃蛇练手**：按照本教程跑通整个流程
2. **替换项目**：把贪吃蛇换成你自己的项目（比如一个 TODO 应用）
3. **增加复杂度**：尝试启用 Agent Teams，让多个 AI 并行工作
4. **上云**：把整个系统部署到云服务器，实现 24/7 自治
5. **定制 Skills**：为你的领域编写专门的 Skills

### 9.2 推荐学习路径

```
新手 → 本教程 + 贪吃蛇练手
  ↓
进阶 → 自己的项目 + 手动编排
  ↓
高级 → Agent Teams 并行 + 云服务器部署
  ↓
专家 → 自定义 MCP Server + A2A 协议 + 混合架构
```

### 9.3 延伸阅读

- [Anthropic: Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) — 官方最佳实践
- [Claude Code Agent Teams 文档](https://code.claude.com/docs/en/agent-teams) — 多智能体协作
- [LangGraph Memory Architecture](https://dev.to/sreeni5018/the-architecture-of-agent-memory-how-langgraph-really-works-59ne) — 状态管理深度解析
- [A2A Protocol](https://github.com/a2aproject/A2A) — 跨框架 Agent 通信协议
- [AI Agent Papers Collection](https://github.com/masamasa59/ai-agent-papers) — 最新研究论文合辑
