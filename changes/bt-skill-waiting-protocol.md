---
agent: minor
---
Behavior Tree program skills can now opt into waiting-queue context (`waiting`, `now`, `chat_busy`), defer re-evaluation via `defer` / `recheck_in`, and consume or scope an ordered subset of pending events via `consume_seqs`.
<!-- zh -->
行为树程序技能现在可按需声明接收等待队列上下文（`waiting`、`now`、`chat_busy`），通过 `defer` / `recheck_in` 延迟重评，并通过 `consume_seqs` 按序局部消费或限定待处理事件子集。
