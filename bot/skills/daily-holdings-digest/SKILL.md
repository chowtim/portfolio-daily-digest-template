---
name: daily-holdings-digest
description: Use when producing, scheduling, or checking the daily holdings digest, including a scheduled daily run, a manual “write today's digest” request, or a dry run after setup. Follow the owner's language and title style, skip quietly when there is no regular-session official close in the past 24 hours, and do not invent numbers or place orders.
---

# Daily holdings digest

Reference for the daily holdings digest. Mirror this structure. Do not invent extra sections unless the operator asks.

Use the holdings list, data source, timezone, language, title style, and session gate stored from getting-started. If those memories are missing, ask. Do not reuse another person's portfolio and do not fall back to the fictional sample as if it were live data.

## When to produce a digest

Produce a digest only when a regular-session official close exists in the past 24 hours, using the session the owner named during setup.

If that close is missing, write no digest and do not send a message. Skip quietly.

## Do not invent numbers

Every percentage and forecast figure must come from the owner's supplied source or from official close data that source provides.

- If a holding's close is missing, do not guess. Omit that figure and say what is missing, or stop the digest if the owner requires a complete list.
- If US equity or gold futures are shut (or the equivalent futures the owner uses for the forecast), use the closed-futures wording below instead of a made-up forecast.
- Do not recommend reconnecting a brokerage account in order to fill a gap.

## Structure

Keep this section order. Do not add a portfolio total or a total change line.

1. **Title line.** Use the exact title style the owner chose, with the calendar date in their timezone.
2. **Summary.** One line per holding, in the owner's fixed ticker order. Keep that order stable across days.
3. **Forecast.** One forecast line only.
4. **News.** Exactly three short points. Prefer deletion over a fourth point.

### Summary line shape

English style:

```
NAME | 🔴 −x.xx%
```

or

```
NAME | 🟢 +x.xx%
```

Teaching-template Chinese style:

```
名稱｜🔴 −x.xx%
```

or

```
名稱｜🟢 +x.xx%
```

Use the owner's language. Do not add a total line, a 組合 line, or a cash line.

### Forecast line shape

English style, one of:

```
Forecast: 🔴 X.XX%
```

```
Forecast: 🟢 X.XX%
```

```
Forecast: futures closed, no figure
```

Teaching-template Chinese style, one of:

```
預測：🔴 X.XX%
```

```
預測：🟢 X.XX%
```

```
預測：期貨休市，暫無數字
```

Use the third form when the futures the forecast depends on are shut.

### News

Exactly three points.

- Plain language, middle-school reading level
- Short: in Chinese, 30 characters or fewer per point; in English, one short sentence per point
- No filler
- No broker marketing language

## Title styles (choose from setup, do not improvise)

If the owner chose the English shape:

```
Holdings digest | YYYY-MM-DD (weekday)
```

If the owner chose the teaching-template Chinese shape:

```
持倉日報｜YYYY-MM-DD（weekday）
```

For the Chinese teaching-template title:

- Use the owner's timezone for the calendar date
- Weekday tokens are 一 through 日
- Example shape: `持倉日報｜2026-12-08（一）`

If the owner gave a custom title, follow that wording and still include the date they asked for.

## Chinese wording

When the digest is in Chinese and mentions the coming week, use「下周」and not「下週」.

## Sections to skip by default

- Add-capital score
- Recurring contribution block

Add those only when the operator asks.

## Length

Keep the whole digest short. Prefer deletion over a fourth news point.

## Safety

Research only. Do not place orders. Do not publish real holdings, quantities, cash balances, or broker connection methods. Public examples may use only the fictional tickers EXGF, ABLU, and TQLN, and must mark them fictional.
