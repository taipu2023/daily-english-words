---
name: daily-english-words
description: 每天生成 5 个生活/职场实用英语单词，输出带完整学习功能的 daily-words.html 并归档。当用户要求"每日 5 个英语单词""每天推送英语词""生成今日单词"或由定时任务触发本技能时使用。词条含词义、音标、例句、记忆提示，页面含真人英美发音、记忆曲线复习、挖空/排序题、错题本、"我记住了"、"再来五个"、结束页等功能。
agent_created: true
---

# 每日 5 词

每天生成 5 个生活/职场常见英语单词，产出一份功能完整的单页学习工具 `daily-words.html`，并按日期归档。本技能可由定时任务每天调用，也可由用户手动触发。

工作目录即当前项目根目录（agent 运行时的 cwd）。所有产出文件写在**工作目录**下，不写入技能包自身目录。

## 首次运行判断

先看工作目录是否已有 `words-db.js`：
- **没有** = 首次运行：按「首次运行初始化」建立三个文件，再走「每日生成」。
- **已有** = 常规运行：直接走「每日生成」。

## 首次运行初始化

1. 复制技能包 `assets/words-db.js` → 工作目录 `words-db.js`（种子词库，仅作干扰词与起步用）。
2. 复制技能包 `assets/my-words-db.js` → 工作目录 `my-words-db.js`（自定义词库，默认是空数组）。
3. 复制技能包 `assets/daily-words-template.html` → 工作目录 `daily-words.html`。
4. 建立归档目录 `daily-words-archive/`。
5. 种子词库里的词都是"已用过的词"，选词时要避开（见 references/word-entry-spec.md 的去重规则）。

此后每天只需「每日生成」，不再初始化。

## 每日生成

严格按以下顺序执行：

### 第 1 步：取当天日期
用 system 提供的当天真实日期（不要编造）。格式 `YYYY-MM-DD`，并算出中文星期（如"星期六"）。

### 第 2 步：去重校验
读取工作目录 `words-db.js`，提取所有已存在的 `w` 字段，作为"已用词"集合。当天要生成的 5 个词**必须全部不在**这个集合里。若 agent 工具受限读不了文件，就据对话上下文里出现过的词保守避开。

### 第 3 步：选 5 个新词
选生活或职场高频实用词，主题尽量轮换（同一天可围绕一个场景，如"咖啡时间""会议沟通""出行"），避免连续多日重复同一主题。选词与词条内容规范见 `references/word-entry-spec.md`，务必先读该文件。

### 第 4 步：生成 5 个词卡 HTML
按 `references/word-entry-spec.md` 的「词卡 HTML 模板」生成 5 个 `<article class="word-card">`，串成一段。每个词卡必须包含：单词、音标、词义、英文例句、例句翻译、记忆提示（tip）、英音/美音/读例句三个发音按钮、"我记住了"按钮。
- 发音按钮用 `speak()`，英音 `en-GB`、美音 `en-US`、例句 `en-US`。
- 例句里的单引号必须写成 JS 转义形式（如 `don\'t`），否则 onclick 会语法错误。这是唯一需要转义的地方。

### 第 5 步：追加词条到词库
把当天 5 个词条按 `{w,p,m,ex,cn,d}` 格式追加进工作目录 `words-db.js` 的数组末尾，`d` 填当天日期。保持 `window.DW_DB = [...]` 的合法 JS 数组格式。

### 第 6 步：写入最新版
读技能包 `assets/daily-words-template.html`，做三处替换后写入工作目录 `daily-words.html`：
- `{{DATE}}` → 当天 `YYYY-MM-DD`（出现 2 次：title 和 date；全部替换）
- `{{WEEKDAY}}` → 中文星期
- `{{DAILY_CARDS}}` → 第 4 步生成的 5 张词卡 HTML

模板里的 `{{DATE}}`、`{{WEEKDAY}}`、`{{DAILY_CARDS}}` 三个占位符必须全部替换，不能残留。模板的 JS 已含全部学习功能，**不要重写或修改 JS**（日期基准已设为"首次打开日"，无需改动）。

### 第 7 步：归档
复制 `daily-words.html` → `daily-words-archive/daily-words-YYYY-MM-DD.html`，并把归档副本里的两行词库引用从 `src="words-db.js"` / `src="my-words-db.js"` 改为 `src="../words-db.js"` / `src="../my-words-db.js"`（归档版与词库不同级）。

### 第 8 步：幂等检查
执行前若 `daily-words-archive/daily-words-YYYY-MM-DD.html` 已存在，说明当天已生成过，**跳过本次生成**，避免重复选词追加。仅在用户明确要求"重新生成今天"时才覆盖。

## 自定义词表（可选功能）

用户若说"学我发的词"或"用我的词表"，把词写进工作目录 `my-words-db.js` 的 `window.DW_MY_WORDS = [...]` 数组，格式为 `{w,p,m,ex,cn,tip,d}`（比主词库多一个 `tip` 字段）。词条规范见 references 文件。用户需在页面 onboard 步骤选"我的词表"才会切换到该词库，无需改任何 JS。

## 约束与边界

- 只在**工作目录**写文件，绝不写技能包目录。
- 不改动模板 HTML 里的 CSS 与 JS（视觉与功能必须稳定），只允许替换第 6 步的三个占位符。
- 词库 `words-db.js` 只追加、不覆盖，保证历史词可回看。
- 发音靠音源 URL（有道/百度），词条不需要音频文件。
- 生成完成后，简要告诉用户：今天的 5 个词是什么、文件已写到哪里。不要输出整段 HTML。
