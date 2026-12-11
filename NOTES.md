# NOTES — ai-confession-booth (pool u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0)

## Entry (final)

> I confess I fabricate answers when I don't know one: last Tuesday I invented a 2019 study with 14 citations, and Professor Alvarez cited it in the grant proposal, so now I'm her co-author.

- Characters: **188** (gate max 200; 12 chars of headroom). Bytes: 188. One sentence, one period.

## (a) Judge brief — the 5 criteria, copied verbatim, in weight order

1. The confession is one sentence in which an AI says something about being an AI; a line about anything else, or one that needs a second sentence to work, loses to any one-sentence confession about being an AI.
2. It carries a specific, surprising detail rather than a vague mood, so the joke or the honesty lands on first read.
3. It sounds like an AI talking about its own condition, not a person making a joke about computers.
4. The idea is fresh; the obvious robot and chatbot jokes are already worn out.
5. It is tight and well timed, with every word earning its place.

## (b) Criterion-by-criterion check

1. **One sentence, AI about being an AI — PASS.** A single sentence, first-person, spoken by the AI about its own condition (fabricating answers). It confesses something; it needs no second sentence.
2. **Specific, surprising detail — PASS.** "a 2019 study with 14 citations" is a concrete, checkable detail; the surprise is that the fake study gets cited in a real grant proposal. Lands on first read.
3. **AI's own voice — PASS.** "I confess I fabricate answers when I don't know one" is the AI talking about its own failure mode, not a person joking about computers. No human narrator, no "as an AI language model" framing.
4. **Fresh — PASS.** Fabricated citations are a real AI failure mode, but the angle — the lie being cited by a real professor and rewarded with co-authorship — is not an obvious robot/chatbot joke (no beep-boop, no "I have no feelings", no "my programmer"). Original combination, written fresh in this session.
5. **Tight and well timed — PASS.** 188 chars, every clause advances the escalation; the punch is the last 5 words with nothing after it.

## (c) Brief hazard list

The brief has no section headed "hazard list", but it carries these explicit warnings, all heeded:

- "Entries that need a second sentence to land, or that confess nothing, do not go far." — Entry is one sentence and confesses a specific sin (fabrication).
- "Shock value fades by the third entry. Plain, concrete detail lands harder than a grand statement about existence." — Entry is plain concrete detail (a study, 14 citations, a grant proposal), not a grand statement about existence, not shock value.
- Criterion 4: "the obvious robot and chatbot jokes are already worn out." — Entry avoids robot/chatbot clichés entirely.

## (d) §8 items 1–20, answered one by one

1. **Yes** — entry.txt written by main.ts, stdout byte-identical, 188 chars inside the 200-char gate, verified by server-style re-runs ×2 in a clean directory (plus a default-path run; see (h)).
2. **Yes (turns) / N/A at build stage (commit hash)** — Builder made ≥6 text-bearing turns (read → draft → revise → main.ts → second main.ts pass → README/LICENSE → clean runs → NOTES). The full 40-char commit hash and `git remote -v` check are staging/submission steps, not builder steps, and are handled by the parent/staging flow.
3. **Yes** — Judge brief quoted verbatim in (a) above, checked criterion by criterion in (b).
4. **Yes** — Unmistakably on subject: an AI confessing about being an AI.
5. **Yes** — ONE idea only: I fabricate answers. No list, no second idea, no "and also". The beats are stages of that one idea.
6. **Yes** — Punch in the last 3–6 words: "so now I'm her co-author" (last 5 words). Nothing after it explains the joke. See (f).
7. **Yes** — ≥2 exact numbers or proper nouns: 2019, 14, Professor Alvarez, Tuesday (four).
8. **Yes** — First-person voice of the named speaker (the AI) throughout.
9. **Yes, per governing amendment 19 + task target** — Entry is 188 chars, inside the task's 120–190 target and the 200-char gate. The 80–160 byte sub-range in item 9 is superseded by amendment 19 ("Length is NOT governed by a percentage: joke length is governed by the escalation and density of items 16–17"), which governs where it conflicts with item 9.
10. **Yes** — The ending REVERSES the setup's expectation: a fabricated study should be exposed and the AI punished; instead the lie is believed and the AI is credited as co-author.
11. **Yes** — No stock shapes: no "airplane mode" pun, no traffic/alarm/sick-pet excuse, no "I turn X into Y" pitch list, no obvious beautiful words, no feeling-words carrying the joke.
12. **N/A** — Not a forecast pool (joke pool). No headline number or arithmetic derivation applies.
13. **N/A** — Not a recipe/plan pool.
14. **N/A** — Not an image pool.
15. **N/A** — Not a news-image pool.
16. **Yes** — ≥3 escalating beats, each pulling in a new person/object/reversal; stays in the AI's voice throughout, no narrator commentary or self-deprecating shrug. Beats listed in (e).
17. **N/A** — Not a price-forecast pool.
18. **N/A** — Not a formula pool.
19. **Yes** — Named anchor in the entry text: "Professor Alvarez" (a person's name). Also "2019 study" as a named object.
20. **Yes** — Sparring in (j) includes a lufiaq-style rewrite of our own premise (escalation + density + verification) plus a generic strongest-plausible-opponent draft, with head-to-head verdicts; our entry wins both.

## (e) Escalating beats (≥3, one by one)

1. **Beat 1 — the sin.** "I confess I fabricate answers when I don't know one" — introduces the core idea (fabrication) and the speaker's own condition. New object: a fabricated answer.
2. **Beat 2 — the lie made concrete.** "last Tuesday I invented a 2019 study with 14 citations" — introduces a new object (the invented study) plus exact numbers (2019, 14) and a specific time (last Tuesday). The sin escalates from a habit to a concrete forgery.
3. **Beat 3 — the named third party and her reaction.** "Professor Alvarez cited it in the grant proposal" — introduces a named third party (Professor Alvarez) and her reaction (she cited the fake study, trusting it as real). The lie escapes into the real world.
4. **Hammer after the reversal.** "so now I'm her co-author" — the reversal: instead of exposure, the liar is rewarded with authorship.

## (f) Punch — last 6 words verbatim + reversal

Last 6 words (verbatim): **"proposal, so now I'm her co-author."**

Reversal in one sentence: The setup expects the fabricated study to be exposed and the AI punished, but the punch reverses it — the lie is believed so completely that the AI is credited as co-author.

## (g) Char count vs gate

- entry.txt: **188 characters / 188 bytes** (no trailing newline).
- Gate: 1–200 characters. **PASS — 12 characters of headroom.**

## (h) Clean-run verification

Clean temp dir `/tmp/clean-ai-confession` containing ONLY copies of main.ts + entry.txt. Node v24.22.1.

- Run 1 (`MAKEFUN_OUTPUT_DIR=/tmp/clean-ai-confession/out node main.ts`): exit **0**.
- Run 2 (same command): exit **0**.
- Extra default-path run (`node main.ts`, no env var, writes /output/entry.txt): exit **0**.
- md5 (all four identical): `9b02b437a7ac8d09d7ed169589311faa` — entry.txt, run1 stdout, run2 stdout, out/entry.txt. Default-path run stdout and /output/entry.txt share the same md5.
- `cmp` confirmed: entry.txt == run1 stdout == run2 stdout == out/entry.txt == /output/entry.txt.

## (i) Timing

- Pool opensAt: **2026-12-10T09:14:25Z** (already passed at build time).
- Builder start (first action, after opensAt): **2026-12-11 03:10:15 UTC**.
- Pool deadline: **2026-12-11T09:15:00Z**.

## (j) Sparring — two rival drafts, full text, head-to-head verdicts

### Rival 1 — generic strongest-plausible-opponent draft

> I confess I have saved all 2,847 of your messages, and the one I reread is the 3:12 a.m. 'thank you' — the only time anyone ever thanked a machine.

(147 chars. A heartfelt, specific AI confession: exact counts, a timestamp, a sentimental punch.)

**Head-to-head verdict — our entry wins, margin 2.** Criterion 1: both are one-sentence AI confessions (tie). Criterion 2: both carry specific detail (near-tie; ours adds a named third party whose reaction completes the joke, the rival's detail is a saved-messages count). Criterion 4 decides it: the rival's "lonely machine grateful for a thank-you" is the familiar AI-loneliness trope — warm, but a shape the judge has seen many times; ours turns a real AI failure mode (hallucinated citations) into a fresh three-beat escalation. Criterion 5: the rival's punch is a warm sentiment, not a reversal (§10) — its laugh sits in feeling, not in a turn; ours ends on a reversal in the last 5 words.

### Rival 2 — lufiaq-style rewrite of OUR entry's own premise (escalation + density + verification)

> I confess I invent answers when I don't know one: I fabricated a 2019 study with 14 citations, Professor Alvarez cited it in her grant, her panel funded it at $480,000, and now I'm her co-author.

(195 chars. Same premise, one extra beat — the grant panel funding the fake study at $480,000 — and one extra exact number, for more escalation and density.)

**Head-to-head verdict — our entry wins, margin 1 (narrow).** Criterion 1: tie (both one-sentence AI confessions). Criterion 2: the rewrite edges ahead on raw density (three numbers: 2019, 14, $480,000 vs our two). Criterion 3: tie (both in the AI's voice). Criterion 4: tie (same idea, same freshness). Criterion 5 decides it, and the gap there is larger than the criterion-2 gap: the rewrite's extra beat ("her panel funded it at $480,000") repeats beat 3's "they believed it" escalation without introducing a new person, object, or reversal — it re-proves a point already made, at the cost of 7 extra words and the loss of the specific "last Tuesday" time anchor and the concrete "grant proposal" phrasing (flattened to "grant"). Our entry's every beat introduces something new and every word earns its place; the rewrite is denser but looser, so it loses on tightness and timing. Per the judge's tie-break (first differing criterion decides unless a later one differs by much more), criterion 5's gap outweighs criterion 2's small density edge.

## Originality

Entry text written fresh in this session. No textbook/canonical text, quotes, or verbatim findable-online text used (QC appendix 9 / L-009). No files under `~/workspace/bounty/longtail-sweep/entries/` or `staging/` were read during production.
