# Redaction guide

What you may include in this repository, and what you must strip before you share, publish, or import a copy.

## Safe to include

- Field names, section order, and the no-close / closed-futures rules
- Setup questions that a new owner answers for themselves
- Proposed daily-run prompts with no live schedule identifiers
- Fictional tickers and fictional percentages clearly marked as fictional
- Language and wording rules, including the teaching-template note to use「下周」rather than「下週」when the digest is in Chinese

## Must stay out

- Real holdings, share quantities, and cash balances
- Broker account numbers, login secrets, tokens, and connection methods
- Named brokerage products, and any instruction to connect or reconnect a broker
- Real tickers from a private portfolio when those tickers would identify the owner
- Live prediction numbers tied to a real account
- Order tickets and trade confirmations
- Live system prompts, memories, or routines copied from an existing specialist assistant
- Credentials for any market-data source

## Before you share or publish this repository

1. Replace every real ticker with an inventable stand-in, or delete it. Public samples in this repository may use only EXGF, ABLU, and TQLN.
2. Mark every sample fictional in the file itself.
3. Delete screenshots of brokerage or market-data UIs.
4. Confirm no cash figures, quantities, or credentials remain.
5. Confirm getting-started still asks for a holdings list instead of shipping yours.
6. Confirm `.gitignore` excludes secrets, local env files, and local holdings or price exports.
7. Run your leak scanner if you keep one outside the public tree.

## Example policy

Public samples may use the fictional tickers EXGF, ABLU, and TQLN. State that they are fictional in the same file.
