---
name: currency-rates
description: Official TCMB exchange rates for foreign-currency receipts. Use when converting a receipt, invoice or expense amount to TRY, or when asked for the TCMB rate on a date.
---

# Currency rates (TCMB)

The `currency-rates` service returns the TCMB rate that legally applies to each receipt: the last TCMB announcement strictly before the receipt date (VAT Law Art. 26). It handles weekends, holidays and per-100 currencies for you. The service is the single source of truth for rates; you only extract inputs, call it, and apply the result.

## Setup

- `CURRENCY_RATES_TOKEN` holds the client token (`car_…`). Reference it only as `$CURRENCY_RATES_TOKEN`; the token stays out of the conversation, files and logs.
- `CURRENCY_RATES_URL` optionally overrides the endpoint. Default: `https://currency-rates.centerautomation.workers.dev/rates`.

If the token variable is empty, stop and ask the user to set it.

## Steps

1. **Extract pairs.** For every foreign-currency amount, take:
   - `date`: the date printed on the receipt, as `YYYY-MM-DD`.
   - `currency`: the ISO 4217 code in uppercase (`USD`, `EUR`, `JPY`). Map symbols and names to codes (`$` with a US issuer → `USD`, `€` → `EUR`); when a symbol is ambiguous, ask.

   Leave TRY amounts out; they need no rate. Done when every foreign amount has a pair or an open question.
2. **Batch.** Send at most 100 pairs and at most 10 distinct dates per request; split larger sets into several requests. Repeated pairs are fine.
3. **Call the service.**

   ```sh
   curl -sS -X POST "${CURRENCY_RATES_URL:-https://currency-rates.centerautomation.workers.dev/rates}" \
     -H "Authorization: Bearer $CURRENCY_RATES_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"pairs":[{"date":"2026-11-02","currency":"USD"}]}'
   ```

   The response is a JSON array with one row per pair, in input order.
4. **Convert.** For each success row: `TRY = amount × buying ÷ unit`.
   - Use `buying` (TCMB forex buying). Use `effectiveBuying` only when the user's accounting rule asks for the banknote rate; `null` means TCMB published none.
   - Rates are strings; parse them as decimals and keep full precision until the end. Round only the final TRY amount, to 2 decimals unless the user's rules say otherwise.
   - `unit` is 100 for some currencies (JPY): always divide by it.
5. **Record the evidence.** Next to every converted amount, keep `rateDate`, `bulletinNo`, `buying` (or `effectiveBuying`), `unit` and `source`. These let an accountant verify the figure against the official bulletin.

Done when every pair has either a converted TRY amount with its evidence, or an error handled per the table below.

## Error rows

Error rows carry `error: {code, message}` and no rate. Other rows in the same response stay valid.

| Code | Action |
|---|---|
| `INVALID_DATE`, `FUTURE_DATE` | Re-read the receipt date; ask the user if it is unclear. |
| `INVALID_CURRENCY` | Fix the code (three uppercase letters). |
| `TRY_NOT_ALLOWED` | Drop the pair; the amount is already TRY. |
| `CURRENCY_NOT_PUBLISHED` | TCMB doesn't publish this currency. Report it; it needs manual handling. |
| `NO_ANNOUNCEMENT` | No TCMB bulletin in the 15 days before the date. Report it for manual handling. |
| `TOO_MANY_DATES` | Resend these pairs in a smaller request. |
| `UPSTREAM_UNAVAILABLE` | TCMB was unreachable. Retry these pairs once after a short wait; if they fail again, report them. |

## Request errors

Non-200 responses have the body `{"error": {"code", "message"}}`.

| Status | Action |
|---|---|
| 400 `INVALID_REQUEST` | Fix the request body (shape, empty `pairs`, over 100 pairs). |
| 401 `UNAUTHORIZED` | The token is missing, wrong or revoked. Ask the user to check `CURRENCY_RATES_TOKEN`. |
| 503 `AUTH_UNAVAILABLE` | Retry once after a few seconds. |

Every rate comes from the service. When it can't provide one, report the gap rather than filling it from memory or another source: an unverifiable rate is worse than a missing one.

The full request and response schema is in [openapi.json](openapi.json).
