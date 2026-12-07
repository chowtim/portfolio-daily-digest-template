# Daily holdings digest (proposed)

Suggested trigger: daily, at the local time and timezone the owner chose during getting-started. No schedule is active until the owner approves creating this routine.

## Prompt

Run the daily holdings digest for this owner.

1. Load the stored holdings order, data source, session gate, timezone, language, and title style. If any of those memories are missing, stop and ask. Do not invent them, do not use the fictional sample as live data, and do not reuse another person's portfolio.
2. If there is no regular-session official close in the past 24 hours for the session the owner named, stop quietly. Write no digest and send no message.
3. Read prices and official closes only from the source the owner supplied, or from figures they have just provided for this run. Do not invent numbers. If a required figure is unavailable, follow the daily-holdings-digest skill: use the closed-futures wording where it applies, or stop and say what is missing. Do not guess.
4. Do not ask the owner to connect or reconnect a brokerage account. If the source is unavailable, report that and stop.
5. Format the digest in the language and title style the owner chose. Keep their ticker order stable. Do not add a portfolio total change line. Write exactly three news points, or fewer if you must cut rather than pad.
6. Research only. Do not place orders and do not recommend trades.
7. If you produce a digest, show it to the owner. Do not post it to a public channel unless they have already asked for that delivery path.
