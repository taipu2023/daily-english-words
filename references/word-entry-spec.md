# 词条与词卡规范

## 选词原则

- 优先生活与职场高频实用词：会议沟通、邮件往来、项目管理、日常出行、咖啡/餐饮、情绪表达等。
- 难度适中，避免过于生僻或过于基础的词（如 the、cat）。
- 同一天的 5 个词可围绕一个场景，增强记忆关联；不同日之间主题轮换。
- 避开"已用词"集合：工作目录 `words-db.js` 里所有 `w` 字段 + 种子词库全部词。

## 词条字段（JSON，写入 words-db.js）

| 字段 | 含义 | 要求 |
|---|---|---|
| `w` | 单词 | 小写，作为唯一标识，去重依据 |
| `p` | 音标 | 用国际音标，前后带斜杠，如 `/ˈriːfɪl/` |
| `m` | 词义 | 词性缩写 + 中文，如 `v. 再装满，续杯`；多义用全角空格分隔 |
| `ex` | 英文例句 | 真实自然、贴近生活职场，10–18 词为宜 |
| `cn` | 例句中文翻译 | 准确顺畅 |
| `d` | 日期 | `YYYY-MM-DD`，当天日期 |

自定义词库 `my-words-db.js` 额外有 `tip` 字段（记忆提示文本）。

## 记忆提示（tip）写法

一段中文，包含三部分：
1. 构词/读音联想（帮助记忆的钩子）；
2. 高频搭配 2–3 个（如 `take a sip of`、`free refills`）；
3. 一个小陷阱（易错点：拼写、词性、正式程度、近义词区别等）。

语气亲切、简洁，不超过 120 字。

## 词卡 HTML 模板

每个词严格套用下面结构，`{{...}}` 为替换位。`onclick` 里的例句若含单引号，必须写成 `\'`（JS 转义），这是唯一需要转义处。

```html
            <article class="word-card">
                <div class="word-header"><span class="word">{{W}}</span><span class="phonetic">{{P}}</span></div>
                <div class="meaning">{{M}}</div>
                <div class="example"><div class="example-label">例句</div><div class="example-en">{{EX}}</div><div class="example-cn">{{CN}}</div></div>
                <div class="tip"><span class="tip-icon">💡</span><span class="tip-text">记忆提示：{{TIP}}</span></div>
                <div class="act-bar"><button class="speak" onclick="speak('{{W}}','en-GB',this)">🔊 英音</button><button class="speak" onclick="speak('{{W}}','en-US',this)">🔊 美音</button><button class="speak" onclick="speak('{{EX_ESC}}','en-US',this)">🔊 读例句</button><button class="btn btn-mastered" data-w="{{W}}" onclick="markMastered('{{W}}',this)">✅ 我记住了</button></div>
            </article>
```

- `{{W}}` 单词、`{{P}}` 音标、`{{M}}` 词义、`{{EX}}` 英文例句、`{{CN}}` 翻译、`{{TIP}}` 记忆提示正文（不含"记忆提示："前缀，模板已带）。
- `{{EX_ESC}}` = 例句原文，但把其中的单引号 `'` 替换为 `\'`。

## 发音机制（无需音频文件）

页面 JS 的 `speak()` 已实现：
- 单词：有道 `dict.youdao.com/dictvoice?audio=<词>&type=1`（英）/ `type=2`（美）。
- 例句：百度 TTS `fanyi.baidu.com/gettts`。
- 失败时降级浏览器 `speechSynthesis`。
词条里不需要任何音频字段或文件。

## 记忆曲线规则（页面 JS 内置，勿改）

- 间隔梯度 INTERVALS = [1,2,4,7,15,30,60] 天。
- 答对升级 + 按间隔顺延；答错降级并次日再练。
- 首次到期日 = 用户首次打开日 + 1 天（与词条 `d` 无关）。
- 每天最多复习 10 个；到期日 ≤ 今天即进入复习队列，断更后自动顺延，不会跳过。
