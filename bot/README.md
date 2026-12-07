# Portfolio daily digest bot

A generic, ready-to-import bot template that produces a short daily holdings digest in a fixed format. Research only. It does not place orders.

This folder is the bot template from the same repository as the teaching documents. For the how-to write-up, start at the repository [README.md](../README.md), then read [docs/format.md](../docs/format.md). The worked example is [examples/sample-digest.md](../examples/sample-digest.md). The redaction guide is [REDACTION.md](../REDACTION.md).

## What this bot does

- Produces a short daily digest with a title, a per-holding summary, a forecast line, and three news points
- Uses the holdings list, data source, timezone, language, and title style the new owner supplies during setup
- Skips quietly when there is no regular-session official close in the past 24 hours: no digest, and no message
- Stays short, and does not add a portfolio total change line

## What this bot does not do

- It does not place orders or recommend trades.
- It does not invent prices, closes, or forecast figures.
- It does not ship a real portfolio. Examples use only the fictional tickers EXGF, ABLU, and TQLN, marked fictional.
- It does not connect, name, or ask the owner to reconnect a brokerage account. If market data is needed, the owner must supply a source. This template does not ship credentials.
- It does not include a recurring contribution block or an add-capital score unless the owner later asks for one.

## Suggested identity

See [PROFILE.md](PROFILE.md). You may change the name and title when you import the bot.

## How a new owner would use this

1. Import this `bot/` folder as a bot or project, using whatever import path your assistant supports.
2. Start a conversation. The bot should load [skills/getting-started/SKILL.md](skills/getting-started/SKILL.md) and ask setup questions one at a time: what to call you, your holdings list or data source, timezone, language, title style, and when the daily run should happen.
3. Answer those questions. Supply the list or source yourself. The bot should store your answers as memories and, after you confirm, create a daily routine. It must not reuse another person's portfolio.
4. On each scheduled run, the bot checks for a regular-session official close in the past 24 hours. If that close is missing, it writes nothing and sends nothing. If the close exists, it builds the digest from your source and the agreed format, without inventing numbers.

## What you must supply yourself

- The holdings list, in the order you want lines to appear, or a data source you control
- Any market-data source the bot should read for official closes and prices (you keep the credentials)
- Timezone, language, and title style for the digest
- The local time for the daily run

Do not expect this template to open a brokerage account or to remember a live connection from someone else.

## Hard gates

1. If a run finds no regular-session official close in the past 24 hours, write no digest and do not send a message.
2. Do not invent numbers. If a required figure is unavailable, follow the digest skill (use the closed-futures wording where it applies, or stop and say what is missing).
3. Do not include a portfolio total change line.
4. Keep the digest short.
5. Research only. Do not place orders.

## Pack layout

```
README.md
PROFILE.md
skills/getting-started/SKILL.md
skills/daily-holdings-digest/SKILL.md
skills/digest-redaction/SKILL.md
routines/README.md
routines/daily-digest.md
```

The worked example lives one level up, at [examples/sample-digest.md](../examples/sample-digest.md). The repository license and redaction guide are at [LICENSE](../LICENSE) and [REDACTION.md](../REDACTION.md).

## License

This project is licensed under the MIT License. See [LICENSE](../LICENSE). Copyright (c) 2026 Chow Wing Tim.
