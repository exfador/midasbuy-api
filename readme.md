# Midasbuy API for PUBG Mobile — Code Redemption & Player Lookup

Redeem a Midasbuy code for a PUBG Mobile account in one HTTP request. Send the **Player ID** and an **existing code** to `/redeem`. Delivery typically takes **2–10 seconds**, and the JSON response includes the player's nickname.

> [!IMPORTANT]
> **We do not sell UC.** Direct UC purchases are only planned. The **$50/month** subscription covers API access only. You supply the codes.
>
> **UC МЫ НЕ ПРОДАЁМ!** Покупка UC через API пока только в планах. За **$50 в месяц** вы получаете доступ к API для активации своих кодов Midasbuy по ID игрока PUBG Mobile.

[<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-api-access-2c6a.svg" alt="API access" align="absmiddle">](https://t.me/exfador) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-service-updates-4215.svg" alt="Service updates" align="absmiddle">](https://t.me/midasbuyapi)

![Midasbuy API](https://raw.githubusercontent.com/exfador/exfador/fdb1a880080dd2e3558e6246f057c2256d9ee6ba/assets/cxh-midasbuy-api.png)

[<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-quick-start-d125.svg" alt="Quick start" align="absmiddle">](#quick-start) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-endpoints-e84f.svg" alt="Endpoints" align="absmiddle">](#endpoints) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-rate-limits-3537.svg" alt="Rate limits" align="absmiddle">](#rate-limits) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-status-codes-11a2.svg" alt="Status codes" align="absmiddle">](#status-codes) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-errors-347b.svg" alt="Errors" align="absmiddle">](#error-messages)

## Endpoints

| Method | Endpoint | What you get |
| :--- | :--- | :--- |
| POST | [`/redeem`](#post-redeem) | Redeem a code by Player ID and get the recipient’s nickname on success. |
| POST | [`/info`](#post-info) | Check a PUBG Mobile player’s nickname, zone ID and ban status. |
| POST | [`/stats`](#post-stats) | Check subscription expiry, remaining minute and daily quotas, and lifetime success and failure counts. |
| POST | [`/history`](#post-history) | Review up to 500 recent redemption attempts, newest first. |

## Quick start

1. [Contact @exfador for API access](https://t.me/exfador) **($50/month)**. The Telegram bot issues your key.
2. Connect your own Midasbuy account in the bot and choose English or Russian for API messages.
3. Set `MIDASBUY_URL` to your API base URL without a trailing slash and `MIDASBUY_KEY` to your key. Set `PLAYER_ID` to the recipient’s PUBG Mobile ID. Keep the key on your server.

All four endpoints accept **POST** requests with a JSON body up to **16 KB**. Include the `x-key` and `Content-Type: application/json` headers in every request.

### Check a PUBG Mobile Player ID with cURL

```bash
curl -sS "$MIDASBUY_URL/info" \
  -H "x-key: $MIDASBUY_KEY" \
  -H 'Content-Type: application/json' \
  -d "{\"player_id\":\"$PLAYER_ID\"}"
```

Compare the returned `nickname` with the intended recipient. This lookup is optional and counts as a separate request.

### Redeem a Midasbuy code with cURL

Set `REDEEM_CODE` to a code you already own. **Running this request will attempt to redeem it.**

```bash
curl -sS "$MIDASBUY_URL/redeem" \
  -H "x-key: $MIDASBUY_KEY" \
  -H 'Content-Type: application/json' \
  -d "{\"player_id\":\"$PLAYER_ID\",\"code\":\"$REDEEM_CODE\"}"
```

Check `success` even when the HTTP status is `200`. If a request times out, check [redemption history](#post-history) before trying the same code again.

<details>
<summary><b>Python example · Look up a player with requests</b></summary>

```python
import os
import requests

response = requests.post(
    os.environ["MIDASBUY_URL"] + "/info",
    headers={"x-key": os.environ["MIDASBUY_KEY"]},
    json={"player_id": os.environ["PLAYER_ID"]},
    timeout=20,
)
response.raise_for_status()
player = response.json()
if not player["success"]:
    raise RuntimeError(player["message"])
print(player["nickname"], player["zone_id"], player["is_ban"])
```

</details>

<details>
<summary><b>Node.js example · Look up a player with fetch (ES module)</b></summary>

```js
const { MIDASBUY_URL, MIDASBUY_KEY, PLAYER_ID } = process.env;
const response = await fetch(MIDASBUY_URL + "/info", {
  method: "POST",
  headers: { "x-key": MIDASBUY_KEY, "Content-Type": "application/json" },
  body: JSON.stringify({ player_id: PLAYER_ID }),
  signal: AbortSignal.timeout(20000),
});
if (!response.ok) throw new Error("HTTP " + response.status);
const player = await response.json();
if (!player.success) throw new Error(player.message);
console.log(player.nickname, player.zone_id, player.is_ban);
```

</details>

## Midasbuy accounts and Telegram bot

| Feature | How it works |
| :--- | :--- |
| Account connection | Redemptions run through your own Midasbuy account. The bot stores your account cookies in encrypted form. |
| Multiple accounts | You can connect accounts from different regions. When one reaches its Midasbuy daily limit, the service switches to the next connected account. API key limits still apply. |
| Proxies | The bot stores your proxy settings. Several accounts can share one proxy. You can check its latency, IP address and location. |
| Tencent CAPTCHA | The service includes improved handling of Tencent CAPTCHA challenges. |
| Bot tools | Get your API key, view statistics, open help and choose Russian or English for API messages. |

## Rate limits

| Scope | Limit | Reset |
| :--- | :--- | :--- |
| API key · all endpoints | **5 requests per minute** | Rolling 60 seconds |
| API key · `/redeem` | **10,000 redemptions per day** | 00:00 MSK (UTC+3) |
| IP address | 30 requests per minute | Rolling 60 seconds |
| Server | 10 concurrent `/redeem` requests | As requests finish |

The daily quota and the minute limit both apply. At 5 requests per minute, a single key can make at most **7,200 requests in 24 hours**. Player lookups, statistics and history requests share that allowance with redemptions.

## Status codes

| HTTP | Meaning | What to check |
| :--- | :--- | :--- |
| `200` | Request processed | Read `success` and, if present, `message`. A code can still be rejected. |
| `400` | Validation failed | Check the JSON fields and the localized `message`. |
| `401` | Authentication failed | Verify `x-key` before retrying. The response is `{"detail":"error"}`. |
| `404` | Unknown path or wrong method | Check the URL and use `POST`. The response is `{"detail":"error"}`. |
| `429` | Rate limit, daily quota or server capacity reached | Check the [error message](#error-messages) and wait for the applicable limit to reset. |

**Security** — Ten consecutive invalid API key attempts from the same IP address trigger a **one-hour IP ban**. Keep API keys, account cookies and proxy credentials out of public repositories and logs.

## `POST /redeem`

Send the PUBG Mobile Player ID and your Midasbuy redemption code as strings. Replace the sample values with your own.

**Body**

```json
{ "player_id": "51569444543", "code": "EXAMPLE_CODE" }
```

**Success** (`HTTP 200`)

```json
{
  "success":  true,
  "message":  "Код успешно активирован — товар зачислен на аккаунт",
  "nickname": "GNCOD"
}
```

**Failure** (`HTTP 200`, `success: false`)

```json
{ "success": false, "message": "<localized error>" }
```

Possible reasons: invalid code · already used · expired · player not found ·
authorization outdated · generic failure. See **[<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/text-error-messages-fbca.svg" alt="Error messages" align="absmiddle">](#error-messages)**
for Russian and English examples.

---

## `POST /info`

Pass the Player ID as a string to check the nickname, zone and ban status without redeeming a code.

**Body**

```json
{ "player_id": "51569444543" }
```

**Success**

```json
{
  "success":   true,
  "player_id": "51569444543",
  "nickname":  "GNCOD",
  "zone_id":   "1",
  "is_ban":    false
}
```

**Failure** (`success: false`) — player not found · authorization outdated ·
generic failure. See **[<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/text-error-messages-fbca.svg" alt="Error messages" align="absmiddle">](#error-messages)**.

---

## `POST /stats`

Check when your subscription expires and how many requests and redemptions remain. The field names stay the same in both languages.

**Body**: `{}`

**Response**

```json
{
  "success": true,
  "key": {
    "expires_at":     1782384336,
    "expires_at_iso": "2026-06-25 10:45:36",
    "ttl_seconds":    2590409
  },
  "rate_limit_minute": {
    "max": 5, "used": 1, "remaining": 4, "window_seconds": 60
  },
  "daily_redeem": {
    "limit": 10000, "used": 2, "remaining": 9998,
    "reset_at":         1779829200,
    "reset_at_msk":     "2026-05-27 00:00:00 MSK",
    "reset_in_seconds": 35273,
    "timezone":         "MSK (UTC+3)"
  },
  "totals": { "success": 1, "fail": 1, "all_time": 2 }
}
```

| Field                          | Meaning                                    |
| :----------------------------- | :----------------------------------------- |
| `key.ttl_seconds`              | seconds until the subscription expires     |
| `rate_limit_minute.remaining`  | requests still allowed this minute         |
| `daily_redeem.remaining`       | `/redeem` calls left today                 |
| `daily_redeem.reset_in_seconds`| seconds until daily counter resets         |
| `totals`                       | lifetime success / fail / total for the key |

---

## `POST /history`

Recent `/redeem` attempts for the current API key, newest first.

**Body**

```json
{ "limit": 50 }
```

Set `limit` to an integer from `1` to `500`. The default is `50`.

**Response**

```json
{
  "success": true,
  "count":   1,
  "items": [
    {
      "created_at":     1779792974,
      "created_at_iso": "2026-05-26 10:56:14",
      "player_id":      "51569444543",
      "code":           "EXAMPLE_CODE",
      "success":        true
    }
  ]
}
```

---

## Error messages

The `message` field follows the language the key owner picked in the Telegram
bot (Russian or English). Switching the language in the bot takes effect
on the very next API call.

<details>
<summary><b><code>/redeem</code> — outcomes</b></summary>

| Reason                 | RU |
| :--------------------- | :-- |
| success                | Код успешно активирован — товар зачислен на аккаунт |
| invalid code           | Код недействителен. Проверьте правильность ввода |
| already used           | Этот код уже был активирован ранее |
| expired                | Срок действия кода истёк, активация больше недоступна |
| player not found       | Игрок с таким ID не найден. Проверьте Player ID и попробуйте снова |
| authorization outdated | Авторизация Midasbuy устарела. Обратитесь к администратору для обновления |
| generic failure        | Не удалось активировать код. Попробуйте позже или обратитесь к администратору |

| Reason                 | EN |
| :--------------------- | :-- |
| success                | Code redeemed successfully — the item has been delivered to the account |
| invalid code           | Code is invalid. Please check the value and try again |
| already used           | This code has already been redeemed |
| expired                | Code has expired and can no longer be redeemed |
| player not found       | Player with this ID was not found. Check the Player ID and try again |
| authorization outdated | Midasbuy authorization is outdated. Please contact the administrator |
| generic failure        | Failed to redeem the code. Try again later or contact the administrator |

</details>

<details>
<summary><b><code>/info</code> — outcomes</b></summary>

| Reason                 | RU |
| :--------------------- | :-- |
| player not found       | Игрок с таким ID не найден. Проверьте Player ID и попробуйте снова |
| authorization outdated | Авторизация Midasbuy устарела. Обратитесь к администратору для обновления |
| generic failure        | Не удалось получить информацию об игроке. Попробуйте позже |

| Reason                 | EN |
| :--------------------- | :-- |
| player not found       | Player with this ID was not found. Check the Player ID and try again |
| authorization outdated | Midasbuy authorization is outdated. Please contact the administrator |
| generic failure        | Failed to retrieve player info. Please try again later |

</details>

<details>
<summary><b>Quota errors — <code>HTTP 429</code></b></summary>

| Reason            | RU |
| :---------------- | :-- |
| 5/min per key     | Слишком много запросов. Лимит: 5 в минуту. Подождите немного |
| 10000/day per key  | Достигнут суточный лимит активаций (10000 в сутки). Счётчик обнулится в 00:00 по МСК |
| server overloaded | Сервер сейчас перегружен. Повторите запрос через несколько секунд |

| Reason            | EN |
| :---------------- | :-- |
| 5/min per key     | Too many requests. Limit: 5 per minute. Please slow down |
| 10000/day per key  | Daily redeem limit reached (10000 per day). Counter resets at 00:00 MSK |
| server overloaded | Server is currently overloaded. Please retry in a few seconds |

</details>

---

## Roadmap — UC purchases are not available

**We do not sell PUBG Mobile UC.** Direct purchases and `/codes` are planned features only. There is no confirmed launch date.

| Planned feature | Proposed details |
| :--- | :--- |
| Payment options | USDT (TRC-20), TON or BTC, with the price locked at purchase |
| UC denominations | 60, 325, 660, 1,800, 3,850 and 8,100 UC |
| Code storage | Purchased codes would stay in `/codes` without expiring until redeemed by Player ID in one request. |

## Contacts

- **API subscription · $50/month** — [@exfador](https://t.me/exfador)
- **Service updates** — [@midasbuyapi](https://t.me/midasbuyapi)
