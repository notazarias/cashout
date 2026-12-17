# CashOut

CashOut is a poker bankroll tracker for home games: track buy-ins and cash-outs live, then see who owes whom without doing the math by hand.

**[Try the live demo](https://cashout-jet.vercel.app/)**


<img width="1505" height="853" alt="Screenshot 2026-12-17 at 12 26 26 AM" src="https://github.com/user-attachments/assets/6d572553-99c7-4293-96ca-da05926683f1" />



## What it does

- **Live tables:** Track buy-ins and cash-outs in real time as friends play.
- **Guest access:** Join with a table code without creating an account, or sign in by email or with Google.
- **Automatic settlement:** Turn players' final balances into a list of who should pay whom and how much. Direct settlement groups what players owe to reduce the number of payments.

## How a game flows

1. **Host:** Create a table and share its join code.
2. **Join:** Friends enter the code, with or without an account.
3. **Play:** Record buy-ins and cash-outs as they happen.
4. **Settle:** Close the table to see the suggested payments.

## How I built it

I built and deployed CashOut as a solo project. The frontend uses **React, TypeScript, and Vite**. **Supabase** handles authentication, the Postgres database, and real-time updates. **Vercel** hosts the app, and **Sentry** tracks errors.

I used **Claude** to help build the UI and the Supabase backend, including polishing touch targets on mobile. Settlement uses deterministic TypeScript logic, not an AI model.

## Security and testing

- **Database access:** I designed Postgres row-level security policies and tested them with simulated user identities to check that users couldn't read or change data outside their permissions.
- **Rate limiting:** I added rate limits to table-code joins and fixed a transaction issue that prevented failed attempts from being recorded reliably.
- **Account deletion:** The repo includes an [account-deletion runbook](docs/account-deletion.md).
