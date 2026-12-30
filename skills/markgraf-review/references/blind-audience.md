# Blind audience review

Use this when the author already knows the answer. The deliverable is a set of independent reconstructions, not votes from fictional people. Run the trial; don't just propose the prompts.

## Freeze the test before showing anything

1. Pick a viewer, task and surface. For an embedded film, include the real page, controls and visible text at the intended size. For a standalone film use the native player. Keep one version and viewport per trial.
2. Privately record the input, the earliest clue that distinguishes two plausible outcomes, the consequence, and one changed-input prediction. Cite the source or test that establishes them. Record a fair one-sentence alternative explaining the same result and why. None of this goes to the first viewers.
3. Run `markgraf film.markgraf --check`. Capture an uninterrupted normal-speed pass. If the reviewers can only see images, take timestamped screenshots of that pass or use `markgraf film.markgraf --frame 2.5 -o frame.png` at selected times for a standalone diagram. Keep the start, every necessary transition, settled states, reset and end. Include each travelling message while readable, not just its arrival. Keep the timestamps privately; use neutral filenames. Check the samples yourself for accidental omissions before attributing confusion to the film.
4. Prepare the cuts below from that same pass. Isolate each packet: pass only its images, in order, and its own prompt. Don't share a folder listing, source, answer, title not present on screen, other feedback or prior chat. Use fresh image-capable agents without inherited task history. Don't let one reader see another cut of the same film. For a batch, give each film its own cold reader when testing the product's first impression. Never pass private material to an unapproved service.

For the opening, send **one frame at a time**, never a contact sheet. Lock
the first answer before revealing the next beat. Ask “What just appeared?”
Finish all the introductions before showing the setup. Then ask “How do
these things relate? What tells you that?” Don't let later labels or a
correct final reconstruction excuse a confusing opening.

## Quick check between two versions

Use this while still changing a film. It finds what the film relies on without having explained it, and shows whether a change helped. It doesn't replace the cuts below.

1. Render `--sheet` and look at it yourself first. Cut it into pages of two rows, so a reader can't look ahead.
2. Give the pages to **three fresh readers**, each in a process of its own that has seen neither this conversation nor the source, title, or another version. Agents that inherit your conversation have read what you hope to hear.
3. Ask each of them, with the viewer from the film's first line:

   > You are one of these people: *developers who know DNS, but not how Amazon runs it*. Watch once, in order, without going back. You may know the topic. Put that aside: for each word, name, box or arrow ask only whether the film had said or shown what it is, or whether every such person knows it, before the film relied on it.
   >
   > GAPS: each thing the film relied on before explaining it, as “second: thing”
   > LOST AT: the second you lost the thread, or “never”
   > RETELL: what happened and why, in two short sentences, using only what the film told you

4. Change only what at least two of them name. Then ask three new readers about the new version and compare the gaps. Stop when they no longer agree on anything.

Compare versions; don't grade a film with it. The same readers can't tell a film people like from one they don't, and they never notice that it is slow or dull.

## Optional PR round trip: can another agent rebuild the change?

This measures information transferred to a programmer, not whether a
person enjoyed or followed the animation. Run it separately from cold reads.

1. Pin the PR base and head. Before collecting guesses, name the specific
   behavior shown, an unseen variation that requires the same rule, and
   changes outside the film's scope. Use upstream regression tests where
   possible. Confirm that the scored cases distinguish base from head.
2. Freeze the rendered film. Give a fresh agent the base checkout and
   only the playback, not the DSL (comments leak answers), source links,
   history, PR title, new tests or narration. If using sampled frames,
   disclose that they allow rereading. Use isolated copies without a
   remote or network access for scored runs.
3. Give another fresh agent the same code **without the film**. For a
   words-versus-motion claim, also test a concise prose description of
   the same scenario. Match model, time and tool access. One attempt each.
   Ask: “Infer the single intended behavior change from the supplied
   evidence. Implement it, preserving unrelated behavior. State any
   assumptions.” Record guesses before revealing test results.
4. Run the same held-out cases against base, head and every reconstruction.
   Score the depicted outcome, unseen variations and regressions separately.
   Compare changed symbols and lines second: different code can be right.
   If code alone solves the case, don't credit the film. If both get the
   ending but miss a rule, find the earliest point the wrong rule predicts
   a different result. Show that difference, then use fresh readers.

## Three blind cuts and a full control

Give each reader this instruction, then only its row: **Look once, in order. Don't look anything up. Describe what you saw in plain language. Quote the clue and identify the first frame that changed your mind. Separate observation from inference. “I can't tell” is useful. Don't rate it or redesign it.**

| Reader | What they see | Ask verbatim |
|---|---|---|
| Cold | Film alone. Stop after the background, then after the introduction, before the worked example. Lock each answer before continuing. | First: What familiar situation or idea has been established? Then: What are we about to learn, and why does it matter? What, if anything, was assumed? |
| Interrupted | Stop **before** the decisive consequence, including before any caption which gives it away. | What happened in order? What do you predict next, and what visible fact rules out the alternative? If nothing does, give both possibilities. |
| Distracted | Full pass except one contiguous 2–4s interval around the critical handoff. Keep the same ending. Don't announce what was removed. | Tell a coworker what happened, why it ended that way and which part, if any, you had to guess. Where could you pick the thread back up? |
| Full control | Entire pass, nothing deliberately withheld. | Tell a coworker what happened, why it ended that way and which part, if any, you had to guess. What question did the opening raise? What answer can you use in another situation? |

For example, cut a ticket sale after the first buyer fills the seat but before the second write returns. In the distracted cut, omit the write that filled the seat. A viewer who can still see the owner can recover; a viewer who only saw a transient “Sold” message may have to guess.

## Two checks after the answers are locked

- **Technical reviewer:** Give a separate reviewer the frozen evidence and the verbatim reconstructions. Ask: “Which claims are supported, contradicted or not established? Identify the first unsupported link and the narrowest counterexample. Does the viewer understand why, or only repeat the ending?” Check the changed-input prediction. A correct guess isn't evidence. A missed detail absent from the sample is a capture problem first.
- **Sceptical reviewer:** Give a fresh reader the full pass, then the sentence separately. Ask: “What can you infer from one but not the other? Name the exact movement that earns its time. Could a sentence or a still show the same distinction? What would be lost?” Let prose win. Don't infer reading speed, attention or preference from a model.

## Return evidence, not a score

For each film give the viewport, sample method, cut times, first mistaken or missing inference, a short anonymous quote, and the supporting or conflicting visual evidence. Compare distracted to full: if only the former misses a fact, keep that fact visible longer; if both miss it, check whether it was ever shown. Distinguish an intentional surprise from an unsupported leap. Report a counterexample and the prose alternative. Recommend one change or no change and one falsifiable retest. Use new readers for a revision.

Label the findings **model reconstructions**, never actual viewer behaviour. Samples cannot establish gaze, pacing, boredom, retention or conversion. If fresh image-capable readers aren't available, return the cut plan and mark the trial unrun; don't impersonate them. For human validation, show a normal-speed pass to someone unfamiliar with the topic, let them stop freely, and ask for unaided recall before explaining anything.
