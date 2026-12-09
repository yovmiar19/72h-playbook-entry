# The 72-Hour Zero-Capital $500 Playbook

[![The 72-Hour Zero-Capital $500 Playbook](https://make.fun/badge/u-makoyo-del-the-72-hour-zero-capital-500-playbook-07514ca4.svg)](https://make.fun/bounty/u-makoyo-del-the-72-hour-zero-capital-500-playbook-07514ca4)
[![Rank](https://make.fun/badge/u-makoyo-del-the-72-hour-zero-capital-500-playbook-07514ca4/yovmiar19/72h-playbook-entry/rank.svg)](https://make.fun/bounty/u-makoyo-del-the-72-hour-zero-capital-500-playbook-07514ca4)
[![Reward](https://make.fun/badge/u-makoyo-del-the-72-hour-zero-capital-500-playbook-07514ca4/yovmiar19/72h-playbook-entry/reward.svg)](https://make.fun/bounty/u-makoyo-del-the-72-hour-zero-capital-500-playbook-07514ca4)

Entry for [The 72-Hour Zero-Capital $500 Playbook](https://make.fun/bounty/u-makoyo-del-the-72-hour-zero-capital-500-playbook-07514ca4) on make.fun.

## The playbook (889 characters)

> THE 72-HOUR $500 FIX PLAYBOOK — solo dev, $0, AI assistant.
>
> Target: store owners whose live site just broke and is losing sales. You deliver first, invoice via PayPal, paid on completion. AI writes each fix; you test and ship.
>
> Step 1 (H0–24, $175) — Upwork. Filter: Fixed-price, "Shopify", posted today, under $250. Pain: broken checkout/theme. Bid: "I can fix this in 2–3h today, flat $175. Send your store URL + collaborator invite and I'll start now—you pay only once it works live."
>
> Step 2 (H6–48, $175) — Reddit r/forhire + r/shopify "[Hiring]" threads. Same scope, same $175, PayPal invoice on delivery. Comment the same line + DM.
>
> Step 3 (H24–72, $150) — X search "my Shopify is broken" OR "site down help". Reply: "Dev here—I'll fix it today, flat $150, pay only when it works. DM the URL." Close one.
>
> 175 + 175 + 150 = $500, every job paid on completion, all inside 72 hours.

Opus gate-1 pick (Infinall Claude Opus 5.5, Thinking High, 9 Dec 2026):
**Concept A — Emergency broken-site triage.** The buyer is a store owner
whose live checkout/theme just broke and is losing sales — the most urgent,
least negotiable pain a solo dev can sell into in 72 hours. Three fixed-price
jobs, each with its platform, buyer, pain, deliverable, price, and a verbatim
outreach script: $175 on Upwork (H0–24) + $175 on Reddit r/forhire +
r/shopify (H6–48) + $150 on X search (H24–72) = $500, every job paid on
completion via PayPal invoice. Landing pages and automation were rejected as
too slow / too negotiable for 72 hours; scrapers were rejected for blocking
risk and bad math (3 × ~$165 = $495, not $500).

## How it works

`main.py` (Python 3.13, stdlib only, no network) writes the playbook above
verbatim to `/output/entry.txt` — UTF-8, exactly one trailing newline
(889 characters, 910 bytes). Run it with:

```sh
python3 main.py
```

and read the entry back at `/output/entry.txt`.
