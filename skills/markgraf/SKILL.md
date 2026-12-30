---
name: markgraf
description: Explains what happened with a Markgraf diagram instead of a long text reply. Use when creating or editing .markgraf files, visual agent updates, PR walkthroughs, animations, or infographics.
---

# Markgraf

This page is enough for most films. Look things up in the [full language reference](references/language.md) when the checker refuses something you don't understand. [Designing the diagram](references/diagram-design.md) has more examples of what should move and what should stay.

Think of a good talk. **The diagram is the slide, and the words on the travelling dots are what the speaker says.** The slide shows the parts, the decisions, how many there are and what is inside. The speaker says why. If your film is boxes standing still while sentences ride past, the slide is missing.

If one sentence does the job, write the sentence and no film.

Read one film before you write. [aws-outage.markgraf](references/aws-outage.markgraf) goes down through three levels once and comes back up, with stacks and a decision. [cache-stampede.markgraf](references/cache-stampede.markgraf) stays on one level: an open box with decisions in it, a crowd, a limit, and the same morning twice. [await-in-a-loop.markgraf](references/await-in-a-loop.markgraf) starts with two boxes and grows from there, with a diamond that waits, a table that keeps the times, and a fix that takes the diamond away. [one-seat-two-tickets.markgraf](references/one-seat-two-tickets.markgraf) has two people racing for one thing, and the fix moves the check to another box. [retry-storm.markgraf](references/retry-storm.markgraf) makes its point with bars and a loop.

## Plan first, in six lines

1. **Viewer:** who watches, and what do they already know? This becomes the first line of the source: `# For developers who know DNS, but not how Amazon runs it.` Take it from the request. If it names nobody, assume a developer who wasn't there, and say so in your reply. Two audiences get two films.
2. **Question:** what do they want to know, in everyday words?
3. **Answer:** one sentence.
4. **Wrong guess:** what would they have expected instead?
5. **Levels:** what does the outside look like, which box has to be opened, and which question sends the viewer in?
6. **Stops:** for each step, what is seen, what is said, which new box those words ask for, and why the next one follows.

## Let the sentence choose the picture

Write your explanation down, then go through it sentence by sentence. Certain words ask for a certain picture:

| The sentence says | Draw |
|---|---|
| if, unless, or, only when | a `diamond` with a question, and an answer on **every** way out |
| the same check again later | the same diamond, visited again |
| wait until | a diamond whose “no” leads back to itself: `+ wait -> wait: no`, and a dot that circles there: `wait ~> wait` |
| many, each, all of them | a stack: `{count: 5}`; a stack owns no fields, but one word on it can change: `+ centers "Data centers {{state: open}}" {count: 3}`, then `~ centers.state: shut` |
| many people or requests on their way | a crowd: `visitors ~> shop |By then, 400 people have come.| {count: 400}` |
| a human, a database, a letter: anything people know by its look | its own shape, every time: a human is a `user`, a database a `database`, an AI agent or a bot a `robot`, a waiting line a `queue`, a letter, an order or a page a `document`, the internet a `cloud`, a bin or file storage a `bucket`. It keeps its fields: `+ db "Orders" {shape: database}`, then `+ db.rows = 300`. A plain box is for what has no look of its own: a server, a program, a service. In a plain box, a human or a database is taken for one more server |
| two that behave differently | two boxes, each with its own state |
| inside, consists of, how it does that | a dive: `inside box { … }` and `into box` |
| belongs to, within | boxes in a box |
| too much, full, a limit | `bars` side by side, the limit as a bar of its own, and a sentence that says what happens beyond it; if you have no number, a word in a field, never an invented measurement. An example made up to show the idea is fine; say so in your reply |
| in order, waiting, versions | a list or a table on the box that owns it. A list of up to 17 short entries fits the screen, alone in its row |
| when each of them began and ended | one table with a row for each: `+ page.requests = { "Mail": {asked: "–", back: "–"} }`, then `~ page.requests key "Mail" field asked = "0 s"` |
| only one can have it | one field that is empty, then taken, on the box or diamond that hands it out |
| outdated, too late | a number on the thing, next to the number that is true now |
| at the same moment | dots on different arrows in one `par`, not a crowd, whose dots set out one after another |
| comes back round | arrows that close a loop |
| a new rule | the same boxes and the same input again, with one thing changed |

What none of these words asks for can stay a sentence on a dot.

### Decisions

A decision takes three beats: show the two things being compared, ask, then let the dot take the way out that applies. By the end, label every way out, also the one that isn't taken: it tells the viewer what else could have happened. Bring all ways out together in a `still`; elsewhere, every new arrow has to carry a dot. Only a way out to a box the words haven't raised yet waits, and comes with that box. Two answers can't lead to the same box, because only one arrow goes from one box to another. Give each answer a box that keeps what it found out, such as the last commit that worked and the first that didn't. If the same case is decided twice with different results, send it through the same diamond twice. Whatever the answer changes, change it after the dot has left the diamond, or the picture contradicts the answer.

### Levels

Dive when the outside raised a question that only the inside answers: “Now it is A's turn. Why does it write an old plan?” Without an open question, stay out. If a decision has to be seen next to what it does outside, don't dive either: draw the box open, with the diamond in it (`+ shop "Shop" { + stock "In stock?" {shape: diamond} }`).

- First show from the outside **that** the box works. Then open it to show **how**.
- A level has at most six boxes side by side; an open box counts as one there and may itself hold six. With everything in open boxes counted, at most 14. If it needs more, some of them belong inside one.
- Text must be readable in a video as small as in a chat. So a level also has a size limit, 552 by 290 units, and `--check` names the level that is larger. Boxes with tables are wide, people with tables wider still, so with them the screen is full earlier: show only the rows the story needs, and give a person's fields to something the person uses, such as their computer. A part that has done its job may go in the `still` that brings the next one.
- After coming out, something outside has changed or changes with the next dot. If nothing does, the dive wasn't needed.
- **The inside is as easy to picture as the outside.** Someone who doesn't program can watch a line of 40 people wait for the one at the counter. A mutex or the line of code behind it tells them nothing.
- **Go down once and come up once.** Every change of level makes the viewer find their place again, and a film that keeps jumping loses them. Finish what happens on one level before you open a box: what happened, then how it could, then why. If the outside needs the result first, show it and go in afterwards to explain it.
- A second visit is for a story that goes on inside. It plays the next `inside` block, and the inside keeps its boxes and values.
- An `inside` for an inner box stands within the `inside` of the box around it.
- Values don't flow in by themselves. Set the inner field at the start of the visit.

```markgraf
still "From outside" {
  + shop "Shop"
  + shop.order = "new"
}
into shop
~ shop.order = "refused"

inside shop {
  still "How the shop decides" {
    + order "Order" {shape: document}
    + stock "In stock?" {shape: diamond}
    + shelf "Shelves" {count: 3}
    + letter "Refusal"
    + order -> stock
    + stock -> shelf: yes
    + stock -> letter: no
  }
  order ~> stock |The shop looks before it promises.|
  stock ~> letter |The last one went this morning.|
}
```

## Tell it like a talk

1. **Start in the picture.** No title, no card, no text on an empty screen: a talk doesn't begin with the audience reading a poster. After a second the first boxes stand there, and the first dot is already doing the thing the film is about while its words name the situation and the question: `visitors ~> shop |It is 8:59, and the shop is busy.|`. Two or three dots: after twelve seconds at most the viewer knows the situation and the question. Who is involved can come after that. Begin with a corner of the picture you need anyway, not with a scene of its own that has to be cleared away.
2. **Start at the viewer's first thought, not at your fourth.** Leave out only what the viewer you named already knows:
   1. a situation they have been in, or a case they have heard of, and the question it raises
   2. who is involved, and what each of them is there for
   3. how it goes when all is well, once, from start to end, unless they see that every day
   4. what is different this time
3. **Follow one case to its end,** with real names and numbers. Bring in every part before it does anything.
   - **Say it, then show it.** Let the last line before a new part raise the need for it: “To get there, the app needs an address.” Then the address book appears. A box nobody has asked for yet is a riddle, and so is a field or a limit in it. This holds for every box: the database comes when the list has run out, the second worker when the first one is slow, the trash when something has to go. Only the box at the end of a way out that isn't taken may come without a word, together with its diamond. A box is only as high as the fields it has and grows with each new one, so a field can wait for its sentence, too.
   - A box added in a `still` stands there with its arrows at once. Anywhere else, also in a `par`, a box and an arrow each wait for the first dot or change that uses them.
   - **The first picture holds two or three parts,** only what the first dot needs. A box around others doesn't count. The next `still` brings the decision, a later one the result: `+ wait |Answer back?| {shape: diamond, in: loop}` puts a box into one that is already there.
   - If one table says it all, don't draw the same things as boxes, too. Three servers in a table, reached by one arrow and a crowd of three dots, beat three boxes with three arrows.
4. **One thing changes per step.** The rest of the picture stays where it is. A box that leaves and comes back under a new name moves everything around it, so keep its name and change its label or its arrows.
5. **Let the viewer see the decisive act,** and right after it what it does to the person or the part they care about. Whoever does it sends a dot for it. Show beforehand what that actor does and what it carries: an old plan in its hand explains the mistake before it happens. If someone believes something that isn't true any more, show what they believe next to what is true.
6. **Never show something false.** A reply that got lost goes to a visible sink, not to its receiver. An arrow that is true only for a while goes when it stops being true: if the page is the bank's real one again, the arrow from it to the thief has to go.
7. **Show the failure first, then the answer on the same diagram:** one new box, a diamond, a rerouted arrow. Taking the cause away proves it. The first dot that takes the new way says the idea: “The same again, with one new rule.” “Lock the lower account number first.”
   - **Never turn back in silence.** When the picture jumps to an earlier moment, starts over or is rebuilt, the words say so, on the dot just before (“So `await` has to leave the loop.”) or the one just after (“On a normal day, …”, “It is 9:00 again, and 400 people come.”). A film that opens on the failure goes back like this, too, and may show the failure again when its turn comes. Otherwise the viewer thinks the problem has solved itself.
8. **End on the first picture,** changed by the answer: what was broken goes through again, on a real trip. A closing remark that rides along on some arrow belongs in your reply, unless it is half of the answer: “1,000 commits take only 10 tries.” If the fix sits inside a box, let its name or a field outside show it: “Shop with lock”. Stop there. A real event may simply end with what the people did to repair it, and the wrong guess everybody had can be the failure you show first.

Boxes are parts of the system, never actions or results: “Charge” is no box, but a waiting line where things stay is one. In a film about code, a line of code is a part, too: `fetch(url)`. State is a field on the box that owns it. It changes right before or right after the dot that talks about it, and a new box may already hold its first value: a counter that still says 1 while “all 400 start the same query” makes the viewer doubt one of them. A label must be true from the first second: “Known to be broken: 17”, not “First that is broken: 17” if the first one is yet to be found. A rule that a part applies is a diamond inside that part, or beside it if the level would become a wide strip with tiny text.

## What the dots say

A dot carries its text along an existing connection. `a ~> b` sends from a to b; `a <~ b` sends back from b to a. A bare dot has no caption. With `{count: 400}` it brings a crowd. `copy` moves an actual value into a destination without removing the original.

- **Speak the way a person would in the room,** in the third person: “Old must never replace new.” “So A asks first.” Not a tag, and not what the arrow already shows. Say how many, whose, and why.
- **Every line makes sense by itself,** because each source line is shown alone while the dot travels. “Every second, 100 visitors” leaves the viewer hanging. Make it a sentence, or break a long one where a clause ends; then the second half may lean on the first. Keep a line to about 35 letters, 45 at most; the checker only rejects more than 60. Use as many lines as the thought needs, usually two or three, never more than five. Put the line break inside the pipes; `\n` prints literally.
- The words belong to the dot they ride on: who sends it, what it carries, what follows. An event that nobody sends, such as a deadline passing, is told by the next dot that runs into it. If no dot fits, the picture is missing a part or an arrow: whoever knows, asks or decides it can send the dot. Don't stop the film for a card with text. It covers the picture just when the viewer needs it.
- **A silent dot next to a speaking one is taken for what the words are about.** An answer that comes back while the caption says “News hasn't even been asked” looks like the request to News. Send it afterwards with a line of its own, or let only the field change. Two dots that run into a diamond together are fine if the words are about both: “Is this the address the key is for?”
- Use one word per thing, in titles, fields and speech. Say what a real term means when it first comes up.
- **Say the name your film is about.** `git bisect` or `Promise.all` that only turns up in a label goes unnoticed. The same goes for the fix: say what moves where, on the dot just before it moves.
- Standing text stays short: a box has one name, a field one value. No subtitles.

The words look for a free place beside their dot, away from boxes and arrow labels. On a short arrow between full boxes there may be none, so check the sheet.

## How long it takes

`--check` prints how long the film runs and how long its words take to read without the pauses between lines.

- a line on a dot writes itself at 20 letters a second, then stands for 0.8 seconds; the next line or step follows at once
- a dot takes as long as its lines, and at least 2 seconds
- a changed box takes 1 second, a dive into a box and back 4
- a `still` takes 1.5 seconds, and 2.5 if a value or a label changes in it
- an `attention` takes 0.8 and can't share its step
- several dots in one `par` take as long as one, and so do several changes to one box; a dot and a change in one `par` still follow one after the other

Aim for about a minute if the film stays on one level, and for a minute and a half with dives, with two decisions or with both; the same diamond asked twice counts as two. A few seconds more are fine if every cut would take a cause away. Viewers find two minutes too long. “For a five-minute slot” names the slot, not the film. A minute holds about ten dots with fifteen lines between them, four `still`s and six silent changes. Count them in your plan, before you write. If you are over:

- Give the normal case one or two dots. Leave it out if the viewer knows it.
- Let something travel. A dot that only carries a comment (“Her phone is fine”) belongs in the words of a dot that travels anyway, or nowhere.
- Look for silent changes. A lock that opens again or a bar that falls back to zero belongs in the `still` that starts the next part, or in the `par` that draws or removes the arrow it goes with. Only one box can change there, so keep the values you will reset together on one box. If they belong to different boxes, set back only what the next round needs, one plain line each; what the other boxes still say has to be true. If a second round starts from there, set back after the dot that says “The same again”, or the problem seems to vanish by itself.
- Don't say the same thing twice, such as “locked by” on an arrow and in a field.
- After the fix, dwell only on what goes differently.
- Show the failure once and the fix once.
- A third round that goes like the second needs no trip of its own: “The loop waits again, then once more.” Then change all the values it leaves behind in one `par`.
- Stop when the question from the start is answered.

Don't cut the introduction, a decision or a pause. **Never cut the sentence that carries the cause.** “The database can run only 100 at once” and “Now B cleans up the older plans” look like details, but without them nobody knows why it broke. Read the film once more after every cut and ask at the moment it goes wrong: has the viewer heard why this happens?

These lengths, the six boxes and the letters per line come from experience with Markgraf films. Nobody has measured them with people.

## Shapes and space

```markgraf
still "Closing time" {
  + pool "Swimming pool" {fill: #12466c, text: #ffffff, pattern: waves} {
    + jo "Jo" {shape: user}
    + sam "Sam" {shape: user}
  }
  + guard |Lifeguard
Everyone out!| {shape: user}
}
- jo
- sam
~ guard |Lifeguard
All clear.|
```

- A nested box shows membership. The box around the others can have a shape, too, such as a `database`, but not `user`, `robot` or `bucket`: they can only be dived into. Removing the last swimmer leaves an empty pool. Before a box can go, its arrows have to go (`- jo -> sam`), and so do the boxes in it.
- Shapes include `user`, `robot`, `file`, `document`, `database`, `queue`, `bucket`, `cloud`, `ellipse`, `parallelogram` and `diamond`. `{count: 3}` draws a stack. `{image: "./map.svg"}` embeds an image; PNG and JPEG also work.
- `+ a -> b: Yes` labels a directed edge. `+ a -- b` connects without an arrowhead, and dots travel it both ways. `~ a -> b => a -> c` reroutes it and drops its label, so use `-` and `+` for a labelled arrow. `- a -> b` removes it. Layout and routing are automatic.
- You don't place boxes: the arrows between them and their sizes do. If the sheet shows a tangle, or a short arrow where a sentence has to go, change who is connected to whom, or put boxes that belong together into one. A diamond inside its part keeps a level from becoming a wide strip, one beside it shows the ways out better: try both. An answer can go back along the arrow of its question (`a <~ b`) instead of needing a second one. Not at a diamond: its `yes` and `no` need arrows of their own, and these point at what happens next, not back at whoever asked. Only a loop leads back, with a word such as `no, next`. No dot travels against them. A wider box between two others, `{width: 320}`, leaves the words a place above it. Every such change, even a longer or shorter name, can turn the whole picture round, so look at the whole sheet again. To keep a level within its size, put a wide list alone into a box above, and the rest together into a box below.
- Every arrow in a moving scene must carry a dot at some point; add one that is only context inside a `still`.
- **Black and white, and one colour for one moment:** `{style: danger}` on the dot with which it goes wrong. If everything that works is green and every doubt is orange, the red one is lost among them. Most films need no other colour. Use one only to show what belongs together, and keep the meaning legible without it.
- Theme roles: `accent`, `info`, `success`, `warning`, `danger`, `store`, `external`, `muted`. A node can also set `fill`, `line`, `lip`, `text` and `pattern`. A dot accepts `style` or `color`; its words stay black.

## Data and attention

```markgraf
still "Search results" {
  + search "Matches"
  + search.ids = [17, 26, 42]
  + page "Selected item"
  + page.id = 0
}
~ search.ids circle: 1
copy search.ids[1] -> page.id
attention page.id
still "Item 26" {}
attention clear
```

- Boxes, people and robots can own typed fields. `+ job.state = "Running"` creates one; `~ job.state = "Failed"` changes its value without changing the box title. A field stays as long as its box; to be rid of it, remove the box. Fields that arrive together are packed to save room, short ones side by side, so their order isn't the one you wrote. Give the one that belongs on top a line of its own before the others. A box that holds other boxes can't have fields. Buckets, files and stacks can display named slots, not typed fields.
- Arrays are zero-based. `push` appends a value and `shift` removes the first one. To insert one, `push` the last value again and rewrite the cells before it: `~ search.ids[1] = 20`. Operations include `~ search.ids swap 0 2`, `~ search.ids pointer i: 1` and `~ search.ids strike: 0..1`. `none` clears a pointer, circle or strike.
- `+ cache.rows = {}` creates a table. `~ cache.rows key "A" = 5` sets an entry. `~` never takes a whole table, list or chart, only `+` does. Rows and columns are sorted by name, and a key added later leaves a gap until then: let it be the first or the last one. `+ build.seconds = bars { "Test": 6, "Build": 9 }` draws a chart. `~ build.seconds key "Test" = 2` animates a bar. The scale is set by the largest value of the whole film, so a bar of 20 next to a later 4,000 is a hairline from the start.
- `{{name: text}}` is a named part of a label. `~ box.name: Done` replaces its text. `attention box slot name` highlights it. A backticked slot can receive `copy page.id -> box slot name`. Fields and backticked slots use monospace; copies require matching text styles and a typed source.

## Text, timing and playback

- Labels support **bold** (`**bold**`), `*italic*`, backticks for code and `~~strike~~`. Line prefixes `#`, `##` and `-#` set heading, subheading and fine print. `{transition: flip}` turns changed lines over. `{transition: retype}` backspaces the old ending, then types the new one.
- `[@danger:bind failed]` and `[@#3983ed:port]` colour a phrase in a node label. Inside backticks, `[@keyword:return] [@function:lookup](id)` works in any language. Other names: `type`, `number`, `literal`, `comment` and film roles. Spans end at `]`. They can sit inside a slot: `{{call: [@function:serve](8000)}}`. A text update `~ app.status: [@danger:failed]` can change the colour; typed data stays literal.
- `+ note |The connection dropped.| {shape: exposition}` overlays text at the centre of the viewport, for a still that is nothing but text. `~ note |…|` changes it; `- note` reveals the diagram underneath. Films that explain something don't need it.
- The default is an animated graph. A standalone `still` header selects a static picture; `diagram sequence` selects lifelines. Within an animation, `scene "…" { … }` animates events and `still "…" { … }` holds a picture. `step name` gives a host a cue for controls or synchronized text.
- `par { … }` runs actions together. Only one dot in it can carry text. In a `par` and in a `still`, only one box can change its fields or its label (new boxes with their first fields don't count); the others need a statement of their own. The visible line limit is 60 characters.

## Look at it before handing it over

Run both after every edit. If the check fails, read the diagnostic, fix the source and check again. It also refuses a level that is too large for its text to be read in a small video, so the size of the text is taken care of. A passing check doesn't say whether anyone will understand the film, so look at the sheet:

```sh
markgraf film.markgraf --check
markgraf film.markgraf --sheet sheet.png
```

The sheet is one page with a picture of every step, its second and its source line. A caption moves with its dot, so also look at the start and the end of the trip that matters most: `--frame 3.5 --background -o frame.png` shows one moment large; leave out `--scale` there, it can crop the edges. Take the second from the sheet: there the line is written to its end. Do that once per level too, because inside a dive the sheet is too small to read. Ask of the sheet:

- Does the first row already show the thing happening, or only text?
- Go through the source from `+` to `+`. Which line before it asks for this box? If you can't point to one, move the box down or let the last line before it raise the need.
- Cover the captions. Can you still tell what went wrong, and why? If not, a decision, a level or a number is still hiding in the text.
- Does every “if” have its diamond, and every “many” its stack?
- Is every arrow and every value on the screen true at this moment?
- Does the picture change from step to step, or only the captions?
- Does every dive answer a question, and is the outside different afterwards?
- Has the viewer heard why each part is there before it appears?
- Does a caption cover a value that matters at that moment? Shorten it, or move it to another arrow.
