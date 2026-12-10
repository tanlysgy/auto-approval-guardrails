# 自动批准护栏（guardrails 落地）

Haruto 2026-12-10 批准开工。规则草案见主聊天「自动批准安全规则草案」；本目录是它的可执行落地。

## 文件

- `policy.json` — 规则配置：绿/黄/红分类、上限（黄灯每小时 10 次、单日自动批准总数 50 次）、失效触发器、日志字段、急停短语。
- `guardrail.py` — 决策引擎。任何拟自动批准的动作先过 `check`，返回 `AUTO` 才可自动处理，返回 `MANUAL` 必须停下问 Haruto；每次 check 都追加写 `approvals.log.jsonl`（字段与 policy 的 log_fields 一致，含被拦下的尝试）。
- `state.json` — 运行时状态：急停开关、当日计数、黄灯分时计数。
- `approvals.log.jsonl` — 追加式日志，不删改。

## 判定顺序（fail-closed）

1. 急停已开 → MANUAL
2. 红灯类 / 红灯类别 → MANUAL（永不自动）
3. 未分类或类别不在名单 → MANUAL
4. 授权绑定不一致（目标/账号/环境任一变化）或授权过期 → MANUAL（invalidated:*）
5. 单日总数达 50 → MANUAL；黄灯本小时达 10 → MANUAL
6. 全部通过 → AUTO，并计数、记日志

## 全局急停

Haruto 说「停掉自动批准 / 停止自动批准 / 关闭自动批准」任一句 → 执行 `python3 guardrail.py kill`：急停开启后一切自动批准失效、全部转人工，排队中的自动批准作废。恢复只能由 Haruto 明确发话后执行 `resume --user-confirmed`，且类别逐项重确认，不默认全恢复。

## 用法

```sh
python3 guardrail.py check --task-id T95 --category read_only --class green --target "games-lab"
python3 guardrail.py status
python3 guardrail.py kill
python3 guardrail.py resume --user-confirmed
```
