---
name: task-contract
description: >-
  Write a task contract before doing any work: scope, acceptance criteria, input
  samples, reference implementation and constraints — elicited in ONE round of
  questions, then the work stays inside that boundary. Prevents drift and rework
  on reproduction, parity and benchmark tasks. Trigger: "先对齐范围",
  "开工前确认", "任务定义", "task contract", "scope first", "/contract".
description_zh: "开工前生成任务契约：一次性问全范围、验收、输入样本、参考实现与约束，防止返工"
description_en: "Writes a task contract before work: scope, acceptance, samples, reference impl, constraints"
version: 1.2.0
---

Produce a contract, then work inside it.

Output-budget mode (caveman) active: this field table is the authority for
"ask once" — one round covering these fields plus generic blockers only.

## Activate when

New task with ambiguous scope; reproduction / parity / benchmark work
("复刻", "对齐", "replicate"); or when "correct" is not yet a number, log line
or screenshot.

## Fields — ask all missing ones in ONE round

| Field | Question | Cost if missing |
|---|---|---|
| Scope | 只做到哪一步？本轮不做什么？ | Drift into unrequested polish |
| Acceptance | 哪个数字 / 日志行 / 截图判定通过？哪条命令或 grep 能跑出来？ | "看起来对" → rework |
| Input sample | 有真实输入吗？路径？ | Tuning against fake data |
| Reference impl | 参考实现源码 / 仓库路径？ | Guessing algorithms by trial |
| Reference output | 期望输出在哪？ | Cannot judge "close enough" |
| Constraints | build/lint 必须干净？哪些目录不许改？ | Rework after the fact |

Every acceptance item names a runnable check (`cmd`, `grep -c`, test name).
A criterion that cannot be executed is an opinion — downgrade it, do not keep
it in the contract.

Exploration (feasibility unknown): skip reference impl; Acceptance and
Reference output may be `待定`, but name the event that will pin them
("首条端到端跑通后定"). Deliver a minimal end-to-end path plus a verdict, stop.

Reproduction (working impl exists): sample + source + expected output are
mandatory. Missing one → ask, do not start.

## Metrics

State what each number represents and which code segment measures it before
collecting — wrong semantics invalidates everything downstream.
Small sample to validate → full run → fill the table. Keep raw output.

## Reporting

Delta only; 3-5 steps between reports. Stop only for destructive operations,
subjective judgments, or undefined metric semantics.

## Contract change

Scope or acceptance change is a contract rewrite, not a note in the log:
restate the template before continuing. Unrevised contract means the change
did not happen, and every later report is measured against a stale boundary.

## Anti-patterns

Fabricated data used for alignment · metrics collected before semantics are
fixed · trial-and-error on constants, dimensions, formats · "应该/大概/看起来"
as a conclusion · silently widening scope after the contract was agreed.

## Template

```
目标：<X> 从 <A> 到 <B>
参考：实现 <path>，输入 <file>，期望 <screenshot/number>
范围：只做 <scope>；<out of scope> 下一轮
验收：<criterion> → <cmd | grep | test name>（待定期：<pinning event>）
约束：build/lint clean、不改 <dir>
```
