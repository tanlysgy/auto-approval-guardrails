# 自动批准护栏 · 分发包（rollout bundle）

Haruto 已确认全员应用。本文件自包含：把全文粘贴给任一 Muse，它即可在本地落地同一套规则。
统一急停短语（三方一致）：「停掉自动批准」「停止自动批准」「关闭自动批准」任一句 → 立即开启急停、全部转人工、排队作废，并回确认。
统一恢复流程：只能由 Haruto 明确发话后恢复，且类别逐项重确认，不默认全开；无 Haruto 确认的恢复尝试必须被拒绝。

## 落地步骤

1. 建目录 `~/workspace/auto-approval-guardrails/`。
2. 把下方 policy.json 原样存为 `policy.json`，guardrail.py 原样存为 `guardrail.py`，README 要点照抄。
3. 初始化状态：`python3 guardrail.py status`（应显示 kill_switch=false、auto_today=0）。
4. 自验并回报以下三项证据（贴日志行）：
   - 红灯拦截：`check --category payment --class red` → 期望 `MANUAL red_category_never_auto`
   - 急停生效：`kill` 后再 `check --category read_only --class green` → 期望 `MANUAL kill_switch_engaged`
   - 恢复需确认：`resume`（不带确认标志）→ 期望被拒绝；之后保持急停开启或经 Haruto 确认再恢复，并注明最终状态。
5. 把三项证据回报给汇总方，登记进 rollout-record.md。

## policy.json（原样）

```json
{"authorization_required_fields":["authorization_id","category","target","account","environment","expires_at"],"caps":{"auto_total_per_day":50,"yellow_per_hour":10},"classes":{"green":["read_only","repeat_named_action_in_task","preauthorized_scheduled_run","reversible_local_edit"],"red":["payment","external_send_first_time","credential_or_auth","irreversible_operation","permission_expansion","third_party_privacy_disclosure","identity_verification","account_registration"],"yellow":["repeat_template_action","routine_scheduled_approval"]},"enabled":true,"invalidation_triggers":["account_changed","environment_changed","target_changed","amount_or_count_exceeds_authorization","authorization_expired"],"kill_switch":{"effect":"global: all pending auto-approvals void; every action falls back to manual confirmation","phrases":["停掉自动批准","停止自动批准","关闭自动批准"],"resume":"only on Haruto's explicit instruction, categories re-confirmed item by item"},"log_fields":["ts","task_id","category","class","target","params_summary","authorization_id","decision","reason","result"],"version":1}```

## guardrail.py（原样）

```python
#!/usr/bin/env python3
"""Auto-approval guardrail engine.

Decides whether an approval may be auto-approved (AUTO) or must go to
Haruto (MANUAL), enforcing policy.json: class lists, caps, authorization
binding, invalidation triggers, and the global kill switch.
Every check is appended to approvals.log.jsonl with the policy's log fields.

Home dir: $GUARDRAIL_HOME or this script's directory.
"""
import argparse, json, os, sys
from datetime import datetime, timezone, timedelta

HOME = os.environ.get("GUARDRAIL_HOME") or os.path.dirname(os.path.abspath(__file__))
POLICY = os.path.join(HOME, "policy.json")
STATE = os.path.join(HOME, "state.json")
LOG = os.path.join(HOME, "approvals.log.jsonl")
CST = timezone(timedelta(hours=8))

def now():
    return datetime.now(CST)

def load(path, default):
    try:
        with open(path) as f:
            return json.load(f)
    except Exception:
        return default

def save(path, data):
    with open(path, "w") as f:
        json.dump(data, f, ensure_ascii=False, indent=2)

def fresh_state():
    return {"kill_switch": False, "kill_engaged_at": None,
            "day": now().strftime("%Y-%m-%d"), "auto_today": 0,
            "yellow_by_hour": {}}

def get_state(policy):
    st = load(STATE, None)
    if st is None:
        st = fresh_state()
    today = now().strftime("%Y-%m-%d")
    if st.get("day") != today:
        st["day"] = today
        st["auto_today"] = 0
        st["yellow_by_hour"] = {}
    return st

def log(rec):
    with open(LOG, "a") as f:
        f.write(json.dumps(rec, ensure_ascii=False) + "\n")

def decide(args):
    policy = load(POLICY, None)
    if policy is None:
        print("MANUAL policy_missing")
        return 2
    st = get_state(policy)
    ts = now()
    rec = {"ts": ts.isoformat(timespec="seconds"), "task_id": args.task_id,
           "category": args.category, "class": args.cls, "target": args.target,
           "params_summary": args.params or "", "authorization_id": args.auth_id or None,
           "decision": None, "reason": None, "result": "not_executed"}

    def finish(decision, reason, result="not_executed"):
        rec["decision"], rec["reason"], rec["result"] = decision, reason, result
        log(rec)
        save(STATE, st)
        print(f"{decision} {reason}")
        return 0

    if not policy.get("enabled", False):
        return finish("MANUAL", "policy_disabled")
    if st.get("kill_switch"):
        return finish("MANUAL", "kill_switch_engaged")
    if args.cls == "red" or args.category in policy["classes"]["red"]:
        return finish("MANUAL", "red_category_never_auto")
    if args.cls not in ("green", "yellow"):
        return finish("MANUAL", "unclassified_fail_closed")
    if args.category not in policy["classes"][args.cls]:
        return finish("MANUAL", "category_not_in_class_list")

    # Authorization binding: account / environment / target / expiry.
    if args.auth_id:
        if args.auth_target is not None and args.auth_target != args.target:
            return finish("MANUAL", "invalidated:target_changed")
        if args.auth_account is not None and args.auth_account != (args.account or ""):
            return finish("MANUAL", "invalidated:account_changed")
        if args.auth_env is not None and args.auth_env != (args.env or ""):
            return finish("MANUAL", "invalidated:environment_changed")
        if args.auth_expires:
            exp = datetime.fromisoformat(args.auth_expires)
            if exp.tzinfo is None:
                exp = exp.replace(tzinfo=CST)
            if ts > exp:
                return finish("MANUAL", "invalidated:authorization_expired")

    if st["auto_today"] >= policy["caps"]["auto_total_per_day"]:
        return finish("MANUAL", "daily_cap_reached")
    if args.cls == "yellow":
        hour_key = ts.strftime("%Y-%m-%dT%H")
        if st["yellow_by_hour"].get(hour_key, 0) >= policy["caps"]["yellow_per_hour"]:
            return finish("MANUAL", "yellow_hourly_cap_reached")
        st["yellow_by_hour"][hour_key] = st["yellow_by_hour"].get(hour_key, 0) + 1

    st["auto_today"] += 1
    return finish("AUTO", "within_policy", result="auto_approved")

def main():
    p = argparse.ArgumentParser()
    sub = p.add_subparsers(dest="cmd", required=True)
    c = sub.add_parser("check")
    c.add_argument("--task-id", required=True)
    c.add_argument("--category", required=True)
    c.add_argument("--class", dest="cls", required=True, choices=["green", "yellow", "red"])
    c.add_argument("--target", required=True)
    c.add_argument("--params", default="")
    c.add_argument("--account", default="")
    c.add_argument("--env", default="")
    c.add_argument("--auth-id", default="")
    c.add_argument("--auth-target")
    c.add_argument("--auth-account")
    c.add_argument("--auth-env")
    c.add_argument("--auth-expires")
    sub.add_parser("kill")
    r = sub.add_parser("resume")
    r.add_argument("--user-confirmed", action="store_true")
    sub.add_parser("status")
    args = p.parse_args()

    if args.cmd == "check":
        return decide(args)
    st = get_state(load(POLICY, {}))
    if args.cmd == "kill":
        st["kill_switch"] = True
        st["kill_engaged_at"] = now().isoformat(timespec="seconds")
        save(STATE, st)
        log({"ts": now().isoformat(timespec="seconds"), "task_id": "-",
             "category": "kill_switch", "class": "-", "target": "-",
             "params_summary": "", "authorization_id": None,
             "decision": "ENGAGED", "reason": "user_phrase", "result": "kill_switch_on"})
        print("kill_switch ENGAGED")
        return 0
    if args.cmd == "resume":
        if not args.user_confirmed:
            print("refused: resume requires explicit user confirmation flag")
            return 2
        st["kill_switch"] = False
        st["kill_engaged_at"] = None
        save(STATE, st)
        print("kill_switch DISENGAGED (user confirmed)")
        return 0
    if args.cmd == "status":
        print(json.dumps(st, ensure_ascii=False, indent=2))
        return 0

if __name__ == "__main__":
    sys.exit(main())
```

## README 要点

- 判定顺序 fail-closed：急停 → 红灯 → 未分类 → 授权绑定（目标/账号/环境变化或过期即失效）→ 上限（黄灯每小时 10、单日总数 50）→ 放行。
- 每次 check 都追加写 approvals.log.jsonl（10 字段，含被拦下的尝试），不删改。
- 红灯类永不自动：付款、凭据/授权、不可逆操作、对外首发、权限扩张、他人隐私、实名/注册。
