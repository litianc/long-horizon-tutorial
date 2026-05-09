# 高级教程：Issue 驱动的自治 Agent

> 让 Claude Code 自动监控 GitHub Issue、实现修复、测试通过后提交 PR

---

## 写在前面

### 这份教程讲什么？

基础教程教会了 Agent 如何拆解和执行任务。这份高级教程向前迈一步：**让 Agent 自主运转一个完整的开发流水线**。

```
用户提交 Issue → Agent 自动发现 → 实现���复 → 跑测试 → 提交 PR → 等待人工 Review
```

你不需要每天盯着 Issue 列表手动分配。Agent 会替你巡逻、处理、交付。

### 前置要求

| 条件 | 说明 |
|------|------|
| 完成基础教程 | 理解双智能体 Harness、状态持久化等概念 |
| GitHub 仓库 | 贪吃蛇项目已推送到 GitHub |
| `gh` CLI | GitHub 官方命令行工具，已登录（`gh auth status` 通过） |
| Claude Code CLI | 已配置 API Key |
| 测试框架 | 项目中有可运行的测试（如 Vitest） |

### 你将得到什么？

- 一套标准化的 Issue 模板，让 Agent 能准确理解问题
- 一个自动监控脚本，轮询 GitHub 发现新 Issue
- 一个自动处理流程：Agent 实现修复 → 跑测试 → 创建 PR
- 完整的标签状态机，追踪每个 Issue 的处理进度

---

## 第一章：整体架构

### 1.1 工作流全景

```
┌──────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────┐     ┌──────────┐
│  用户     │     │  Monitor     │     │  Processor   │     │  Tester  │     │  PR      │
│  提交     │ ──→ │  监控脚本     │ ──→ │  Claude Code │ ──→ │  自动    │ ──→ │  创建    │
│  Issue   │     │  轮询 GitHub │     │  实现修复     │     │  测试    │     │  PR      │
└──────────┘     └──────────────┘     └──────────────┘     └──────────┘     └──────────┘
                        │                     │                    │               │
                        ▼                     ▼                    ▼               ▼
                  Issue 标签流转:
                  🟡 pending → 🔵 in-progress → 🟢 testing → ✅ ready-for-review
                                                                     │
                                                              人工 Review
                                                              Approve → Merge
```

### 1.2 标签状态机

用 GitHub Labels 追踪 Issue 的处理状态：

| 标签 | 颜色 | 含义 | 谁设置 |
|------|------|------|--------|
| `bug` | 红色 | Bug 报告 | 用户提交时选择 |
| `feature` | 蓝色 | 功能请求 | 用户提交时选择 |
| `claude-pending` | 黄色 | 等待 Agent 处理 | Monitor 脚本自动打 |
| `claude-in-progress` | 紫色 | Agent 正在处理 | Processor 开始时打 |
| `claude-testing` | 青色 | 正在跑测试 | 测试阶段打 |
| `claude-ready-for-review` | 绿色 | PR 已创建，等人 Review | PR 创建后打 |
| `claude-failed` | 红色 | Agent 处理失败 | 失败时打 |
| `claude-skipped` | 灰色 | Agent 跳过（需要人工） | 无法自动处理时打 |

流转规则：

```
新 Issue → claude-pending
    ↓
Monitor 发现 → claude-in-progress
    ↓
Processor 实现 → claude-testing
    ↓
测试通过 → claude-ready-for-review（同时创建 PR）
测试失败 → 回到 claude-in-progress（重试，最多 3 次）
3 次都失败 → claude-failed
```

### 1.3 分支策略

每个 Issue 对应一个独立分支：

```
main
  ├── fix/issue-1-fix-canvas-rendering     ← Issue #1
  ├── feat/issue-2-add-scoreboard          ← Issue #2
  └── fix/issue-3-snake-direction-bug      ← Issue #3
```

命名规则：
- Bug 修复：`fix/issue-{number}-{简短描述}`
- 功能请求：`feat/issue-{number}-{简短描述}`

---

## 第二章：项目准备

### 2.1 推送贪吃蛇到 GitHub

如果贪吃蛇项目还没有推送到 GitHub：

```bash
cd ~/Documents/Code/longhorizon/snake-case

# 在 GitHub 上创建仓库
gh repo create snake-case --public --source=. --push

# 验证
gh repo view --web
```

### 2.2 添加测试框架

Agent 处理 Issue 后需要跑测试来验证。如果你的贪吃蛇项目还没有测试：

```bash
cd ~/Documents/Code/longhorizon/snake-case

# 安装 Vitest
npm install -D vitest @testing-library/react @testing-library/jest-dom jsdom

# 创建测试配置 vite.config.js（如果用 Vite）
```

在 `package.json` 中添加测试命令：

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "test": "vitest run",
    "test:watch": "vitest"
  }
}
```

创建一个基础测试文件 `src/App.test.jsx`：

```jsx
import { describe, it, expect } from 'vitest';

describe('基础验证', () => {
  it('项目可以正常导入', () => {
    // 确保测试基础设施可用
    expect(true).toBe(true);
  });
});
```

```bash
# 验证测试可以运行
npm test
```

### 2.3 创建 GitHub Labels

```bash
# 创建标签
gh label create "claude-pending" --color "FBBD23" --description "等待 Claude Agent 处理"
gh label create "claude-in-progress" --color "8957E5" --description "Claude Agent 正在处理"
gh label create "claude-testing" --color "1B9C85" --description "正在跑测试"
gh label create "claude-ready-for-review" --color "2DA44E" --description "PR 已创建，等待 Review"
gh label create "claude-failed" --color "CF222E" --description "Agent 处理失败，需要人工介入"
gh label create "claude-skipped" --color "6E7781" --description "Agent 跳过，需要人工处理"
```

### 2.4 创建工作目录

```bash
cd ~/Documents/Code/longhorizon/snake-case

# 创建自动化脚本目录
mkdir -p scripts

# 创建日志目录
mkdir -p .agent-state/automation-log
```

---

## 第三章：Issue 模板设计

### 3.1 为什么需要模板？

Agent 需要**结构化的信息**才能准确理解问题。自由格式的 Issue 描述往往缺少关键信息：

```
# 差的 Issue
"蛇不动了"

# 好的 Issue
"Bug: 按下方向键后蛇不移动
 复现步骤：1. 启动游戏 2. 按右箭头 3. 蛇不动
 期望：蛇向右移动
 实际：蛇停在原地
 截图：..."
```

Issue 模板引导用户填写结构化信息，让 Agent 能直接理解"做什么"。

### 3.2 Bug 报告模板

创建 `.github/ISSUE_TEMPLATE/bug_report.yml`：

```yaml
name: Bug 报告
description: 报告一个 Bug，Claude Agent 会自动处理
labels: ["bug", "claude-pending"]
body:
  - type: textarea
    id: description
    attributes:
      label: 问题描述
      description: 简要描述你遇到的 Bug
      placeholder: "例如：游戏暂停后按空格无法恢复"
    validations:
      required: true

  - type: textarea
    id: steps
    attributes:
      label: 复现步骤
      description: 你是怎么触发这个 Bug 的？
      placeholder: |
        1. 启动游戏
        2. 按空格键暂停
        3. 再按空格键
      value: |
        1.
        2.
        3.
    validations:
      required: true

  - type: textarea
    id: expected
    attributes:
      label: 期望行为
      description: 你期望发生什么？
      placeholder: "例如：游戏应该恢复运行"
    validations:
      required: true

  - type: textarea
    id: actual
    attributes:
      label: 实际行为
      description: 实际发生了什么？
      placeholder: "例如：游戏保持暂停状态，无法恢复"
    validations:
      required: true

  - type: textarea
    id: files
    attributes:
      label: 相关文件（可选）
      description: 你认为哪些文件可能与这个 Bug 相关？
      placeholder: "例如：src/hooks/useGameLoop.js"
    validations:
      required: false

  - type: textarea
    id: additional
    attributes:
      label: 补充信息
      description: 截图、控制台错误信息等
    validations:
      required: false
```

### 3.3 功能请求模板

创建 `.github/ISSUE_TEMPLATE/feature_request.yml`：

```yaml
name: 功能请求
description: 请求一个新功能，Claude Agent 会自动实现
labels: ["feature", "claude-pending"]
body:
  - type: textarea
    id: description
    attributes:
      label: 功能描述
      description: 你希望添加什么功能？
      placeholder: "例如：游戏结束后显示历史最高分"
    validations:
      required: true

  - type: textarea
    id: acceptance
    attributes:
      label: 验收标准
      description: 怎样算"做完了"？列出可验证的条件
      placeholder: |
        - 游戏结束时显示当前分数和历史最高分
        - 最高分保存在 localStorage
        - 刷新页面后最高分仍然保留
      value: |
        -
        -
    validations:
      required: true

  - type: textarea
    id: implementation
    attributes:
      label: 实现思路（可选）
      description: 你觉得应该怎么实现？给 Agent 一些提示
      placeholder: "例如：在 src/components/GameOverModal.jsx 中添加分数展示"
    validations:
      required: false

  - type: textarea
    id: files
    attributes:
      label: 涉及文件（可选）
      description: 你认为需要修改哪些文件？
      placeholder: "例如：src/components/GameOverModal.jsx, src/hooks/useScore.js"
    validations:
      required: false

  - type: dropdown
    id: priority
    attributes:
      label: 优先级
      description: 你认为这个功能有多重要？
      options:
        - P2 - 正常
        - P1 - 重要
        - P3 - 低优先级
      default: 0
    validations:
      required: true
```

### 3.4 禁止空白 Issue

创建 `.github/ISSUE_TEMPLATE/config.yml`：

```yaml
blank_issue_enabled: false
contact_links:
  - name: 💬 讨论
    url: https://github.com/YOUR_USERNAME/snake-case/discussions
    about: 一般性讨论请使用 Discussions
```

### 3.5 提交模板

```bash
git add .github/
git commit -m "添加 Issue 模板：Bug 报告和功能请求"
git push
```

现在当用户点击 GitHub 仓库的 "New Issue" 时，会看到结构化的表单，填完自动打上 `claude-pending` 标签。

---

## 第四章：监控脚本

### 4.1 工作原理

监控脚本（Monitor）定期查询 GitHub，寻找标记为 `claude-pending` 的 Issue。

本章先实现**发现和标记**功能，确保 Monitor 能正确轮询和识别新 Issue。调用 Processor 的部分将在第五章创建 `processor.sh` 后整合。

```
每隔 N 分钟：
  查询 gh issue list --label claude-pending
  如果有结果：
    对每个 Issue：
      记录 Issue 信息
      打标签 claude-in-progress（移除 claude-pending）
      （处理逻辑在第五章接入）
```

### 4.2 完整脚本

创建 `scripts/monitor.sh`：

```bash
#!/bin/bash
set -euo pipefail

# =============================================
# Issue 监控脚本
# 轮询 GitHub，发现 claude-pending 的 Issue
# 第五章创建 processor.sh 后会整合处理逻辑
# =============================================

REPO_DIR="$(cd "$(dirname "$0")/.." && pwd)"
LOG_DIR="${REPO_DIR}/.agent-state/automation-log"
MAX_CONCURRENT=${MAX_CONCURRENT:-1}  # 同时处理的最大 Issue 数
POLL_INTERVAL=${POLL_INTERVAL:-300}  # 轮询间隔（秒），默认 5 分钟

mkdir -p "$LOG_DIR"

cd "$REPO_DIR"

echo "============================================"
echo "Issue Monitor 启动"
echo "仓库: $(git remote get-url origin)"
echo "轮询间隔: ${POLL_INTERVAL}s"
echo "最大并发: ${MAX_CONCURRENT}"
echo "============================================"

while true; do
    TIMESTAMP=$(date '+%Y-%m-%d %H:%M:%S')

    # 查询 claude-pending 的 Issue
    PENDING_ISSUES=$(gh issue list \
        --label "claude-pending" \
        --state open \
        --json number,title,labels,body \
        --limit 10 2>/dev/null || echo "[]")

    COUNT=$(echo "$PENDING_ISSUES" | python3 -c "
import sys, json
issues = json.load(sys.stdin)
print(len(issues))
" 2>/dev/null || echo "0")

    if [ "$COUNT" -eq 0 ]; then
        echo "[${TIMESTAMP}] 无待处理 Issue，${POLL_INTERVAL}s 后重试"
        sleep "$POLL_INTERVAL"
        continue
    fi

    echo "[${TIMESTAMP}] 发现 ${COUNT} 个待处理 Issue"

    # 列出发现的 Issue
    echo "$PENDING_ISSUES" | python3 -c "
import sys, json
issues = json.load(sys.stdin)
for i in issues:
    print(f\"  #{i['number']} - {i['title']}\")
"

    # 标记为 in-progress（处理逻辑将在第五章整合 processor.sh 后启用）
    echo "$PENDING_ISSUES" | python3 -c "
import sys, json
issues = json.load(sys.stdin)
for i in issues:
    print(f\"{i['number']}|||{i['title']}\")
" | while IFS='|||' read -r ISSUE_NUM ISSUE_TITLE; do
        echo ""
        echo "--- 发现 Issue #${ISSUE_NUM}: ${ISSUE_TITLE} ---"

        # 标记为 in-progress
        gh issue edit "$ISSUE_NUM" --add-label "claude-in-progress" --remove-label "claude-pending"
        gh issue comment "$ISSUE_NUM" --body "🤖 Claude Agent 已接管此 Issue，正在排队处理..."

        echo "Issue #${ISSUE_NUM} 已标记为 in-progress"
        # TODO: 第五章创建 processor.sh 后，在此处添加：
        # bash "${REPO_DIR}/scripts/processor.sh" "$ISSUE_NUM"
    done

    sleep "$POLL_INTERVAL"
done
```

### 4.3 测试监控脚本

先手动创建一个测试 Issue 验证监控能工作：

```bash
# 创建测试 Issue
gh issue create \
    --title "Bug: 测试 Issue 用于验证自动化流程" \
    --label "bug" \
    --label "claude-pending" \
    --body "这是一个测试 Issue，验证自动化流程是否正常。复现步骤：无需复现。期望：Agent 能正确识别并处理此 Issue。"

# 查询是否能被脚本发现
gh issue list --label "claude-pending" --state open

# 运行监控（前台，观察一次轮询后 Ctrl+C 退出）
cd ~/Documents/Code/longhorizon/snake-case
bash scripts/monitor.sh
# 看到 "发现 1 个待处理 Issue" 和 "已标记为 in-progress" 就说明监控正常
```

### 4.4 验证要点

确认以下行为正常后进入第五章：

- Monitor 能正确发现 `claude-pending` 的 Issue
- Issue 被自动标记为 `claude-in-progress`
- Issue 收到 Agent 的评论
- 无待处理 Issue 时正常等待

---

## 第五章：处理脚本

### 5.1 工作原理

Processor 脚本负责处理单个 Issue：

```
1. 读取 Issue 详情（标题、描述、标签）
2. 创建独立分支
3. 调用 Claude Code 实现修复
4. 跑测试
5. 测试通过 → 创建 PR
   测试失败 → 重试（最多 3 次）
```

### 5.2 完整脚本

创建 `scripts/processor.sh`：

```bash
#!/bin/bash
set -euo pipefail

# =============================================
# Issue 处理脚本
# 接收 Issue 编号，创建分支 → 实现 → 测试 → PR
# =============================================

ISSUE_NUM="$1"
REPO_DIR="$(cd "$(dirname "$0")/.." && pwd)"
MAX_RETRIES=${MAX_RETRIES:-3}

cd "$REPO_DIR"

echo "============================================"
echo "处理 Issue #${ISSUE_NUM}"
echo "============================================"

# ---- 1. 获取 Issue 详情 ----
ISSUE_DATA=$(gh issue view "$ISSUE_NUM" --json title,body,labels)
ISSUE_TITLE=$(echo "$ISSUE_DATA" | python3 -c "import sys,json; print(json.load(sys.stdin)['title'])")
ISSUE_BODY=$(echo "$ISSUE_DATA" | python3 -c "import sys,json; print(json.load(sys.stdin)['body'])")
ISSUE_TYPE=$(echo "$ISSUE_DATA" | python3 -c "
import sys, json
data = json.load(sys.stdin)
labels = [l['name'] for l in data['labels']]
title_lower = data['title'].lower()
if 'bug' in labels:
    print('bug')
elif 'feature' in labels or 'enhancement' in labels:
    print('feature')
elif any(w in title_lower for w in ['bug', '修复', '错误', '异常', '崩溃', '闪退', 'fix']):
    print('bug')
else:
    print('feature')
")

echo "标题: ${ISSUE_TITLE}"
echo "类型: ${ISSUE_TYPE}"

# ---- 2. 创建分支 ----
BRANCH_PREFIX="fix"
if [ "$ISSUE_TYPE" = "feature" ]; then
    BRANCH_PREFIX="feat"
fi

# 从 Issue 标题生成简短描述（中文标题可能生成空 slug，用 issue 编号兜底）
SLUG=$(echo "$ISSUE_TITLE" | tr '[:upper:]' '[:lower:]' \
    | sed 's/[^a-z0-9]/-/g' | sed 's/--*/-/g' | cut -c1-40 | sed 's/-$//')
if [ -z "$SLUG" ]; then
    SLUG="issue-${ISSUE_NUM}"
fi
BRANCH_NAME="${BRANCH_PREFIX}/issue-${ISSUE_NUM}-${SLUG}"

echo "分支: ${BRANCH_NAME}"

# 确保 main 是最新的
git fetch origin main
git checkout origin/main
git checkout -b "$BRANCH_NAME"

# ---- 3. 构建 Agent Prompt 并写入临时文件 ----
# 注意：不要直接把长 prompt 作为 claude -p 的参数
# Issue 内容可能包含引号、反引号等特殊字符，会导致参数解析出错
# 正确做法是写入临时文件，通过管道传给 claude

PROMPT_FILE=$(mktemp)
trap "rm -f $PROMPT_FILE" EXIT

if [ "$ISSUE_TYPE" = "bug" ]; then
    cat > "$PROMPT_FILE" <<PROMPT_EOF
你需要修复一个 Bug。

## Issue #${ISSUE_NUM}: ${ISSUE_TITLE}

## Bug 描述
${ISSUE_BODY}

## 你的任务
1. 阅读相关源代码，理解 Bug 的根因
2. 实现修复
3. 确保修复不会破坏现有功能
4. 如果项目有测试，确保现有测试仍然通过
5. 如果可以，为这个 Bug 添加一个回归测试

## 约束
- 只修改与 Bug 相关的文件，不要做无关的改动
- 保持代码风格一致
- 不要删除或跳过现有测试
PROMPT_EOF
else
    cat > "$PROMPT_FILE" <<PROMPT_EOF
你需要实现一个新功能。

## Issue #${ISSUE_NUM}: ${ISSUE_TITLE}

## 功能描述
${ISSUE_BODY}

## 你的任务
1. 阅读项目结构和现有代码
2. 实现该功能
3. 为新功能编写测试
4. 确保所有测试通过

## 约束
- 遵循现有的代码组织和风格
- 新文件放在合理的位置
- 不要修改与该功能无关的代码
PROMPT_EOF
fi

# ---- 4. 调用 Claude Code ----
gh issue comment "$ISSUE_NUM" --body "🤖 正在实现修复..."

RETRY_COUNT=0
SUCCESS=false

while [ "$RETRY_COUNT" -lt "$MAX_RETRIES" ]; do
    RETRY_COUNT=$((RETRY_COUNT + 1))
    echo ""
    echo "--- 尝试 ${RETRY_COUNT}/${MAX_RETRIES} ---"

    # 通过管道传递 prompt，避免长参数中的特殊字符导致解析出错
    if cat "$PROMPT_FILE" | claude -p --dangerously-skip-permissions 2>&1; then
        echo "Agent 执行完成"
    else
        echo "Agent 执行出错，继续检查..."
    fi

    # ---- 5. 检查是否有代码变更 ----
    if git diff --quiet && git diff --cached --quiet; then
        echo "Agent 没有产生代码变更"
        if [ "$RETRY_COUNT" -lt "$MAX_RETRIES" ]; then
            echo "重试..."
            continue
        fi
        # Agent 跳过（可能是需要人工处理的 Issue）
        gh issue edit "$ISSUE_NUM" \
            --add-label "claude-skipped" \
            --remove-label "claude-in-progress"
        gh issue comment "$ISSUE_NUM" --body "⚠️ Agent 无法自动处理此 Issue，已转人工处理。"
        git checkout main
        git branch -D "$BRANCH_NAME" 2>/dev/null || true
        exit 1
    fi

    # ---- 6. 提交变更 ----
    git add -A
    git commit -m "$(cat <<EOF
[${BRANCH_PREFIX} #${ISSUE_NUM}] ${ISSUE_TITLE}

Fixes #${ISSUE_NUM}
EOF
)"

    # ---- 7. 跑测试 ----
    echo "--- 跑测试 ---"
    gh issue edit "$ISSUE_NUM" \
        --add-label "claude-testing" \
        --remove-label "claude-in-progress"
    gh issue comment "$ISSUE_NUM" --body "🧪 正在跑测试..."

    if npm test 2>&1; then
        echo "测试通过"
        SUCCESS=true
        break
    else
        echo "测试失败（尝试 ${RETRY_COUNT}/${MAX_RETRIES}）"
        if [ "$RETRY_COUNT" -lt "$MAX_RETRIES" ]; then
            gh issue comment "$ISSUE_NUM" --body "❌ 测试未通过，Agent 正在重试... (${RETRY_COUNT}/${MAX_RETRIES})"
            # 让 Agent 再试一次修复测试
            echo "上次的代码变更导致测试失败。请查看测试输出，修复问题，确保所有测试通过。" | claude -p --dangerously-skip-permissions 2>&1 || true
        fi
    fi
done

if [ "$SUCCESS" = false ]; then
    echo "所有重试均失败"
    gh issue edit "$ISSUE_NUM" \
        --add-label "claude-failed" \
        --remove-label "claude-testing"
    gh issue comment "$ISSUE_NUM" --body "❌ Agent 尝试了 ${MAX_RETRIES} 次仍无法通过测试，已转人工处理。"
    git checkout main
    git branch -D "$BRANCH_NAME" 2>/dev/null || true
    exit 1
fi

# ---- 8. 推送并创建 PR ----
echo "--- 创建 PR ---"
git push -u origin "$BRANCH_NAME"

PR_BODY=$(cat <<EOF
## Summary
自动处理 Issue #${ISSUE_NUM}: ${ISSUE_TITLE}

## Changes
此 PR 由 Claude Agent 自动生成，修复了上述 Issue 中描述的问题。

## Test plan
- [x] 所有现有测试通过
- [x] Agent 已验证修复有效性

Fixes #${ISSUE_NUM}

---
🤖 Generated by Claude Agent
EOF
)

PR_URL=$(gh pr create \
    --title "[${BRANCH_PREFIX} #${ISSUE_NUM}] ${ISSUE_TITLE}" \
    --body "$PR_BODY" \
    --head "$BRANCH_NAME" \
    --base main)

echo "PR 已创建: ${PR_URL}"

# 更新 Issue 状态
gh issue edit "$ISSUE_NUM" \
    --add-label "claude-ready-for-review" \
    --remove-label "claude-testing"
gh issue comment "$ISSUE_NUM" --body "✅ 修复已完成，PR 已创建: ${PR_URL}

请 Review 后合并。"

echo "============================================"
echo "Issue #${ISSUE_NUM} 处理完成"
echo "PR: ${PR_URL}"
echo "============================================"
```

### 5.3 单独测试 Processor

```bash
# 手动创建一个简单的测试 Issue
ISSUE_NUM=$(gh issue create \
    --title "Bug: 游戏页面标题显示不正确" \
    --label "bug" \
    --body "## Bug 描述
页面标题显示为 'Vite + React' 而不是 '贪吃蛇游戏'

## 复现步骤
1. 启动游戏
2. 查看浏览器标签页标题

## 期望行为
标题应显示为 '贪吃蛇游戏'

## 实际行为
标题显示为 'Vite + React'" \
| grep -oE '[0-9]+$')

echo "创建了 Issue #${ISSUE_NUM}"

# 手动运行 Processor
cd ~/Documents/Code/longhorizon/snake-case
bash scripts/processor.sh "$ISSUE_NUM"

# 观察：
# ✓ 创建了分支 fix/issue-N-...
# ✓ Agent 修改了 index.html 的 title
# ✓ 跑了测试
# ✓ 创建了 PR
# ✓ Issue 被标记为 claude-ready-for-review
```

### 5.4 整合 Monitor 和 Processor

`processor.sh` 测试通过后，用整合版替换第四章的 `monitor.sh`。整合版在发现 Issue 后直接调用 `processor.sh` 处理，无需手动干预。

用以下内容覆盖 `scripts/monitor.sh`：

```bash
#!/bin/bash
set -euo pipefail

# =============================================
# Issue 监控脚本（整合版）
# 发现 claude-pending 的 Issue 后调用 processor.sh 处理
# =============================================

REPO_DIR="$(cd "$(dirname "$0")/.." && pwd)"
LOG_DIR="${REPO_DIR}/.agent-state/automation-log"
MAX_CONCURRENT=${MAX_CONCURRENT:-1}
POLL_INTERVAL=${POLL_INTERVAL:-300}

mkdir -p "$LOG_DIR"

cd "$REPO_DIR"

echo "============================================"
echo "Issue Monitor 启动"
echo "仓库: $(git remote get-url origin)"
echo "轮询间隔: ${POLL_INTERVAL}s"
echo "最大并发: ${MAX_CONCURRENT}"
echo "============================================"

while true; do
    TIMESTAMP=$(date '+%Y-%m-%d %H:%M:%S')

    # 查询 claude-pending 的 Issue
    PENDING_ISSUES=$(gh issue list \
        --label "claude-pending" \
        --state open \
        --json number,title,labels,body \
        --limit 10 2>/dev/null || echo "[]")

    COUNT=$(echo "$PENDING_ISSUES" | python3 -c "
import sys, json
issues = json.load(sys.stdin)
print(len(issues))
" 2>/dev/null || echo "0")

    if [ "$COUNT" -eq 0 ]; then
        echo "[${TIMESTAMP}] 无待处理 Issue，${POLL_INTERVAL}s 后重试"
        sleep "$POLL_INTERVAL"
        continue
    fi

    echo "[${TIMESTAMP}] 发现 ${COUNT} 个待处理 Issue"

    # 处理每个 Issue（调用 Processor）
    echo "$PENDING_ISSUES" | python3 -c "
import sys, json
issues = json.load(sys.stdin)
for i in issues:
    print(f\"{i['number']}|||{i['title']}\")
" | while IFS='|||' read -r ISSUE_NUM ISSUE_TITLE; do
        echo ""
        echo "--- 处理 Issue #${ISSUE_NUM}: ${ISSUE_TITLE} ---"

        # 标记为 in-progress
        gh issue edit "$ISSUE_NUM" --add-label "claude-in-progress" --remove-label "claude-pending"
        gh issue comment "$ISSUE_NUM" --body "🤖 Claude Agent 已接管此 Issue，正在分析..."

        # 调用 Processor
        LOG_FILE="${LOG_DIR}/issue-${ISSUE_NUM}-$(date +%Y%m%d%H%M%S).log"
        if bash "${REPO_DIR}/scripts/processor.sh" "$ISSUE_NUM" > "$LOG_FILE" 2>&1; then
            echo "Issue #${ISSUE_NUM} 处理成功"
        else
            echo "Issue #${ISSUE_NUM} 处理失败，查看日志: ${LOG_FILE}"
            gh issue edit "$ISSUE_NUM" --add-label "claude-failed" --remove-label "claude-in-progress"
            gh issue comment "$ISSUE_NUM" --body "❌ Claude Agent 处理失败，已转人工处理。日志见 \`${LOG_FILE}\`"
        fi
    done

    sleep "$POLL_INTERVAL"
done
```

相比第四章的简化版，关键变化是 while 循环内多了调用 `processor.sh` 和处理成功/失败的逻辑。整合后提交：

```bash
git add scripts/monitor.sh scripts/processor.sh
git commit -m "添加 Issue 自动化处理：Monitor + Processor"
```

---

## 第六章：CLAUDE.md 增强配置

### 6.1 为 Issue 处理添加规则

在项目的 `.claude/CLAUDE.md` 中追加以下内容：

```markdown
## Issue 处理规则

当你的任务是处理 GitHub Issue 时，遵守以下规则：

### 通用规则
- 仔细阅读 Issue 的完整描述，理解用户遇到的问题
- 如果 Issue 中提到了相关文件，优先阅读这些文件
- 如果 Issue 中有"实现思路"或"涉及文件"，参考这些信息

### Bug 修复
- 先复现 Bug（按照 Issue 中的复现步骤）
- 找到根因后再修复，不要猜测
- 修复要精确：只改需要改的地方
- 添加回归测试防止 Bug 再次出现

### 功能实现
- 先阅读现有代码理解架构
- 按照验收标准逐条实现
- 为新功能编写测试
- 保持与现有代码风格一致

### 代码变更规范
- 不要做与 Issue 无关的改动
- 不要修改 lint/format 配置
- 不要添加新的依赖（除非 Issue 明确要求）
- git commit message 格式：[fix/feat #N] 简要描述
```

### 6.2 创建 Issue 处理专用 Agent

创建 `.claude/agents/issue-fixer.md`：

```markdown
---
name: issue-fixer
description: 处理 GitHub Issue 的专用 Agent
model: sonnet
tools:
  - Bash
  - Read
  - Write
  - Edit
---

你是 Issue Fixer Agent。你被派发来处理一个 GitHub Issue。

## 工作流程

### 第一步：理解问题
1. 阅读 Issue 描述（已在 prompt 中给出）
2. 如果提到了相关文件，先阅读这些文件
3. 如果有复现步骤，尝试复现

### 第二步：定位根因
1. 阅读相关代码
2. 理解数据流和控制流
3. 确认 Bug 的根因（不是表面现象）

### 第三步：实现修复
1. 只修改必要的文件
2. 保持代码风格一致
3. 不做无关改动

### 第四步：验证
1. 确保修复解决了 Issue 中描述的问题
2. 确保没有引入新问题
3. 如果项目有测试，运行 `npm test` 确保通过
4. 如果可以，添加新的测试覆盖修复

## 输出
完成后，简要说明：
- 根因是什么
- 你做了什么修复
- 如何验证修复有效
```

---

## 第七章：完整运行

### 7.1 启动整个系统

现在所有组件都已就位，启动自动化流水线：

```bash
cd ~/Documents/Code/longhorizon/snake-case

# 方式一：前台运行（观察日志）
bash scripts/monitor.sh

# 方式二：后台运行
nohup bash scripts/monitor.sh > .agent-state/automation-log/monitor.log 2>&1 &

# 方式三：用 tmux（推荐，可以随时 attach 查看）
tmux new -s agent-monitor -d "bash scripts/monitor.sh"
# 随时查看：tmux attach -t agent-monitor
```

### 7.2 提交一个真实的 Issue 来测试

在浏览器中打开 GitHub 仓库，点击 "New Issue"，选择 "Bug 报告"，填写：

```
问题描述：蛇可以反向移动导致立即死亡
复现步骤：
  1. 启动游戏
  2. 蛇向右移动时立刻按左箭头
  3. 蛇头碰到自己的身体，游戏结束
期望行为：蛇不应该能够 180 度掉头，应该忽略反向输入
实际行为：蛇直接掉头导致撞到自己游戏结束
```

然后在本地观察：

```bash
# 如果 Monitor 正在运行，等 5 分钟它会自动发现
# 如果想立刻测试，手动运行 Processor：
ISSUE_NUM=$(gh issue list --label claude-pending --json number --limit 1 | python3 -c "import sys,json; print(json.load(sys.stdin)[0]['number'])")
bash scripts/processor.sh "$ISSUE_NUM"

# 观察整个流程：
# 1. Issue 被标记为 claude-in-progress
# 2. 创建了分支 fix/issue-N-...
# 3. Agent 实现了防反向移动的逻辑
# 4. 跑测试 → 通过
# 5. 推送分支 + 创建 PR
# 6. Issue 被标记为 claude-ready-for-review
# 7. Issue 收到评论：PR 已创建
```

### 7.3 审查和合并

```bash
# 查看 Agent 创建的 PR
gh pr list --label "claude-ready-for-review"

# 在浏览器中审查
gh pr view --web

# 检查代码变更
gh pr diff

# 满意后合并
gh pr merge --squash

# Issue 会自动关闭（因为 PR 中有 Fixes #N）
```

---

## 第八章：进阶技巧

### 8.1 过滤规则：哪些 Issue 让 Agent 处理

不是所有 Issue 都适合 Agent 自动处理。可以在 Monitor 脚本中添加过滤：

```bash
# 在 monitor.sh 中，获取 Issue 后添加过滤逻辑
# 通过 Issue 中的特定标签或关键词判断

# Agent 可以自动处理的：
#   - 明确的 Bug 报告（有复现步骤和期望行为）
#   - 小功能请求（有清晰的验收标准）
#   - 文档更新

# Agent 应该跳过的：
#   - 标记为 "help-wanted" 或 "good-first-issue" 的（留给人类）
#   - 涉及数据库迁移的（风险高）
#   - 涉及安全问题的（需要人工审查）
#   - 描述模糊的 Issue
```

在 CLAUDE.md 中添加跳过规则：

```markdown
## 跳过条件

如果 Issue 满足以下任一条件，不要处理，标记为 claude-skipped：
- 涉及安全漏洞或认证/授权
- 需要修改数据库 schema 或迁移
- 需要添加新的外部依赖
- Issue 描述不清晰，无法确定具体要做什么
- 标记了 "help-wanted" 或 "good-first-issue"
```

### 8.2 并行处理多个 Issue

修改 `monitor.sh` 中的 `MAX_CONCURRENT` 参数：

```bash
# 同时处理最多 3 个 Issue
MAX_CONCURRENT=3 bash scripts/monitor.sh
```

并行模式使用 Git Worktree 来隔离不同 Issue 的工作目录：

```bash
# 在 processor.sh 中，用 worktree 代替 checkout
git worktree add "../snake-case-issue-${ISSUE_NUM}" -b "$BRANCH_NAME" HEAD
cd "../snake-case-issue-${ISSUE_NUM}"
# ... 处理 ...
# 完成后清理
git worktree remove "../snake-case-issue-${ISSUE_NUM}"
```

### 8.3 通知机制

处理完成后发送通知：

```bash
# 在 processor.sh 的 PR 创建后添加：

# 方式一：GitHub 通知（已内置，PR 和 Issue 评论会触发邮件）

# 方式二：Slack 通知
curl -X POST "$SLACK_WEBHOOK_URL" \
    -H "Content-Type: application/json" \
    -d "{\"text\": \"✅ Issue #${ISSUE_NUM} 已处理完成，PR: ${PR_URL}\"}"

# 方式三：飞书通知（用 lark-cli）
# lark-cli im send-message --chat-id "$CHAT_ID" --text "Issue #${ISSUE_NUM} 已处理完成"
```

### 8.4 处理统计数据

定期统计 Agent 的处理情况：

```bash
# 创建 scripts/stats.sh
#!/bin/bash
echo "=== Agent 处理统计 ==="
echo ""
echo "待处理:    $(gh issue list --label claude-pending --state open --json number | python3 -c 'import sys,json; print(len(json.load(sys.stdin)))')"
echo "处理中:    $(gh issue list --label claude-in-progress --state open --json number | python3 -c 'import sys,json; print(len(json.load(sys.stdin)))')"
echo "测试中:    $(gh issue list --label claude-testing --state open --json number | python3 -c 'import sys,json; print(len(json.load(sys.stdin)))')"
echo "等 Review: $(gh issue list --label claude-ready-for-review --state open --json number | python3 -c 'import sys,json; print(len(json.load(sys.stdin)))')"
echo "失败:      $(gh issue list --label claude-failed --state open --json number | python3 -c 'import sys,json; print(len(json.load(sys.stdin)))')"
echo "跳过:      $(gh issue list --label claude-skipped --state open --json number | python3 -c 'import sys,json; print(len(json.load(sys.stdin)))')"
echo ""
echo "已关闭的 Agent PR: $(gh pr list --state merged --search "Generated by Claude Agent" --json number | python3 -c 'import sys,json; print(len(json.load(sys.stdin)))')"
```

---

## 第九章：排错指南

### Q1：Agent 处理了 Issue 但没有产生代码变更

可能原因：
- Issue 描述太模糊，Agent 不知道该做什么 → 改进 Issue 模板，增加必填字段
- Issue 标记了跳过规则中的关键词 → 检查 CLAUDE.md 中的跳过条件
- Agent 遇到了权限问题 → 检查 `gh auth status` 和 Git 权限

### Q2：测试总是失败

可能原因：
- 项目没有配置好测试框架 → 先手动确保 `npm test` 能通过
- Agent 的修改引入了新 Bug → 查看 processor 日志，调整 Agent Prompt
- 测试本身有问题（依赖时序、网络等） → 检查测试是否是确定性的

### Q3：PR 创建失败

```bash
# 检查分支是否推送成功
git branch -r | grep "origin/${BRANCH_NAME}"

# 检查 gh 权限
gh auth status

# 手动创建 PR
gh pr create --title "test" --body "test" --head "${BRANCH_NAME}"
```

### Q4：同时处理多个 Issue 时文件冲突

并行处理时确保每个 Issue 的分支只修改不重叠的文件。如果两个 Issue 需要改同一个文件，串行处理更安全。

### Q5：监控脚本意外停止

```bash
# 用 systemd 或 supervisor 保持脚本运行
# 或者用简单的循环包装：
while true; do
    bash scripts/monitor.sh || echo "Monitor crashed, restarting..."
    sleep 60
done
```

### Q6：git push 报 "Error in the HTTP2 framing layer"

```bash
# 原因：HTTP/2 多路复用在部分网络环境（尤其中国大陆经过代理时）不稳定
# 解决：强制使用 HTTP/1.1
git config --global http.version HTTP/1.1

# 如果仍然失败，尝试增大 buffer
git config --global http.postBuffer 524288000
```

### Q7：claude -p 卡住不响应

可能原因：
- Prompt 作为命令行参数过长或包含特殊字符（引号、反引号等）→ 改用临时文件 + 管道传递
- 缺少 `--dangerously-skip-permissions` → 脚本模式下无法弹出权限确认，必须加此标志
- 网络问题导致 API 调用超时 → 检查网络连接

```bash
# 正确写法：写入临时文件，通过管道传递
echo "$AGENT_PROMPT" > /tmp/prompt.txt
cat /tmp/prompt.txt | claude -p --dangerously-skip-permissions
```

---

## 第十章：完整文件清单

```
snake-case/
├── .github/
│   └── ISSUE_TEMPLATE/
│       ├── bug_report.yml          ← Bug 报告模板
│       ├── feature_request.yml     ← 功能请求模板
│       └── config.yml              ← 禁止空白 Issue
├── .claude/
│   ├── CLAUDE.md                   ← 项目规则 + Issue 处理规则
│   └── agents/
│       └── issue-fixer.md          ← Issue 处理 Agent 定义
├── scripts/
│   ├── monitor.sh                  ← Issue 监控脚本
│   ├── processor.sh                ← Issue 处理脚本
│   └── stats.sh                    ← 处理统计脚本
├── .agent-state/
│   └── automation-log/             ← 自动化日志
└── (贪吃蛇项目源代码)
```

### 快速启动命令

```bash
# 1. 创建标签（一次性）
gh label create "claude-pending" --color "FBBD23" --description "等待处理"
gh label create "claude-in-progress" --color "8957E5" --description "正在处理"
gh label create "claude-testing" --color "1B9C85" --description "正在测试"
gh label create "claude-ready-for-review" --color "2DA44E" --description "等待 Review"
gh label create "claude-failed" --color "CF222E" --description "处理失败"
gh label create "claude-skipped" --color "6E7781" --description "跳过"

# 2. 启动监控
cd ~/Documents/Code/longhorizon/snake-case
tmux new -s agent-monitor -d "bash scripts/monitor.sh"

# 3. 提交 Issue 测试
gh issue create --title "Bug: 测试" --label "bug,claude-pending" --body "测试自动化流程"

# 4. 查看统计
bash scripts/stats.sh

# 5. 停止监控
tmux kill-session -t agent-monitor
```
