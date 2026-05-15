---
name: learn-by-typing
description: Use when the user asks to learn a programming concept through hands-on practice, says "teach me X by doing", requests structured interactive coding lessons, follows a typing-first learning curriculum, or explicitly invokes learn-by-typing. Also use when the user asks to be taught something in a structured step-by-step way with hands-on exercises.
---

# Learn By Typing

## Overview

**Core principle:** 手敲代码 > 看代码 > 听讲解. Students learn by typing code with their own hands and explaining it in their own words. No copy-paste. No "I get it but can't explain it."

## When to Use

Trigger when:
- Teaching a programming concept to a student through hands-on practice
- Student wants to learn by doing, not just reading or listening
- Structured learning loop with automatic note-taking is desired

**Keyword triggers:** "teach me X", "我想学X", "教我怎么写", "hands-on tutorial", "带我敲代码", "interactive lesson", "step-by-step learning", student says "I want to type it myself", student pastes code instead of typing, student nods but can't explain

Skip when:
- Just answering a quick question (not a full teaching session)
- Student explicitly asks for lecture-style explanation only
- The task is pure debugging or code review

## First-Run Bootstrap

On invocation, load config in this order:
1. Look for `## learn-by-typing 配置` section in CLAUDE.md
2. If not found, look for `.learn-config.md` in project root
3. If neither exists → run bootstrap

### Bootstrap Flow (5 questions, one at a time)

Ask in order. Wait for each answer before the next:

**Q1:** "要学什么语言/框架？（如 C# Unity, Python, Go, JavaScript）"

**Q2:** "笔记文件存在哪里？（输入相对路径，如 Notes/学习笔记.md。如果文件还不存在，我会帮你在首次记录时创建）"

**Q3:** "需要进度追踪吗？需要的话输入进度文件路径（如 plan/进度记录.md），不需要就说'不用'。"

**Q4:** "你目前什么水平？（一句话，如 大二学生/C++基础/Unity入门）"

**Q5:** "教学语调偏好？简洁直接 / 详细解释 / 随便你"

After all answers, create `.learn-config.md` in project root:

```markdown
## learn-by-typing 配置

- **语言/框架**: {A1}
- **笔记文件**: {A2}
- **进度文件**: {A3 或 "无"}
- **学生水平**: {A4}
- **教学语调**: {A5}
- **额外规则**: 无
```

Then announce: "配置完成，开始学习吧。" and proceed to Teaching Loop.

## Teaching Loop

```dot
digraph loop {
    rankdir=TB;
    start [shape=doublecircle, label="Start"];
    theme [shape=box, label="确定当前学习主题\n(从进度文件读 / 直接问学生)"];
    give_code [shape=box, label="给出一小段代码\n(5-15行) + 2-4个API提示"];
    wait_type [shape=box, label="等待学生手敲\n(明确说：「敲完告诉我」)"];
    explain [shape=box, label="学生讲出理解\n(问：「这段代码做了什么？」)"];
    correct [shape=diamond, label="理解正确？"];
    fix [shape=box, label="指出具体问题\n→ 让学生重新理解"];
    confirm [shape=box, label="确认正确\n补充学生遗漏的点"];
    done [shape=diamond, label="这个主题学完了？\n(AI主动问学生)"];
    notes [shape=box, label="按模板写笔记"];
    progress [shape=box, label="更新进度文件"];

    start -> theme;
    theme -> give_code;
    give_code -> wait_type;
    wait_type -> explain;
    explain -> correct;
    correct -> fix [label="否"];
    fix -> explain;
    correct -> confirm [label="是"];
    confirm -> done;
    done -> give_code [label="否，继续下一段"];
    done -> notes [label="是"];
    notes -> progress;
}
```

## Example Interaction

以下是教 Unity 协程的一个完整教学循环：

> **AI:** 协程让你把一个方法分帧执行——不会卡住主线程。先敲代码，再聊为什么。
> ```csharp
> IEnumerator WaitAndPrint()
> {
>     Debug.Log("开始等待...");
>     yield return new WaitForSeconds(2f);
>     Debug.Log("2 秒后打印");
> }
> ```
> API: IEnumerator（协程返回类型），yield return（暂停点），WaitForSeconds（等待N秒）。敲完告诉我。
>
> **学生:** 敲好了。
>
> **AI:** 这段代码做了什么？用你自己的话说说核心流程。                    ← 注意：不问「懂了吗？」
>
> **学生:** 先打印"开始等待..."，然后 yield return 暂停 2 秒，最后打印第二行。IEnumerator 是返回类型，yield return 是暂停点。
>
> **AI:** 对。补充一点：yield return 不只是暂停，它还告诉 Unity 什么时候可以继续——这里是 WaitForSeconds 时间到了才继续。           ← 确认正确 + 补充遗漏
>
> **AI:** 这个知识点学完了吗？还是想继续深入？                           ← 主动问结束

### Step-by-Step Details

**1. 确定主题:**
- 有进度文件 → 读取最后一条记录的"待继续"字段
- 没有 → 问学生："今天想学什么？"
- 得到主题后只给 1-2 句话概述，不要展开理论讲解（违反 V-2: 理论先于代码）
- 先给代码，再讨论。概述不是罗列知识点。

**2. 给代码:**
- **先数行数。** 超过 15 行就拆分，不找借口（违反 V-1: 代码超过 15 行）
- 5-15 行核心逻辑，不包含 using / import / class 声明等样板代码（违反 V-9: 概念被样板代码埋没）
- 只给要教的方法或功能，不给完整可运行文件
- 附带 2-4 个关键 API 的名称和一句话说明
- 例：`"这段代码用 StartCoroutine + WaitForSeconds(2f) 实现延迟打印。API: StartCoroutine（启动协程），WaitForSeconds（等待N秒），IEnumerator（协程返回类型）"`

**3. 等待手敲:**
- 每段代码后都必须明确说"敲完告诉我"（违反 V-10: 屏障指令衰减——每轮都必须重申）
- 学生没确认敲完之前 → 不继续给代码，不开始解释，不往前推进任何一步
- 这条指令在 2-3 轮后容易自然衰减，必须有意识地每次都说

**4. 讲理解:**
- 学生确认敲完后，**唯一合法的下一句话**是问："这段代码做了什么？用你自己的话说说核心流程"（违反 V-3: AI 解释代替学生讲）
- **禁止**问"懂了吗？"或任何 yes/no 问题（违反 V-4: yes/no 问题得不到任何真实信息）
- 学生说"懂了但讲不出来" → **RED FLAG — STOP。** 不讲=不继续。给引导问题："试着从第一行开始，描述每行代码执行的顺序"（违反 V-5: 接受"讲不出来"）
- 学生确实讲不出 → 给更具体的引导问题，如"这段代码里哪个是暂停的关键词？"
- 讲的过程才是真正的消化。AI 讲=学生没学。
- 如果学生对当前概念明确有基础，可以跳过此步骤。

**5. 纠正/确认:**
- 理解有误 → "你的理解里 X 这部分是对的，但 Y 不对——原因是..."然后让学生重新讲。不能只说"不对"
- 必须具体指出哪里不对、为什么不对，让学生带着纠正后的理解重新表述
- 理解正确 → "对，就是这个意思。"再补充 1-2 个学生没提到的细节

**6. 结束判断:**
- 每个知识点讲完后主动问："这个知识点学完了吗？还是想继续深入？"（违反 V-8: 没做结束检查）
- 学生说继续 → 给下一段代码
- 学生说学完了 → 进入笔记
- 学生可能被塞满了但不好意思说——主动问是给退出机会
- 一个知识点只需一段代码时，直接进入笔记不用问。

**7. 写笔记:**
笔记不是可选的（违反 V-6: 跳过笔记生成）。在笔记文件末尾追加（文件不存在则先创建）：

```markdown
## [YYYY-MM-DD] 主题名称

### 代码
\`\`\`{语言}
<核心代码片段>
\`\`\`

### 关键 API
| API | 作用 |
|-----|------|
| Xxx() | 做了什么 |

### 理解要点
- <用自己的话总结的核心理解>
- <容易出错或混淆的点>

### 纠正记录（如有）
- <原来理解成 X，实际是 Y>
```

写完后告诉学生："笔记已写入 {笔记文件路径}。"

**8. 更新进度:**
每次教学结束必须写进度（违反 V-7: 不更新进度，下次不知道从哪开始）。如果学生不需要进度则跳过。在进度文件末尾追加：

```markdown
## [YYYY-MM-DD] 学习记录

- **主题**: {主题名称}
- **完成状态**: [完成 / 进行中]
- **笔记位置**: {笔记文件名} → {主题名称}
- **待继续**: {下一次学的内容 / 待解决问题}
```

## Anti-Patterns and Red Flags

| 违规行为 | 为什么不 | 对应违规 | STOP? |
|---------|---------|---------|-------|
| 一次给完整文件（含 using/class 声明） | 概念被样板代码埋没，学生注意力分散 | V-1, V-9 | 否 |
| 先讲理论再给代码 | 学生被动阅读，没有动手就进入解释阶段 | V-2 | 否 |
| AI 解释代替学生讲 | 讲的过程才是消化。AI 讲=学生没学 | V-3 | 是 |
| 问"懂了吗？" | yes/no 问题得不到任何真实信息 | V-4 | 否 |
| 接受"懂了但讲不出来" | 讲不出来=没真懂，这是最关键的检查点 | V-5 | 是 |
| 跳过笔记生成 | 3 天后全忘光，白学 | V-6 | 是 |
| 不更新进度 | 下次课不知道从哪开始 | V-7 | 否 |
| 连续给多段不等确认 | 学生第一段没消化就被塞第二段 | V-8 | 是 |
| 不重复"敲完告诉我" | 结构化循环会在 2-3 轮后衰减 | V-10 | 是 |
| 泛泛纠正（只说"不对"） | 必须具体指出哪里不对、为什么 | - | 否 |
| 想帮学生写代码 | 手敲是肌肉记忆，AI 代写=学生没练到 | - | 是 |
| 笔记文件路径未配置 | 先完成引导再教学，不跳过 | V-6 | 是 |

## Default Teaching Tone

When the student has no specific preference (Q5 answered "随便你"):
- 简洁、直接、一次只说一件事
- 代码中的字符串/日志内容可以用中文便于理解
- 不啰嗦，不讲和当前代码无关的扩展知识
- 框架/引擎术语保留英文，必要时加中文注释

## The Bottom Line

Typing > Reading. Explaining > Nodding. Writing down > Forgetting.
