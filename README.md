# Privacy Receipt — BNB Chain Privacy Hackathon (AnomaPay track)

Pay privately, prove selectively. A public onchain payment leaks payer, payee,
amount and memo to anyone; a shielded AnomaPay-style payment hides them — but
payroll, merchants and auditors still need proof. Privacy Receipt makes that
trade-off tangible in 30 seconds.

## Demo (index.html, zero dependencies, open in any browser)

1. **Make a payment** — payroll / merchant checkout / freelance scenarios.
2. **What the world sees** — toggle Public chain vs Shielded view: every field
   flips from leaked (red) to hidden (green).
3. **Selective-disclosure receipt** — prove one statement (“received ≥ $1,000
   this month”, “invoice paid in full”) and reveal nothing else. Receipt hash
   is SHA-256 over payment fields + claim via WebCrypto, computed locally.

Honest scope: this is an LLM-assisted, non-code-track explainer/demo (explicitly
welcomed by the AnomaPay track). The hash illustrates selective disclosure; it
is **not** a zero-knowledge proof and no real funds or wallets are involved.
Interface patterns adapted from our Funding & Basis Monitor dashboard.

## Why it fits AnomaPay
AnomaPay-style shielded intents solve payment privacy; the missing product
surface is programmable disclosure for accounting. Privacy Receipt is that
surface: a receipt that reveals a chosen predicate and nothing else.

## Files
- `index.html` — the whole demo (inline CSS/JS)
- `SUBMISSION.md` — HackQuest submission copy, X post draft, video script
