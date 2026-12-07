# Digest format

Reference for the daily holdings digest. Mirror this structure. Do not invent extra sections unless the operator asks.

## When to produce a digest

Produce a digest only when a US regular-session official close exists in the past 24 hours.

If that close is missing, write no digest and do not send a message.

## Title line

Format:

```
持倉日報｜YYYY-MM-DD（weekday）
```

Rules:

- Use the owner's timezone for the calendar date. This is the teaching-template Chinese title shape; the owner timezone is chosen at setup, not fixed to Hong Kong.
- Weekday tokens are 一 through 日.
- Example shape: `持倉日報｜2026-12-08（一）`

## 摘要

List tickers in a fixed order chosen by the operator. One line per ticker.

Line shape:

```
名稱｜🔴 −x.xx%
```

or

```
名稱｜🟢 +x.xx%
```

Rules:

- Keep the operator's ticker order stable across days.
- Do not add a 組合 line.
- Do not add a total portfolio change line.
- Use fictional tickers in public examples.

## 預測

One of these exact shapes:

```
預測：🔴 X.XX%
```

```
預測：🟢 X.XX%
```

```
預測：期貨休市，暫無數字
```

Use the third form when US equity or gold futures are shut.

## 大新聞

Exactly three points.

Rules:

- Plain middle-school Chinese
- Each point 30 characters or fewer
- No filler
- No broker marketing language

## Sections to skip by default

- Add-capital score
- Recurring contribution block

Add those only when the operator asks.

## Chinese wording

When the digest mentions the coming week in Chinese, use「下周」and not「下週」.

## Length

Keep the whole digest short. Prefer deletion over a fourth news point.

## Safety

Research only. Do not place orders. Do not publish real holdings, quantities, cash balances, or broker connection methods in a public repository.
