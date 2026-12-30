---
name: markgraf-review
description: Reviews whether a Markgraf explanation is easy to follow and worth watching, including blind comprehension tests with fresh readers. Use for audience feedback, simulated viewers, cold reads, or when a .markgraf walkthrough feels obvious, confusing, busy or slow.
---

# Review the explanation, not just the syntax

Ask two independent questions: **Can I follow it? What do I understand now
that I didn't before?** A diagram can be both busy and obvious. A simple
picture that makes a surprising fact immediately clear is a success.

For audience feedback, run the [blind audience review](references/blind-audience.md)
**before** sharing the explanation. Try “Give the printer film a blind review
on a phone. What can someone predict, and what if they miss the handoff?”
For a quick author check, use the passes below.

## First gate: can you trace a complete story?

Start with [markgraf-cold-read](../markgraf-cold-read/SKILL.md). Stop at
the earliest phrase or mark that needs missing context. Lock the viewer's
question before revealing anything later. If the skill isn't installed,
apply that same test one phrase at a time; don't read ahead to supply the
answer. A fair prediction about what happens next isn't a comprehension gap.

Hide the page and title. Before the worked example, check two separate
beats **in order**: what familiar idea or normal process did the film
establish, then what does it invite us to learn and why? Flag a cold open
on the specific case, even if a later caption makes it clear. At the end,
does the film return to that question, answer it with visible evidence and
leave a useful principle? A last status update alone is not a conclusion.

Show one arrival at a time. Can viewers explain each participant's role
before it acts? Flag simultaneous introductions and premature actions.

Without the author's notes, finish “___ did/received ___, which caused ___,
so ___ experienced/returned ___.” Point to the visible action or input, the
identifiable thing followed through the diagram, and the final consequence.
If any is missing, report the **first broken link** before discussing polish.
A high-level box can hide ten internal calls; it cannot hide why the result
changed. For data, trace the same sample and units from input to finding.

Check each branch, replay and dive against that thread. What went in? Is
it still identifiable inside? What came back, to whom? A missing reply
must be visibly missing. “0 rows updated” completes a database trace, but
not a ticket purchase: show the buyer getting a sold-out response. For a
before/after comparison, did the same input reach both versions?

## First pass: put the viewer in the room

1. Name the audience and one thing they already know. The film's first line
   may say it (`# For …`); otherwise infer both from the request. State the question the viewer wants answered, not
   the conclusion. For a PR, that might be “Which existing call changes?”
2. After the film-only check, inspect the surrounding page for distractions. Do
   not count comments, scene names, the diff or the author's rationale as
   visible evidence. Run `markgraf film.markgraf --check`, then inspect the
   live player or `markgraf film.markgraf --play` at the intended size and
   speed. If you can't play it, read `markgraf film.markgraf --sheet
   sheet.png` step by step. If only source is available, mark it a source review; don't claim
   anything about actual timing, legibility or audience performance.
3. Stop just **before** the decisive result. Record the prediction and the
   visible fact that supports it. If two outcomes still fit, name both and
   the missing fact. Do this before reading the explanation of the result.
   When possible, give a fresh reader only the lead and the frames so far.
4. Reveal the result. Change one input or reverse the order. Can the viewer
   predict what changes, and what stays the same? Check that prediction
   against the actual code, data or stated rules. A surprising reveal is
   fine if it supplies the missing evidence and supports the next prediction.

## Second pass: locate the first failure

After the blind prediction, try the [vanishing caption test](../markgraf/references/diagram-design.md#the-vanishing-caption-test). Once the dot is gone, can you point to what still constrains the next action? If the answer depends on remembering a vanished sentence, name the smallest persistent mark that would distinguish the two possible outcomes.

For each hue, name the group it unites, the figure it separates from the ground, or the meaning it encodes. Flag decorative palettes, a colour that changes meaning, and a state signalled by colour alone. Check when the colour appears: a failure colour on a healthy worker gives away the outcome before it happens. Prefer neutral ink unless the colour helps the viewer see a specific distinction.

Inspect the setup, decisive change and consequence. For each, point to one
place to look and one new fact. Use `markgraf film.markgraf --frame 5 -o
frame.png` with the relevant time to inspect a transition. Check dives on
entry and return. A stable comparison is one task; reading a caption while
tracking a change elsewhere is two, even if the compiler accepts it.

Check the visual vocabulary before judging pacing. Point to each shape in
the opening and again inside each dive. What does it represent? Is a person
still a person (`shape: user`), an agent a robot, a ticket a document, and
a stored value on its real owner? Flag a role that changes without a story
reason. If hiding the labels makes buyers look like their tickets, repair
the shapes before adding prose or motion.

Try deleting each stationary word. If the same thing is still identifiable and the outcome is still clear, cut it. Prefer one short line per name. Flag subtitles, repeated edge text and sentences in boxes; keep only the state needed after the dot is gone. Don't replace a meaningful name with an unexplained letter.

Read each box title before, during and after a handoff. Does it name the
same thing each time? Flag commands like “Retry audio” and outcomes like
“Retry complete” used as participant names. Look for an identifiable
second task, a Retry message and a state change on that task. For a flowchart,
trace one payload through a decision to its destination. If the boxes just
change their own fields, flag the missing transfer or branch. Check that
the receiving value really came from the sender.

On an explanatory handoff, follow one dot for the full trip. Does its first line give way to the reason or consequence without making the eye change targets? Flag literal `\n` inside pipes, a paragraph crammed onto one line, or splitting one message across invented trips. Don't penalize a terse acknowledgement.

Parallel work can be the point. Keep concurrent dots when the viewer needs
to see them start together. Separate the results if each needs reading.
Check that a pulse or explicit highlight leads to the evidence, not away
from it. More blinking is not a cure for two competing reading targets.

- **Hard to follow:** Does a name appear before its purpose? Is a crucial
  value off screen, covered, already gone, or moving while another change
  needs reading? Identify the first lost inference. Keep its prerequisite
  visible, separate competing actions, or move detail into a dive. Add time
  only if the evidence is already there but disappears too soon.
- **Trivial:** Hide the answer text. Does the action still show why this
  outcome occurred rather than a plausible alternative? Cut the beat in
  imagination. If no prediction, orientation or necessary reading time is
  lost, cut it for real when editing. A branch labelled with the outcome is
  not evidence of its cause. Never add complexity just to increase difficulty.
- **Useful:** The viewer can now distinguish two plausible cases using a
  visible fact. Keep the shortest sequence that earns that distinction. For
  a status report, a newly visible magnitude, outlier or change is enough;
  don't demand a mechanism the data cannot establish. Prefer a still if all
  the evidence fits and time adds nothing.

## Calibration

“First to claim? → Yes → Ticket” is easy to read but says nothing about
why a second sale is impossible. Instead, show two writes that both require
an empty owner. After the first fills it, pause before the second result.
The unchanged owner predicts zero matching rows. Reverse the requests: the
winner changes, the number of tickets does not. For a non-SQL audience,
show “Only reserve an empty seat” rather than assuming they know `NULL`.

## Return a short verdict

Give **followability** and **learning value** separately, for the named
viewer. Cite the earliest timestamp or source line, the visible evidence,
and the smallest useful edit. Include one prediction that tests the repair.
Don't invent scores or present a model's judgement as user research. If
asked to edit, make the change, recheck the film, and repeat the prediction
on the revised evidence. If asked only to review, leave the source alone.
