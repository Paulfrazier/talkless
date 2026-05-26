# Contributing a scenario to Talk less.

Thanks for helping sharpen this quiz. Scenarios live in one place and the bar is low.

## TL;DR

1. Fork on GitHub and open `index.html`.
2. Find the `#site-config` JSON block near the top (`<script type="application/json" id="site-config">`).
3. Inside `"scenarios": [ … ]`, copy the template below and fill it in.
4. Open a PR. Keep it to one or a few scenarios.

## Scenario template

```json
{
  "q": "What someone is about to do, in one sentence.",
  "correct": "hold",
  "why": {
    "jump": "What you'd say if they picked 'jump in / say it now'.",
    "hold": "What you'd say if they picked 'hold back — let someone else go'.",
    "offline": "What you'd say if they picked 'take it offline / async after'."
  }
}
```

Where each `why` entry is what you'd say if the reader picked that choice.

## The choices for this site

- `jump` — Jump in / say it now
- `hold` — Hold back — let someone else go
- `offline` — Take it offline / async after

`correct` must be exactly one of those keys, and `why` must have an entry for **every**
key (no more, no fewer). The site validates this — a mismatched scenario won't render.

## Style

- Bias the bank toward the pedagogical point — most answers should be **hold**.
- Keep `q` to one sentence. Quote-style ("you reply: …") works well.
- Keep each `why` punchy — one sentence, and **name the failure mode** for wrong answers.
- The quiz shuffles every session, so order doesn't matter.
- Copy is opinionated and concrete. No hedging, no filler.

More from [Fairpoint](https://fairpoint.website).
