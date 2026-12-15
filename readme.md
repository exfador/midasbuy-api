![Midasbuy API — a supply drop at sunset](./midasbuy-api.png)

# Midasbuy API for PUBG Mobile

**Midasbuy API** is an independent HTTP API for PUBG Mobile player lookup and code redemption. Check the recipient’s nickname with `/info` or send a **Player ID** and an existing code directly to `/redeem`. Delivery typically takes **2–10 seconds**. The success response includes the nickname.

[COXERHUB API docs](https://coxerhub.com/midasbuy/) · [Документация на русском](./README.ru.md) · [OpenAPI 3.0](./openapi.json) · [Code examples](#quick-start)

> [!IMPORTANT]
> **We do not sell UC.** Direct UC purchases are only planned. You provide the codes.
>
> **UC МЫ НЕ ПРОДАЁМ!** Покупка UC через API пока только в планах. Подписка даёт доступ к API для активации ваших кодов.

**$50/month for API access** · [Get a key from @exfador](https://t.me/exfador) · [Service updates](https://t.me/midasbuyapi)

[Quick start](#quick-start) · [Endpoints](#endpoints) · [Accounts](#accounts-and-telegram-bot) · [Limits](#rate-limits) · [Errors](#errors) · [FAQ](#frequently-asked-questions) · [Roadmap](#roadmap)

## Endpoints

| POST | What it does |
| :--- | :--- |
| [`/redeem`](#redeem-a-code) | Applies a code to a Player ID and returns the nickname on success. |
| [`/info`](#look-up-a-player) | Checks the nickname, zone ID and ban status. |
| [`/stats`](#check-your-subscription) | Shows subscription expiry, remaining quotas and lifetime results. |
| [`/history`](#review-redemptions) | Lists up to 500 recent attempts, newest first. |

## Quick start

**Using an API client?** Import [openapi.json](./openapi.json) as an OpenAPI 3.0 definition. Select the COXERHUB server after confirming its address in the [Telegram bot](https://t.me/midasbuyapi_bot). Configure the `x-key` header locally and try `POST /info` first. The examples below use the same request bodies.

1. [Contact @exfador](https://t.me/exfador) for access. The Telegram bot issues your API key.
2. Connect your Midasbuy account in the bot. Choose English or Russian for response messages.
3. Set the environment variables below on your server. Use the base URL provided with your access, without a trailing slash.

```bash
export MIDASBUY_URL='https://coxerhub.com/midasbuy'
export MIDASBUY_KEY='<api-key>'
export PLAYER_ID='<player-id>'
```

Confirm the base URL in the bot before using a key. Send **POST** requests with an `x-key` header and a JSON body up to **16 KB**.

### Verify the recipient with cURL

```bash
curl -sS "$MIDASBUY_URL/info" \
  -H "x-key: $MIDASBUY_KEY" \
  -H 'Content-Type: application/json' \
  -d "{\"player_id\":\"$PLAYER_ID\"}"
```

Check the returned `nickname` before redeeming. This optional lookup counts as one request and leaves the code unused.

<details>
<summary><b>Python · Check a Player ID with requests</b></summary>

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
data = response.json()
if not data["success"]:
    raise RuntimeError(data["message"])
print(data["nickname"], data["zone_id"], data["is_ban"])
```

</details>

<details>
<summary><b>Node.js · Check a Player ID with fetch</b></summary>

Save as `lookup.mjs` and run `node lookup.mjs` in the same environment.

```js
const env = process.env;
const res = await fetch(env.MIDASBUY_URL + "/info", {
  method: "POST",
  headers: {
    "x-key": env.MIDASBUY_KEY,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({ player_id: env.PLAYER_ID }),
  signal: AbortSignal.timeout(20000),
});
if (!res.ok) throw new Error("HTTP " + res.status);
const data = await res.json();
if (!data.success) throw new Error(data.message);
console.log(data.nickname, data.zone_id, data.is_ban);
```

</details>

### Submit a code with cURL

**This request attempts a real redemption.** Use a code you own and confirm the Player ID first.

```bash
export REDEEM_CODE='<your-code>'
curl -sS "$MIDASBUY_URL/redeem" \
  -H "x-key: $MIDASBUY_KEY" \
  -H 'Content-Type: application/json' \
  -d "{\"player_id\":\"$PLAYER_ID\",\"code\":\"$REDEEM_CODE\"}"
```

Read `success` in the JSON response. An HTTP `200` alone does not confirm delivery. If the connection drops, check [history](#review-redemptions) before sending the same code again.

## Accounts and Telegram bot

- **Your Midasbuy account.** The bot connects your own account using its cookies. Redemptions run through that account. The service stores cookies in encrypted form.
- **Multiple accounts and regions.** When one account reaches its daily Midasbuy limit, the service switches to the next connected account. The API key keeps its own quotas.
- **Your proxies.** Manage proxy settings in the bot, share a proxy across accounts and check its latency, IP address and location.
- **Tencent CAPTCHA.** The service includes improved handling of Tencent CAPTCHA challenges.
- **Bot controls.** Get your key, view statistics, open help and select English or Russian. The new language applies to `message` on the next request.

Keep API keys, cookies, proxy credentials and unused codes out of public repositories and logs.

## API reference

### Redeem a code

`POST /redeem` takes two strings. Pass the PUBG Mobile Player ID and the existing Midasbuy code.

```json
{
  "player_id": "51569444543",
  "code": "EXAMPLE_CODE"
}
```

**Successful redemption**

```json
{
  "success": true,
  "message": "Code redeemed successfully — the item has been delivered to the account",
  "nickname": "GNCOD"
}
```

**Rejected code**

```json
{
  "success": false,
  "message": "This code has already been redeemed"
}
```

An invalid or expired code, an unknown player or outdated Midasbuy authorization can also produce `success: false`. See [errors](#errors) for the corresponding messages.

### Look up a player

`POST /info` checks a PUBG Mobile account without using a code.

```json
{ "player_id": "51569444543" }
```

**Player found**

```json
{
  "success": true,
  "player_id": "51569444543",
  "nickname": "GNCOD",
  "zone_id": "1",
  "is_ban": false
}
```

`zone_id` identifies the player’s zone. A value of `true` in `is_ban` indicates a ban. If the lookup fails, check `message` before proceeding.

### Check your subscription

Send `{}` to `POST /stats`. The response includes the subscription expiry, remaining requests in the rolling minute, daily redemption quota and lifetime totals for the key.

```json
{
  "success": true,
  "key": {
    "expires_at": 1782384336,
    "expires_at_iso": "2026-06-25 10:45:36",
    "ttl_seconds": 2590409
  },
  "rate_limit_minute": {
    "max": 5,
    "used": 1,
    "remaining": 4,
    "window_seconds": 60
  },
  "daily_redeem": {
    "limit": 10000,
    "used": 2,
    "remaining": 9998,
    "reset_at": 1779829200,
    "reset_at_msk": "2026-05-27 00:00:00 MSK",
    "reset_in_seconds": 35273,
    "timezone": "MSK (UTC+3)"
  },
  "totals": {
    "success": 1,
    "fail": 1,
    "all_time": 2
  }
}
```

In this example, the key has four requests left in the current window. `ttl_seconds` counts down to subscription expiry, while `reset_in_seconds` counts down to the next daily reset.

### Review redemptions

`POST /history` returns attempts for the current key, newest first. Set `limit` from `1` to `500`. Omit it to use the default of `50`.

```json
{ "limit": 1 }
```

**Most recent attempt**

```json
{
  "success": true,
  "count": 1,
  "items": [
    {
      "created_at": 1779792974,
      "created_at_iso": "2026-05-26 10:56:14",
      "player_id": "51569444543",
      "code": "EXAMPLE_CODE",
      "success": true
    }
  ]
}
```

The outer `success` describes the history request. Each entry has its own `success` flag for that redemption. History contains codes, so avoid sharing unredacted responses.

## Rate limits

| Scope | Limit |
| :--- | :--- |
| API key | **5 requests** per rolling 60 seconds across all endpoints |
| API key | **10,000 redemptions** per day, reset at **00:00 MSK** (UTC+3) |
| IP address | 30 requests per rolling 60 seconds |
| Server | 10 concurrent `/redeem` requests |

Check `daily_redeem.limit` in [`POST /stats`](#check-your-subscription) for the quota applied to your key. Both key limits apply. At five requests per minute, a single key can make at most **7,200 requests in 24 hours**. Each lookup, stats or history request uses one of those requests.

**Invalid keys.** Ten consecutive `401` responses from the same IP address trigger a **one-hour IP ban**.

## Errors

| HTTP | How to handle the response |
| :--- | :--- |
| `200` | Read `success`. If false, inspect the localized `message`. |
| `400` | Check the JSON fields. The body includes `success: false` and a validation message. |
| `401` | Stop retrying and verify your API key. |
| `404` | Check the path and method. All four endpoints use POST. |
| `429` | Check which limit was reached. Wait for the window to clear, the daily reset or the server to become available. |

Both `401` and `404` return `{"detail":"error"}`. Use the status and `success` field in your application logic. The wording of `message` depends on the language selected in the bot.

<details>
<summary><b>Redemption and player lookup messages · English</b></summary>

- **Invalid code** — Code is invalid. Please check the value and try again
- **Already used** — This code has already been redeemed
- **Expired** — Code has expired and can no longer be redeemed
- **Player not found** — Player with this ID was not found. Check the Player ID and try again
- **Authorization outdated** — Midasbuy authorization is outdated. Please contact the administrator
- **Redemption failed** — Failed to redeem the code. Try again later or contact the administrator
- **Lookup failed** — Failed to retrieve player info. Please try again later

</details>

<details>
<summary><b>Сообщения об активации и проверке игрока · Русский</b></summary>

- **Успешная активация** — Код успешно активирован — товар зачислен на аккаунт
- **Неверный код** — Код недействителен. Проверьте правильность ввода
- **Повторная активация** — Этот код уже был активирован ранее
- **Истёкший код** — Срок действия кода истёк, активация больше недоступна
- **Игрок не найден** — Игрок с таким ID не найден. Проверьте Player ID и попробуйте снова
- **Авторизация** — Авторизация Midasbuy устарела. Обратитесь к администратору для обновления
- **Ошибка активации** — Не удалось активировать код. Попробуйте позже или обратитесь к администратору
- **Ошибка проверки** — Не удалось получить информацию об игроке. Попробуйте позже

</details>

<details>
<summary><b>Quota and capacity messages · HTTP 429 · EN / RU</b></summary>

**Minute limit**

- Too many requests. Limit: 5 per minute. Please slow down
- Слишком много запросов. Лимит: 5 в минуту. Подождите немного

**Daily quota**

- Daily redeem limit reached (10000 per day). Counter resets at 00:00 MSK
- Достигнут суточный лимит активаций (10000 в сутки). Счётчик обнулится в 00:00 по МСК

**Server busy**

- Server is currently overloaded. Please retry in a few seconds
- Сервер сейчас перегружен. Повторите запрос через несколько секунд

</details>

## Frequently asked questions

### Is this the official Midasbuy API?

This is an independent service for developers integrating PUBG Mobile code redemption. The documentation covers this service’s endpoints. It does not grant access to Tencent’s partner systems.

### Can I check a PUBG Mobile nickname without redeeming a code?

Yes. Send only `player_id` to [`/info`](#look-up-a-player). You get the nickname, zone and ban status. This endpoint does not validate codes.

### What if I lose the response after submitting a code?

Check [`/history`](#review-redemptions) for the same Player ID and code. If that entry shows `success: true`, the redemption succeeded. A missing entry alone does not establish failure. If the result remains unclear, [contact support](https://t.me/exfador) before retrying.

## Roadmap

**We do not sell PUBG Mobile UC.** Direct purchases and `/codes` are only planned. There is no confirmed release date.

- **Payments** — USDT (TRC-20), TON or BTC, with the price locked at purchase.
- **Planned amounts** — 60, 325, 660, 1,800, 3,850 and 8,100 UC.
- **Code storage** — Purchased codes would remain in `/codes` without expiring. You would redeem a stored code by Player ID in one request.

---

[API access · $50/month](https://t.me/exfador) · [Telegram updates](https://t.me/midasbuyapi) · [Back to top](#midasbuy-api-for-pubg-mobile)
