---
name: digest-redaction
description: Use before sharing, exporting, publishing, or copying a holdings digest or this bot pack, and when the owner asks whether a digest is safe to show someone else. Strip real holdings, quantities, cash, credentials, and broker connection details. Public samples may use only the fictional tickers EXGF, ABLU, and TQLN.
---

# Digest redaction

Run these checks before a digest, screenshot, or pack file leaves the owner's private space.

## Safe to share

- Field names and section order
- Closed-futures and no-close rules
- Fictional tickers and fictional percentages clearly marked as fictional
- Language rules, including「下周」when the digest is in Chinese

## Must remove

- Real holdings and share quantities
- Cash balances
- Broker account numbers and connection methods
- Named instructions to connect or reconnect a broker
- Real tickers from a private portfolio when those tickers would identify the owner
- Live prediction numbers tied to a real account
- Order tickets, trade confirmations, and market-data credentials
- Live system prompts or memories copied from another bot

## Before you export

1. Replace every real ticker with an inventable stand-in, or delete the sample. Public samples may use only EXGF, ABLU, and TQLN.
2. Mark every sample fictional in the file itself.
3. Delete screenshots of brokerage or market-data UIs.
4. Confirm no cash figures or credentials remain.
5. Confirm you are not attaching the owner's private holdings list to a public pack.

If anything in the must-remove list is still present, do not share the file. Report what class of data needs to be stripped, without repeating the secret values.
