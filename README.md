# Micro-products by honru09

Small, single-purpose tools I built for my own work, packaged so other people can use them too.

**Disclosure:** these are my own paid products. The free checklists and samples below are complete on their own — you don't need to buy anything to use them.

## 1. Never Double-Text a Lead Again — Follow-up Automation Reliability Kit — $19

For anyone whose follow-up automation double-sends, fires after a booking, or silently stops.

Free checklist (the short version of what's in the kit):

- Give every follow-up a stable idempotency key (lead + step), and check it before sending — never after.
- Re-check the "already replied / already booked" state at send time, not at schedule time. The gap between the two is where double-sends live.
- Make the worker claim a job atomically (one UPDATE … WHERE status='pending'), so two workers can't send the same step.
- Log the decision, not just the send: "skipped because booked at 14:02" is what saves you when a client asks why.
- Add a dead-man's switch: if no follow-ups fired in 24h and the queue isn't empty, alert yourself. Silent stoppage is the most common failure.
- Test the ugly paths: duplicate webhook, reply arriving mid-sequence, timezone/DST boundary, worker killed between claim and send.

The kit packages this as a runnable Python demo with tests (duplicate events, reply-mid-sequence, booking cancellation) plus a demo video and expected outputs, so you can see the failure modes reproduced before wiring the pattern into your own stack.

👉 [Get the kit — $19](https://buy.stripe.com/aFa4gAdXw2nx1kp8Nc3Nm03)

## 2. Visa Requirements Dataset Snapshot + Field Dictionary — $9.99

A machine-readable snapshot of visa requirements: every passport × every destination (39,402 routes), with status (`visa free`, `visa on arrival`, `e-visa`, `eta`, `visa required`, `no admission`), maximum stay where an official source states one, a verified flag, the last-verified date, and the official source behind each verified row.

Sample of the schema:

```csv
passport_code,passport,destination_code,destination,status,max_stay_days,verified,last_verified,source_url,source_name
AD,Andorra,AE,United Arab Emirates,visa free,30,True,2026-10-25,https://u.ae/...,UAE Government Portal
```

Maintained alongside [visafreely.com](https://visafreely.com), where each route has a human-readable page naming its source. Visa rules change — a row is a statement about its source on its `last_verified` date; always confirm with the destination's official source before travelling.

👉 [Get the dataset pack — $9.99](https://buy.stripe.com/3cI6oI2eObY7gfj1kK3Nm04)

## 3. Freelance Email Templates (EN/JP, 25 templates) — $9.99

25 short emails that I actually use: cold outreach, follow-up, price quote, scope clarification/change, delivery, payment reminders, rate increases, declines — English and Japanese, with a fill-in variable table. They follow three rules: quote the client's own words back, offer one small verifiable first milestone, keep it under ~120 words.

One free sample — the follow-up that doesn't sound desperate:

> Hi 【name】, quick bump on 【project】 — still happy to start with 【small first step】 this week if timing works. No worries if you went another way.

👉 [Get all 25 templates — $9.99](https://buy.stripe.com/6oU14oaLk0fpd374wW3Nm05)

## Bundle — Freelancer Automation Bundle $19.99

All three together (kit + dataset pack + 25 templates), $38.98 separately.

👉 [Get the bundle — $19.99](https://buy.stripe.com/aFa3cw2eO4vFbZ36F43Nm06)

## Questions / problems

Open an issue here, or reply to your Stripe receipt. If a download link has expired, say so and I'll re-send it.
