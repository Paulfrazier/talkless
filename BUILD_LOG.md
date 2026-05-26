# Build Log — Talk less.

> Append an entry whenever you change this site. Newest first.

## 2026-05-25 — Initial build

**Prompt:** Merge three meeting-etiquette ideas into one "Talk less." quiz: (1) talk less — if you talk a lot in meetings, give other people a chance and weigh your words; (2) raise your hand / don't talk over others — interrupting is rude and memorable, so spend a scarce interjection budget (maybe one a week, ideally one a month) wisely; (3) be helpful. Unify under the Maya Angelou line about how you make people feel.

**Problem:** The people who most need this lesson are the ones who talk the most — and they read "speak up" as the default. This site flips the default to restraint: yield airtime, don't interrupt, and reserve your limited interjections for the moments where silence actually costs the team.

**Solution:** Scaffolded from `fairpoint-kit/template.html` (Playful Arcade design system)
with a site spec injected into `#site-config`. 41 scenarios across choices
`jump`, `hold`, `offline`.

**Key decisions:**
- Subdomain: `talkless.fairpoint.website`
- Merged talk-less + raise-your-hand + be-helpful into a single "restraint by default" thesis, with the Maya Angelou quote ("people will never forget how you made them feel") in the thesis and again in a takeaway as the unifying frame.
- Three choices map the airtime tension: `jump` (Jump in / say it now — usually the tempting wrong move, accent `--coral`), `hold` (Hold back — let someone else go — the usual correct move, accent `--purple-electric`), `offline` (Take it offline / async after — right when the point isn't for the room, accent `--muted`).
- Scenario distribution biases hard toward restraint: 27 `hold`, 7 `jump` (the legitimate scarce-budget uses — sole holder of a decision-critical fact, safety/ethics, directly asked, decision forming on a false premise), 7 `offline` (deep critique, two-person rabbit hole, one-person-relevant idea, personal feedback, big process pitch).
- Each `why` names the failure mode for wrong picks (theft of a sentence, dominating, airtime tax, steamrolling, complicity-by-silence).

**Changed files:** `index.html`, `CONTRIBUTING.md`, `BUILD_LOG.md`
