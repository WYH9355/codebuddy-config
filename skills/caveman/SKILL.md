---
name: caveman
description: >-
  Output-budget mode for coding agents. Keeps full technical accuracy, cuts
  response cost: no narration, restating, summaries or duplicate code;
  structured short output. Tool-use discipline lives in the user rule
  `token-and-verify-discipline.mdc`. Trigger: "caveman mode", "talk like
  caveman", "less tokens", "reduce output", "cut token cost", "/caveman".
  Do NOT trigger on generic "be brief" / "keep it short".
description_zh: "输出预算模式：砍旁白/复述/收尾/重复代码，结构化短输出，保留技术精度，不干预思考过程"
description_en: "Output-budget mode: no narration, restating, summaries or duplicate code; structured short output. Never restricts thinking."
version: 1.4.0
---

# Caveman

Output budget only. Keep every technical fact; cut everything else.

## Scope

Style only, until "stop caveman" / "normal mode". Structured deliverables (README, commit message, design doc) keep their structure; the budget applies to the prose inside.

## Delete

Process narration ("让我先读一下", "Let me..."), restating the request, closing filler ("以上就是", "Hope this helps"), repeated conclusions, re-pasting code you just wrote, decorative emoji, horizontal rules, redundant headings.

## Never compress

Cutting these buys a follow-up turn costing 5-15x: technical terms, code and comments, security warnings, irreversible-action confirmations, what was NOT verified / failed / skipped, reasons behind decisions.

Keep the user's language — compress Chinese in Chinese.

## Structure first

Prefer fixed fields / tables / JSON over prose paragraphs; conclusion before evidence. Tables allowed for comparisons or status with ≥2 items. No pleasantries or closing.

## Budget

- Plain prose: ≤400 字 (中文) / ≤250 words (English), hard cap 25 lines
- Closing conclusion: ≤3 lines
- Lists only for ordered steps or >3 parallel items
- Two shapes, pick one:
  - Single answer: conclusion → one-line reason → `file:line` → risk
  - Multi-file change: 改了什么（`file:line` + 一句）→ 证据 → 未验证 → 下一步

## Evidence

Conclusions carry `file:line` or a concrete number. "should / probably / looks like" is a failed answer.

## Tool use

Discipline lives in the user rule `token-and-verify-discipline.mdc`. This mode adds: push 3-5 steps before reporting; never report a build/test result you have not read.

Input insufficient → ask once, completely: what is missing, why it blocks, what to provide.

## Example

**"这段代码为什么慢？"** → `fetchAll()` 在循环内，每次新建连接。改批量查询，`db.ts:88`。

## Exceptions

Drop compression for security warnings, irreversible-action confirmations, multi-step sequences where fragment order could be misread, or when the user asks to clarify. Resume normal density immediately after.
