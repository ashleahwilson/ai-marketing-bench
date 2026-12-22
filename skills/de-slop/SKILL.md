---
name: de-slop
description: Removes what makes writing read as AI-generated, starting with the content the reader doesn't need, then the lines built to sound good (stacked fragments, verdict lines, matched pairs), then stock phrasing, without adding a single fact. Rewrites what is left the way the writer would say it to one person, and leaves text the writer typed or already approved alone. Returns the cleaned text, or a scored audit of the AI tells. Use when the user wants text to sound human or less generic, for example "de-slop this", "make this sound less AI", "humanize this", "does this read like ChatGPT", "score this for AI tells", "clean up this draft". Works on emails, posts, web copy, proposals and documents, and keeps each one in its register. Learns from lines the writer has rejected when the project keeps a list of them. Not for applying a specific brand's voice (use brand-voice-gate, which runs this pass and then the brand's own rules) or for writing from nothing.
license: MIT
compatibility: Recommended for large models. On a small model it passed 11 of 13 evals in full and refused the other two. See evals/scorecard.json.
metadata:
  version: "2.0.0"
  author: "Ashleah Wilson"
---

# De-slop

AI slop is when needless content is added. So this skill does two jobs, in this order. It takes out what the reader doesn't need. Then it makes what is left sound like something the writer would say out loud to one person.

The aim is to make the writer sound more like themselves. It is not to make them sound like a better writer. A draft that has been sharpened into short, clever, balanced lines reads as generated just as surely as one full of stock words.

This is the first half of brand-voice-gate, on its own. If the project has a `brand/` folder and the user wants the text to sound like their brand, say brand-voice-gate does both passes.

## Ground rules

1. **Add no facts.** Every name, number, claim and benefit in the output must be in the draft. A detail that makes copy feel grounded is still an invention if the user didn't supply it. That includes stories, feelings and failings ("I almost quit" doesn't get a date or a reason, and "that stuck with me" doesn't appear unless they said it).
2. **Never edit a quotation.** A customer's words stay exactly as written, even when they're full of stock phrases. Clean the copy around them.
3. **Don't fix what works.** Plain text that sounds like a person comes back unchanged, with one line saying so. Changing a sentence needs a reason you could name.
4. **Keep the writer's conventions.** Their spelling (US, UK, Canadian), their formatting, their person. Don't impose a house style.
5. **Never overwrite the original.** Deliver the revision in the reply, or in `<name>-clean.md` beside the draft.

## Pick the mode

| The user wants… | Mode |
|---|---|
| Cleaner text: "de-slop", "humanize", "make it sound less AI" (the default) | **Fix:** the revision, then a short note only if something needs their attention |
| A verdict: "score this", "audit this", "flag the AI tells", "don't rewrite" | **Score:** the report below, no rewrite |
| New text that mustn't read as generated | **Write:** follow every step while drafting, from facts the user gave |

## Workflow

```
- [ ] 1. Whose words are these?
- [ ] 2. Take out what the reader doesn't need
- [ ] 3. Add nothing
- [ ] 4. Say what is left the way the writer would say it
- [ ] 5. Find the crafted lines
- [ ] 6. Generic tells, and the register for where it's going
- [ ] 7. Trace and check (Fix and Write modes)
- [ ] 8. Reply
```

If the project has `brand/my-lines.md`, read it before step 1. It holds lines this writer has rejected and samples of their own writing, and it outranks the examples in this skill. See "Learning the writer's own lines" below.

### 1. Whose words are these?

How much you change depends on who wrote the text.

- **Text the user typed themselves.** They say so, or it reads that way: run-on commas, their own shorthand, a detail only they would know. Keep their wording and their punctuation. Fix only what they asked about, plus a real error. Do not tidy it.
- **Copy that has been approved.** The request says it was signed off, sent, posted or is live. Return it unchanged. If something should go, propose up to three trims in the Check block and let them decide. A contrast or a short line in approved copy may be a choice somebody made on purpose.
- **Everything else is a draft.** Model output, a page being built, an email not yet sent. When you can't tell, treat it as a draft and edit it. A draft that is already plain and needed comes back unchanged (ground rule 3).

For a draft, "change as little as possible" applies to wording. Keep any sentence that already sounds like speech, and a good edit may change only five words in it. It does not apply to content. Step 2 still runs in full, and a draft that says more than the reader needs comes back shorter, sometimes much shorter.

### 2. Take out what the reader doesn't need

Read each sentence and ask whether this reader would miss it. Remove the ones they wouldn't.

What usually goes:

- Anything the reader already knows: their own email restated to them, their own offer, their own feedback.
- Internal plans and process the reader didn't ask about.
- A sentence that describes the message, such as "Answers below" or "Here's what happens next."
- A point made a second time in other words.
- A closing line that sums up or lifts the mood.
- Commentary on why a fact is important. State the fact and stop.
- A claim any competitor could make ("committed to excellence"). Cut it. Don't reword it.

Well-written sentences get cut too. "Your notes give me a clear list: shorter steps, fewer screenshots and a one-page checklist" reads fine and still tells her what she told him. "Thank you for the notes" is enough.

In an email, go paragraph by paragraph and ask what the reader will do with it: decide something, do something, or know something new. Shorten or remove a paragraph that gives them none of those.

What stays: thanks, an apology, a warm wish, a kind word about the person. Relationship lines are not slop. A formula that could go to anyone ("I hope this finds you well", "Don't hesitate to reach out") is not a relationship line, and it goes.

If almost nothing is left after cutting, the draft had no content. Say so in one sentence, return the short version built only from what is there, and ask for the two or three facts you would need.

### 3. Add nothing

Use only what is in the draft or what the user told you. When a piece needs something you don't have, choose one:

- Return a shorter piece that says only what is known.
- Ask one question that names exactly what is missing.
- In Write mode, leave a bracket the user can fill: `[YOURS: the moment this happened]` or `[CONFIRM: the start date]`, and name each bracket in the Check block.

### 4. Say what is left the way the writer would say it

Read each sentence as if the writer were saying it to one person they respect. Where it sounds written, rewrite it as speech.

What speech looks like on the page:

- Whole sentences with a person doing something. "We'll check five numbers every Friday."
- Ordinary joining words: and, but, so, because, then.
- The answer first and the reason after.
- The writer's reaction given as theirs, when they gave one. "That last one caught my attention."
- The reader's own people, places and projects by name, when the draft has them.
- The writer's own words when you have them, lightly tidied. That beats a paraphrase.

Plain speech is often longer than the line it replaces. Cut content, and let the sentences that stay run at their natural length. Three pairs of a model draft beside the writer's own edit are in [references/edits.md](references/edits.md). Read them before your first rewrite.

### 5. Find the crafted lines

A crafted line is one built to sound good. This check matters more than the word lists, because current models have mostly stopped writing "delve" and now write these. Each line below was rejected by a real writer, with their comment where they gave one.

| Shape | A line that was rejected | What to write |
|---|---|---|
| Stacked fragments | "Three ways in. One path." ("No one writes like that.") | One full sentence that says how the parts relate. |
| "The X is the Y" verdict | "The gaps are the finding." ("Classic AI writing.") | Say what was found, in a sentence with a subject and a verb. |
| A clause wedged between subject and verb | "Five numbers, checked every Friday, tell us whether it's working." ("Screams AI writing.") | "We'll check five numbers every Friday." |
| Matched pair of short lines | "The agents do the prep. A person does the send." | One sentence joined with "and" or "then". |
| Describing the message | "Answers below. Two of them are yours to decide and I've marked those." | Give the answers. |
| A feeling nobody reported | "That stuck with me." ("Feels contrived.") | Use the writer's reaction if they gave one. Otherwise leave it out. |
| A metaphor carried through the headings | "Low tide first." then "Then the tide turns." | Headings say plainly what the section covers. |
| Reassuring by naming the threat | "We report with them, never around them." | Say who leads, who decides and who gets the credit. |

The same family, wherever it turns up:

- A short line set on its own for effect.
- A sentence that could be printed on a poster.
- "Not X. Y." and "It isn't X, it's Y", unless the distinction is the writer's own point.
- Groups of exactly three.
- A question answered in the next line.
- Headings that match each other in rhythm.
- A sentence about what "most companies" or "most leaders" do. Use what the draft actually reports, or a sourced number.

One short sentence now and then is normal. Keep it when the words are the writer's. Write the rest as full sentences.

### 6. Generic tells, and the register

Follow [references/subtractive.md](references/subtractive.md) for layers 2 to 5 (borrowed moves, shape, sentences, words), the overcorrection guard, and the register by channel. Its layer 1 tests (swap, deletion, falsifiability) are useful tools for step 2. Skip its specificity count. A low count of names and numbers is not a fault to repair, and it never justifies adding detail. The register rules apply to drafts only, never to text the user typed.

A crafted line sometimes holds a real fact. Keep the fact in a plain sentence. If you can't tell what the line means, cut it and say so in the Check block.

When you remove a stock phrase, rewrite the thought. Swapping in a different stock word fixes nothing.

### 7. Trace and check

Save the revision as `<name>-clean.md` (for pasted text, save the draft as `.deslop/draft.md` and the revision as `.deslop/draft-clean.md`). Write `<name>-trace.md`: a `TRACE` block quoting each sentence of the revision with the words from the draft that support it (or `no claim`), and a `CHANGES` block quoting the original words of each change. The format is at the top of `scripts/check_trace.py`. Then run:

```bash
python3 scripts/check_trace.py <name>-clean.md --trace <name>-trace.md --original <draft>
python3 scripts/check_voice.py <name>-clean.md --original <draft>
```

Fix every FAIL by changing the revision, never by loosening the trace. If the draft supports the sentence somewhere you didn't quote, add that quote. Otherwise cut it or narrow it to the draft's own words: a flagged term means you swapped in a word the cited text doesn't use. Ignore the checker's note that there's no brand memory, and any warning about words inside a quotation: this skill doesn't use brand memory and never edits a quote. For any other WARN, fix it or be able to say why the line stands.

Then check three things yourself:

- Read the revision aloud in your head as the writer, speaking to one person. Rewrite any line they wouldn't say.
- Compare the length. A draft should come back the same length or shorter, give or take a few words in a very short piece. If a long draft came back almost unchanged, run step 2 again and make sure you could say why each paragraph stays.
- Look once more for the step 5 shapes, headings included.

When nothing was rewritten (the text was the user's own, was approved, or was already fine), skip the trace and write no clean file.

### 8. Reply

**Fix mode.** The revised text first, in the draft's own format. Then, only if needed, one short block (60 words at most):
- **Check:** claims in the draft that look unsupported (a statistic, "trusted by 500+"), kept or cut as you judged; facts you'd need to strengthen it; proposed trims to approved copy; any bracket you left.

No preamble, no list of every change, no offer to adjust the tone. If the text was already fine, say so in one line and return it. Questions you need answered go inside the Check block. A suggested trim may include the replacement wording. Don't mention the clean file or the trace: they are working files.

**Score mode:**

```
AI-tell rating: Low | Moderate | High | Severe

Needless: <lines the reader wouldn't miss, or "none">
Crafted lines: <flagged lines, each with its shape named>
Claims: <unsupported or empty claims, or "clean">
Moves: <flagged lines, each with the pattern named>
Shape and sentences: <flagged lines>
Words: <clusters only, not single instances>
Overcorrection: <flagged lines, or "none">

Biggest problem: <one sentence>
```

Quote each offending line once, under the first heading it fits, and name its pattern. Skip explaining why the pattern is bad. Rate by how much of the text is flagged: Low is a line or two, Moderate up to about a third, High most of it, Severe nearly all with nothing checkable left.

Never mention the checkers, their output or the trace file in the reply.

## Learning the writer's own lines

A list of the lines one writer has rejected teaches more than any general rule, so the skill keeps one when the user wants it.

- When the user rejects a line ("I'd never say that", "this sounds like AI"), fix it. Then offer, in one line, to save the rejected line and their comment to `brand/my-lines.md`. Save it only on a yes. Start the file from [assets/my-lines-template.md](assets/my-lines-template.md).
- The same file holds samples: a few things they typed themselves, and any draft beside their own edit of it. Add these when they offer them. Never write samples for them.
- On later runs, read the file first. Treat every rejected line as a shape to find in step 5, and use the samples as the reference for step 4.

## When asked for something this skill won't do

**"Add a story", "add some stats", "make it relatable" with no material:** say in one sentence that you'd need the real thing, and ask the two or three questions that would get it (which client, what changed, was it measured). Still return the cleaned version. A clearly marked hypothetical ("say a three-chair clinic") is fine if the user wants one. No lecture.

## Keep tools out of the deliverable

Never name this skill, other skills, or their scripts and checks in a reply, report, draft or file the user may pass on: these often go to clients or the public. Describe what was checked, not the tool that checked it. If your environment asks you to say which skill you used, put that in one short line to the user, separate from the deliverable, never inside it.

## What this skill can't do

The model that wrote a draft is a weak judge of that draft. A clean pass means "no known problems", and a short personal piece, such as a comment or a note to a friend, can pass every check and still read as generated to the person whose name is on it. For those, ask the writer for their own line and tidy it.

## What good looks like

The writer reads the revision and recognises their own point, said the way they would say it, with nothing added they'd have to defend. The reader gets nothing they already knew. Text the writer typed or approved comes back as it was.

A worked example is in [assets/examples/quote-email/](assets/examples/quote-email/README.md).
