# Portfolio daily digest template

Teach a bot to produce a short daily holdings digest in a fixed format. Research only. Do not place orders.

This repository includes both teaching documents and a ready-to-use bot template. The teaching files explain the format. The `bot/` folder is a generic template you can import into an assistant, then complete setup yourself. Neither part ships a real portfolio, a named broker, or market-data credentials.

## What this covers

- Digest title, summary, forecast, and three news points
- Rules for closed futures and missing regular-session official closes
- Chinese wording choices that keep a Chinese digest short and consistent, including「下周」rather than「下週」
- A ready-to-import bot template in `bot/`, including getting-started questions and a proposed daily routine
- Optional language and title-style choices during bot setup. The teaching format in [docs/format.md](docs/format.md) stays the generic reference. It is not baked in as a live default for a new owner.

## What this does not cover

- Real holdings, quantities, or cash balances
- Named brokers, broker account numbers, or broker connection methods
- Order placement or trade execution
- Invented prices, closes, or forecast figures
- An add-capital score or a recurring contribution block unless the operator later asks for one

Public samples may use only the fictional tickers EXGF, ABLU, and TQLN, marked fictional in the same file.

## Who this is for

Operators who want a short, repeatable daily holdings digest in a fixed format, for research only. If you import the bot template, you supply your own holdings list or data source, timezone, language, title style, and run time. The template does not reuse another person's portfolio.

## Quick start

Teaching path (read and adapt the format):

1. Read [docs/format.md](docs/format.md). The teaching write-up uses a US regular-session official close as the no-digest gate.
2. Study [examples/sample-digest.md](examples/sample-digest.md). Every figure there is fictional. The file shows the same fictional day in an English title style and in the teaching-template Chinese shape. Neither sample is a live default.
3. Read [REDACTION.md](REDACTION.md) before you publish this repository or any fork.

Bot-template path (import and set up):

1. Read [bot/README.md](bot/README.md) and [bot/PROFILE.md](bot/PROFILE.md).
2. Import the `bot/` folder as a bot or project, using whatever import path your assistant supports.
3. Start a conversation. The bot should load [bot/skills/getting-started/SKILL.md](bot/skills/getting-started/SKILL.md) and ask setup questions one at a time, including language and title style. You may keep the teaching US regular-session gate or name another official cash-session close.
4. Supply the holdings list or data source yourself. Keep any credentials on your side.

## Repository layout

```
LICENSE
README.md
REDACTION.md
.gitignore
docs/format.md
examples/sample-digest.md
bot/README.md
bot/PROFILE.md
bot/skills/getting-started/SKILL.md
bot/skills/daily-holdings-digest/SKILL.md
bot/skills/digest-redaction/SKILL.md
bot/routines/README.md
bot/routines/daily-digest.md
```

Teaching docs stay under `docs/`. The worked example stays under `examples/`. The importable bot template lives only under `bot/`.

## Hard gates

1. If a run finds no regular-session official close in the past 24 hours, write no digest and do not send a message. The teaching format uses the US regular session for that gate.
2. Do not invent numbers. If a required figure is unavailable, follow the digest skill (use the closed-futures wording where it applies, or stop and say what is missing).
3. Do not include a portfolio total change line.
4. Keep the digest short.
5. Research only. Do not place orders.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE). Copyright (c) 2026 Chow Wing Tim.
