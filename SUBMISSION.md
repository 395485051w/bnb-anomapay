# BNB Privacy Hackathon — submission pack (AnomaPay track, deadline 2027-01-15 23:59 UTC / Beijing 01-16 07:59)

Status: registered on HackQuest as Wenjie Lin (2026-12-16). Project built 2026-12-16.
Remaining before submit: public GitHub repo, hosted demo page, X intro post, video pitch upload, then HackQuest submit form. No payment/KYC expected; stop and report if demanded.

## Project name
Privacy Receipt — Pay privately, prove selectively

## One-liner
Shielded payments hide everything; accounting needs proof. Privacy Receipt shows the public-vs-shielded leak side by side, then generates a selective-disclosure receipt that proves one fact and reveals nothing else.

## Description (paste-ready)
Salary privacy is normal offchain and impossible on a transparent chain: one address lets anyone graph an employee's income, a merchant's revenue, or a freelancer's client list. AnomaPay-style shielded payments fix the leak, but pure opacity breaks payroll, checkout and audit. The missing piece is programmable disclosure.

Privacy Receipt is an interactive demo of that missing surface, built for the AnomaPay track's LLM-assisted / non-code category:
1. Make a simulated payment (payroll, merchant checkout, freelance).
2. Toggle Public chain vs Shielded view — payer, payee, amount, memo and timing flip from leaked to hidden.
3. Generate a selective-disclosure receipt proving a single statement ("received at least $1,000 this month", "invoice paid in full") while payer, exact amount and memo stay hidden. The receipt hash (SHA-256 via WebCrypto, computed locally) illustrates the disclosure binding.

Honest scope: demo/explainer only, synthetic local data, no wallet, no real funds; the hash is an illustration of selective disclosure, not a ZK proof. Interface patterns adapted from our Funding & Basis Monitor dashboard.

## X intro post draft
Your salary is public if you're paid onchain. Anyone can graph your income from one address.
Privacy Receipt: shielded payment view vs public leak, side by side — then prove "paid ≥ $1,000" without revealing payer or amount.
Built for @BNBCHAIN Privacy Hackathon, AnomaPay track. Demo: <LINK>

## Video pitch script (~90s, screen-record index.html)
0:00 "If your company pays you onchain, your salary is public. Watch."
0:10 Send payroll payment $2,400. Public view: payer, payee, amount, memo — all leaked.
0:30 Toggle Shielded: everything hidden, public learns only that a valid payment happened.
0:50 "But my landlord needs proof of income." Generate receipt: ≥$1,000 TRUE, exact amount still hidden.
1:10 "Shielded payments plus programmable disclosure is the AnomaPay product surface. This is Privacy Receipt."
1:25 End card: repo + demo links.

## Checklist
- [ ] Create public GitHub repo, push index.html/README/SUBMISSION
- [ ] Enable GitHub Pages demo, verify live
- [ ] Record + upload video pitch (YouTube unlisted ok if rules allow)
- [ ] Post X intro, save link
- [ ] HackQuest submit: repo + demo + X post + video; select AnomaPay track
- [ ] Screenshot confirmation, report to Lin
