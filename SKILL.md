---
name: codex-rate-limit-credits
description: Safely check ChatGPT/Codex rate-limit reset credits from the local Codex credentials and write a friendly daily report. Use when the user asks about rate-limit reset credits, available credits, wham credits, remaining reset credits, ChatGPT reset credits, expiry countdowns, or wants a daily sanitized report using Beijing time from https://chatgpt.com/backend-api/wham/rate-limit-reset-credits.
---

# Codex Rate-Limit Credits

Use this skill to query the local user's ChatGPT/Codex rate-limit reset credits without exposing credentials or unique identifiers.

## Privacy Rules

- Never print, quote, summarize, or store `access_token`, `refresh_token`, cookies, Authorization headers, or full unique IDs.
- Read `~/.codex/auth.json` only; do not modify it.
- Output only:
  - `available_count`
  - for each credit: `status`, `title`, `granted_at`, `expires_at`
  - derived expiry countdowns and threshold labels based only on `expires_at`
- Convert `granted_at` and `expires_at` from UTC to Beijing time.
- If the endpoint returns HTTP `401`, say: `凭证失效，或没有正确带 Authorization header`.
- If the response contains extra fields, ignore them unless the user explicitly asks and they are not sensitive.

## Query Command

Run this command locally. It recursively finds `tokens.access_token` or any nested `access_token`, sends it as a Bearer token, and prints a sanitized JSON summary.

```bash
python3 - <<'PY'
import json
import urllib.error
import urllib.request
from datetime import datetime, timezone, timedelta
from pathlib import Path

AUTH_PATH = Path.home() / ".codex" / "auth.json"
URL = "https://chatgpt.com/backend-api/wham/rate-limit-reset-credits"
BEIJING_TZ = timezone(timedelta(hours=8))

def find_access_token(value):
    if isinstance(value, dict):
        tokens = value.get("tokens")
        if isinstance(tokens, dict) and isinstance(tokens.get("access_token"), str) and tokens["access_token"]:
            return tokens["access_token"]
        if isinstance(value.get("access_token"), str) and value["access_token"]:
            return value["access_token"]
        for child in value.values():
            found = find_access_token(child)
            if found:
                return found
    elif isinstance(value, list):
        for child in value:
            found = find_access_token(child)
            if found:
                return found
    return None

def parse_datetime(value):
    if value is None:
        return None
    if isinstance(value, (int, float)):
        seconds = value / 1000 if value > 10_000_000_000 else value
        return datetime.fromtimestamp(seconds, timezone.utc)
    if isinstance(value, str):
        text = value.strip()
        if not text:
            return None
        try:
            dt = datetime.fromisoformat(text[:-1] + "+00:00" if text.endswith("Z") else text)
            if dt.tzinfo is None:
                dt = dt.replace(tzinfo=timezone.utc)
            return dt.astimezone(timezone.utc)
        except ValueError:
            return None
    return None

def to_beijing(value):
    dt = parse_datetime(value)
    if dt is None:
        return value
    return dt.astimezone(BEIJING_TZ).strftime("%Y-%m-%d %H:%M:%S")

def remaining_text(expires_at, now):
    dt = parse_datetime(expires_at)
    if dt is None:
        return {"remaining_hours": None, "remaining_text": None, "alert": "unknown"}
    seconds = int((dt - now).total_seconds())
    if seconds <= 0:
        return {"remaining_hours": 0, "remaining_text": "已过期", "alert": "expired"}
    hours = seconds // 3600
    days, rem_hours = divmod(hours, 24)
    if days:
        text = f"约 {days} 天 {rem_hours} 小时"
    else:
        text = f"约 {hours} 小时"
    if hours <= 24:
        alert = "urgent_24h"
    elif hours <= 48:
        alert = "soon_48h"
    else:
        alert = "normal"
    return {"remaining_hours": hours, "remaining_text": text, "alert": alert}

try:
    auth = json.loads(AUTH_PATH.read_text())
except Exception as exc:
    print(json.dumps({"error": f"failed_to_read_auth_json: {type(exc).__name__}"}, ensure_ascii=False, indent=2))
    raise SystemExit(0)

access_token = find_access_token(auth)
if not access_token:
    print(json.dumps({"error": "access_token_not_found"}, ensure_ascii=False, indent=2))
    raise SystemExit(0)

request = urllib.request.Request(
    URL,
    headers={
        "Authorization": f"Bearer {access_token}",
        "Accept": "application/json",
        "User-Agent": "Codex local rate-limit credits check",
    },
)

try:
    with urllib.request.urlopen(request, timeout=30) as response:
        payload = json.loads(response.read().decode("utf-8", errors="replace"))
        http_status = response.status
except urllib.error.HTTPError as exc:
    if exc.code == 401:
        print(json.dumps({"http_status": 401, "message": "凭证失效，或没有正确带 Authorization header"}, ensure_ascii=False, indent=2))
    else:
        print(json.dumps({"http_status": exc.code, "error": "request_failed"}, ensure_ascii=False, indent=2))
    raise SystemExit(0)
except Exception as exc:
    print(json.dumps({"error": f"request_failed: {type(exc).__name__}"}, ensure_ascii=False, indent=2))
    raise SystemExit(0)

credits = payload.get("credits")
if credits is None:
    for key in ("items", "data", "rate_limit_reset_credits"):
        if isinstance(payload.get(key), list):
            credits = payload[key]
            break
if not isinstance(credits, list):
    credits = []

now = datetime.now(timezone.utc)
sanitized_credits = []
for credit in credits:
    if not isinstance(credit, dict):
        continue
    expiry = credit.get("expires_at")
    item = {
        "status": credit.get("status"),
        "title": credit.get("title"),
        "granted_at_beijing": to_beijing(credit.get("granted_at")),
        "expires_at_beijing": to_beijing(expiry),
    }
    item.update(remaining_text(expiry, now))
    sanitized_credits.append(item)

sanitized_credits.sort(key=lambda item: (
    item["remaining_hours"] is None,
    item["remaining_hours"] if item["remaining_hours"] is not None else 10**12,
))

summary = {
    "http_status": http_status,
    "available_count": payload.get("available_count"),
    "credits": sanitized_credits,
}
print(json.dumps(summary, ensure_ascii=False, indent=2))
PY
```

## Reporting Format

Summarize the command output in a short, friendly report. Do not include raw JSON if the user asked for a human-readable report.

Daily report order:

1. One relaxed morning greeting.
2. `available_count`, phrased as remaining reset count.
3. A table sorted from the soonest expiry to the latest expiry.
4. A 48h/24h expiry reminder inside the same 09:00 daily report.
5. One light Codex usage tip based on the official-source tip pool below.

Recommended fields:

| status | title | granted_at 北京时间 | expires_at 北京时间 | 剩余 |
|---|---|---:|---:|---:|
| available | Full reset (Weekly + 5 hr) | 2026-06-27 07:54:54 | 2026-07-27 07:54:54 | 约 30 天 |

Expiry reminders:

- If any credit has `alert = urgent_24h`, say it will expire within 24 hours and strongly recommend using it today for a valuable Codex task.
- Else if any credit has `alert = soon_48h`, say it will expire within 48 hours, make the reminder more visible than normal, and suggest planning one high-value task soon.
- Else say there are no credits expiring within 48 hours.
- Do not create extra scheduled notifications for these thresholds; include them only in the once-daily 09:00 report.

## Morning Tone And Tips

Use a light, humorous tone, but keep the report compact. Avoid fake quotes or claiming the wording is official. Say the tip is "based on Codex docs" or "Codex 小技巧" rather than an official quote.

Greeting examples:

- `早上好，今天的 reset credits 天气预报来了。`
- `早，先看弹药，再决定今天让 Codex 干哪票大的。`
- `早上好，今天的额度小账本已送达。`

Official-source tip pool, rewritten casually:

- Based on Codex prompting guidance: include goal, context, constraints, and "done when" in bigger tasks. Casual version: `给 Codex 派活时，最好带上四件套：目标、上下文、限制、验收标准。少一点玄学，多一点可交付。`
- Based on Codex planning guidance: use Plan mode or ask Codex to interview you for ambiguous tasks. Casual version: `需求还像一团毛线时，先让 Codex 盘一盘计划；别急着开工，先把线头找出来。`
- Based on Codex verification guidance: ask Codex to test, lint, confirm behavior, and review the diff. Casual version: `让 Codex 改完别立刻鼓掌，顺手让它跑测试、看 diff、复述验收；这叫给作品过安检。`
- Based on AGENTS.md guidance: move repeated instructions into AGENTS.md. Casual version: `一句话说三遍，就该进 AGENTS.md 了。人类少复读，机器多记规矩。`
- Based on skill guidance: turn repeated workflows into skills. Casual version: `如果一个流程你已经让 Codex 做第三次了，可以考虑封成 skill；别让好习惯每天重新投胎。`
- Based on automation guidance: use automations for stable recurring checks. Casual version: `每天固定要查的东西，交给 automation；你的早晨不应该从复制粘贴开始。`
- Based on task sizing guidance: break complex work into smaller focused steps. Casual version: `大活别一口吞，切成几块喂给 Codex；它更好测，你也更好审。`
- Based on reasoning-level guidance: use lower reasoning for scoped tasks and higher reasoning for debugging or complex work. Casual version: `小修小补别开重型卡车；复杂排障再上高 reasoning，把额度花在刀刃上。`
- Based on context guidance: mention relevant files, errors, examples, or screenshots. Casual version: `别让 Codex 玩猜谜游戏；文件、报错、例子给齐，少走弯路。`
- Based on review guidance: use review workflows for high-signal checks. Casual version: `提交前让 Codex 当一回挑刺同事，专盯 bug、回归和风险点。`

## Daily Automation Prompt

When creating a recurring Codex automation, use a local cron automation. Schedule it once daily at 09:00 in the user's local timezone unless the user requests another time. Do not add separate 48-hour or 24-hour reminder runs.

Automation prompt:

```text
Use the codex-rate-limit-credits workflow to check https://chatgpt.com/backend-api/wham/rate-limit-reset-credits with the local ~/.codex/auth.json access token. Do not print access_token, refresh_token, cookies, Authorization headers, or full unique IDs. Report only available_count and each credit's status/title/granted_at/expires_at converted to Beijing time, plus derived remaining time from expires_at. Sort credits from soonest expiry to latest expiry. In this one daily 09:00 report only, add a stronger 48-hour expiring-soon reminder when applicable, and add an even more urgent 24-hour reminder when applicable. Do not create extra scheduled notifications for the 48-hour or 24-hour thresholds. Add one light humorous morning greeting and one casual Codex usage tip based on the official-source tip pool in the skill; do not claim the wording is an official quote. If HTTP 401, say the credential is expired or the Authorization header was not correctly sent. Return one concise inbox item whose title includes the available_count.
```
