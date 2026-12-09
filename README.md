# Event Manager AI

An AI-powered Event Manager Assistant for a tech community, built for **PromptWars × Syntax Squad** (problem statement: "event manager ai").

**Problem:** Tech events are scattered across many platforms, so people miss the ones that actually fit their interests, city, skill level and schedule.
**Solution:** One page that tracks upcoming events, ranks them against your profile with a visible "why this event" explanation, and keeps registrations, seats and reminders in a single plan.
**Outcome:** You see the right event first, understand why it was recommended, and never lose a seat you booked.

## What works

- **Discover** — search plus filters for location, date window (7/14/30 days, weekends), skill level and topic chips.
- **Explainable recommendations** — every event gets a 0–100 match score from interest, city, skill fit, budget and recency. The dashed box on each card explains the score in plain words. Change your profile and scores update instantly.
- **Event details** — dialog with venue, host, seats left, match score and the explanation.
- **Register / cancel flow** — seat count decrements on registration, double-registration is blocked, cancelling returns the seat. Registrations persist in `localStorage`.
- **My plan & reminders** — registered events sorted by date with a reminder schedule (7 days / 1 day / morning-of, depending on how close the event is).
- **Assistant chat** — answers from the on-page dataset: "free AI events", "what is on this weekend", "recommend something for me", event detail questions, and actions like "register me for DevFest" / "cancel DevFest" / "my plan".
- **Optional Gemini mode** — paste your own Gemini API key (page-only, never stored or sent anywhere except Google's API) and answers are written by Gemini, grounded in the same catalogue. Without a key, built-in dataset retrieval answers.

## Dataset

18 curated sample events for December 2026 – January 2027 across Delhi NCR, Bengaluru, Mumbai, Pune, Hyderabad, Chennai, Meerut and online — each with date, time, venue, topic tags, skill level, free/paid cost and seats. This is a curated demo catalogue, clearly labelled in the page footer; confirm real details on the organiser's page.

## How to run

Open `index.html` in any browser. No build step, no dependencies. Or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

Tests (recommendation scoring, registration/seat logic, assistant intents):

```bash
node test.mjs
# 15 passed, 0 failed
```

## Prompts used

This project was built with an AI coding assistant (Muse) during the PromptWars build window. Key prompts:

1. "Build an AI-powered Event Manager Assistant for a tech community: discover upcoming tech events, understand details, register, plan attendance, reminders, recommendations by interests/location/date/skill level/availability, answer event questions, handle registration/cancellation flows, explain recommendations."
2. "Real curated dataset of upcoming tech events (Dec 2026–Jan 2027, India/online, dates, city, topic tags, skill level, free/paid clearly labelled; mark dataset as curated sample in footer)."
3. "Features working end-to-end: search/filter, recommendation scoring with visible 'why this event' explanation, event detail view, register/cancel with seat state, my-plan with reminders, chat assistant answering from the dataset (rule-based retrieval, honest label; optional Gemini key field page-only, never stored in code)."
4. "Design: winner-quality first screen, problem → solution → outcome, readable contrast, layered sections, no dead controls, meaningful visual (event timeline layout)."
5. "Tests: quick checks of recommendation + registration logic; report results honestly. No fake claims."

## Honest limits

- The catalogue is a curated sample, not a live feed; seats and prices are illustrative.
- Registrations live in your browser only — no account, no server, no real ticket.
- The built-in assistant is rule-based retrieval over the dataset, not a language model; Gemini mode needs your own key.
- Reminders are shown as a schedule in My Plan; the page does not send push/email notifications.
