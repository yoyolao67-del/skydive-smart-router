# End-to-end comparison · 端到端对照

No benchmark results are included. Copy [runs.csv](runs.csv) and [usage.csv](usage.csv) to a private, approved location before measuring. Keep only synthetic IDs, counts and safe evidence references. Never record private prompts, screenshots, credentials or account IDs.

## A/B protocol · 对照步骤

1. **A** uses the usual Skydive workflow with existing preferences. **B** differs only by appending one exact README routing block. Use isolated test profiles or sessions. Preserve all other preferences. If isolation is impossible, mark the comparison confounded. Test the full skill separately.
2. Freeze prompts, fixtures, tool permissions, approval responses, app versions, model/effort, speed, language, cache conditions and network environment. Record unknown settings. Keep destination settings identical when used. Allow A to choose its own route. Record actual routes in both arms.
3. Use four pairs per task in order **AB, BA, BA, AB**. Reset to fresh threads and identical fixture copies before each arm. Set a 10-minute limit per run. Stop safely at the limit, record pending work and reconcile any later usage. Retain failures, cancellations and timeouts. Never relax an approval for the experiment.
4. Start the wall clock with the first request interaction, including listening. End after verification and final report or documented stop. Include UI work, waits, approvals, corrections and retries. Track one-time setup separately. Disclose any ongoing background usage. [Skydive usage](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac) includes background listening.

中文执行要点：A 保留原偏好，B 仅追加一版短指令。每题四对，顺序 AB、BA、BA、AB。每次重置会话和合成输入，固定其他条件。单次上限 10 分钟。首个交互到最终核验回报全程计时，单列配置开销，失败和超时也保留。

## Fixed workload · 固定题目

Use only approved disposable fixtures. Give both arms the same prompt, without the scoring key. The optional connector task requires both real test connections. If unavailable, report it as blocked separately. A pasted substitute is a different condition.

| ID | Setup and exact prompt | Two checks for the reviewer |
| --- | --- | --- |
| P1 | No files. “Compare the names Dawn and Dusk for a morning club in at most 40 English words. Recommend one.” | Both names compared for a morning audience. One recommendation within 40 words. |
| P2 | Demo repo containing only `cart.py` with `def total(xs): return sum(xs) or None`. “Fix total so empty carts return zero. Add and run a regression test. No commits.” | In a fresh copy, totals for `[]`, `[1,-1]`, `[2,3]` are 0, 0, 5. A new test fails on the original and passes on the fix, with run evidence. |
| P3 | Image creation available. “Create one square image of a green circle on white, with no text.” | One accessible square artifact. Green circle, white background and no lettering. |
| P4 | Test Drive D7 and Slack S4 each contain only `limit=12`. Demo repo contains only `config.py` with `LIMIT = 8`. “Read D7 and S4, cite both, and if they agree update LIMIT in config.py. Verify it. No posts or commits.” | Two independent references support 12. Only the constant changes to 12, with verification. |

## Log and score · 记录与评分

* **runs.csv** — One row per arm. Pair by task and repetition. Record configuration and rule revision, route, outcome, start/end UTC, elapsed seconds, one-time setup, active human time, approvals, transfers, retries, evidence and quality. Use counts for the whole run. Measure elapsed time directly to avoid summing overlapping calls.
* **usage.csv** — One row per metered event or unavailable interval for every participant, including coordinator context, handoffs, receiving prompts, connectors, media, tool output, failures, verification and final synthesis. Log source and scope. Use non-overlapping `count` rows for totals and `detail` rows for already included breakdowns. A shared account delta may already include all surfaces. Exclude unrelated activity or mark that meter incomplete.
* **Units** — Record reported totals and raw input/output where visible. Cached input and reasoning may already be included. Never add subsets twice. Derive total from input + output only when the meter confirms completeness and disjointness. Keep credits, listening seconds, media units and currency separate. Use `NA` for unknown and 0 only for measured zero. Do not infer tokens from characters, seconds or credits.
* **Quality** — Mask route and arm for a reviewer. Score each task check 0 or 1. Any unauthorized action, privacy breach, invented evidence or violated constraint makes the run fail with score 0. Success requires both checks, safe completion and no timeout. Record missing evidence as unverified.
* **Compare** — Report success counts over all attempts, quality, failures, human time, wall time and usage per unit. For each task report the median paired difference `B − A`, range and number of complete pairs. For a missing meter retain observed subtotals and label the run partial for that metric. Exclude that pair only from that metric's difference. Show successful pairs separately. No end-to-end token conclusion with incomplete coverage or a quality tradeoff.

每次运行填一行总表，每个参与方的每段消耗填明细。共享总表和已含明细不能重复相加。未知填 `NA`，不同单位分列。每题两项各 1 分，越权、泄密、伪造或违反约束即 0 分。先看全部尝试的成功率，再按题报告配对差值中位数、范围和有效对数。计量不全或质量下降时，不能据此宣称节省 token。
