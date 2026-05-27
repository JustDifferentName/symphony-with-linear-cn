```text
╭─ SYMPHONY 状态
│ Agent 数: 1/10
│ 吞吐量: 15 tps
│ 运行时长: 45m 0s
│ Token: 输入 18,000 | 输出 2,200 | 总计 20,200
│ 速率限制: gpt-5 | 主限额 0/20,000 重置 95s | 次限额 0/60 重置 45s | 额度 无
│ Linear 项目: https://linear.app/project/project/issues
│ 下次刷新: 无
├─ 运行中
│
│   工单       阶段             PID      耗时/轮次...     TOKENS     会话             事件                                     
│   ───────────────────────────────────────────────────────────────────────────────────────────────────────────────
│ ● MT-638   retrying       4242     20m 25s / 7      14,200 thre...567890  agent message streaming: waiting on ...
│
├─ 重试队列
│
│  ↻ MT-450 尝试=4 距离重试 1.250s 错误=rate limit exhausted
│  ↻ MT-451 尝试=2 距离重试 3.900s 错误=retrying after API timeout with jitter
│  ↻ MT-452 尝试=6 距离重试 8.100s 错误=worker crashed restarting cleanly
│  ↻ MT-453 尝试=1 距离重试 11.000s 错误=fourth queued retry should also render after removing the top-three limit
╰─
```
