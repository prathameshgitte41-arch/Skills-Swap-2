# SkillSwap — Peer Skill Exchange & Time-Credit Platform

Responsive front-end project built with HTML, CSS and vanilla JavaScript.

## Run
Open `index.html` in a modern browser. No installation or build command is needed.

## Included modules
- Overview dashboard with wallet, active booking and completed session metrics
- Skill marketplace with 12 seeded offers, search, category/level filters and sorting
- Credit wallet with transaction ledger and CSV export
- Session booking with unique IDs and validation
- My Sessions with cancellation and post-completion ratings
- Mentor Desk to publish offers, view bookings and complete sessions

## Business rules
- Four demo members, each with 10 starting credits
- 1–5 credits per offer
- Booking only future slots in the next 7 days
- Rejects self-booking, unavailable slots, insufficient balance, overlapping sessions and more than 3 active learner bookings
- Full refund when cancelled at least 2 hours before start; otherwise 50%, rounded down
- Mentor earns credits only after marking an eligible session completed
- A learner can rate a completed session once

## Student
Roll number displayed in the app: `2601040060`

## Important architecture note
This is a polished, interactive front-end prototype. It persists data in the current browser using localStorage. It does not provide shared multi-user storage, server-side authentication, or cross-device synchronization. Those production capabilities require a backend/database and deployment configuration.
