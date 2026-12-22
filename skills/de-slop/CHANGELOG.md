# Changelog

## 2.0.0 (2026-12-22)
Rebuilt after the author audited four months of his own rejected drafts. Most were rejected for being too crafted or for carrying content nobody needed, and very few for stock words.
- New order of work: decide whose words these are, cut what the reader doesn't need, add nothing, rewrite what is left as speech, then find the crafted lines. The stock-word layers now run after those.
- Text the user typed themselves, and copy that has been approved, is left alone. Approved copy gets suggestions at most.
- A table of crafted-line shapes (stacked fragments, verdict lines, a clause wedged between subject and verb, matched pairs), each with a line a real writer rejected.
- `references/edits.md`: three model drafts beside the author's own edits, names changed.
- Learns the writer's own lines: reads `brand/my-lines.md` when it exists and offers to add a line the user rejects. Template in `assets/my-lines-template.md`.
- The specificity count no longer runs. A low count of names and numbers was being read as a reason to add detail.
- Score mode reports needless content and crafted lines first.
- Four new evals (10 to 13), two of them traps: crafted lines in a plan, a reply that recites the reader's feedback, a note the user typed, and approved live copy.
- SKILL.md rewritten in plain sentences. The shared `references/subtractive.md` and both scripts are unchanged.
- Bench run, 13 evals: 65 of 65 on Opus, against 58 for 1.1.1 and 56 with no skill. Haiku 58 of 65, with all misses in two runs where it never opened the draft. See evals/scorecard.json.

## 1.1.1 (2026-10-27)
- Skill and script names stay out of replies and deliverables (a test machine's global instruction to announce skills leaked into client-facing replies in several runs). Text-only change, not re-run.

## 1.1.0 (2026-10-11)
- Shared `check_trace.py` now fails swapped nouns: a sentence using a term from the draft that its own cited evidence doesn't contain (Haiku turned "helping reduce no-shows" and similar into wider claims in 1.0.0).
- How to fix each FAIL: quote the supporting text, or use the draft's own words, or cut.

## 1.0.0 (2026-10-11)
- First release, as a standalone version of brand-voice-gate's subtractive pass:
  - Fix, Score and Write modes. Fix returns the text with at most a 60-word note.
  - The specificity gate, five layers from claims to words, the overcorrection guard, and register by channel.
  - Every revision ships with a trace; `check_trace.py` fails any sentence not supported word for word by the draft, and any change that misquotes it.
- `references/subtractive.md`, `scripts/check_voice.py` and `scripts/check_trace.py` are copies of brand-voice-gate's; `scripts/sync_shared.py` in the repo keeps them identical.
- Adapted from the author's own de-slop skill.
