---
name: markgraf
description: Explains what happened with a Markgraf diagram instead of a long text reply. Use when creating or editing .markgraf files, visual agent updates, PR walkthroughs, animations, or infographics.
---

# Markgraf

[Full source language reference](references/language.md) — grammar, semantics and compiler constraints without examples.

The goal is for a human with little time to understand **what happened and why it matters** at a glance. Movement can show who did what, where something went, and where it broke. A change that’s obvious in the picture needs very few words.

For an explanation, use the [five design decisions](references/diagram-brief.md). Put a message on the dot; leave a fact needed later on its owner. For a worked PR example and sources, see [Designing the diagram](references/diagram-design.md). When asking for independent drafts, pass the short brief and language reference without the worked solution.

## Messages in motion

Keep stationary text to the shortest unambiguous name or value. Prefer one word on one line. No box subtitles. Let the moving message explain the action instead of repeating it on the edge.

```markgraf
still "Karaoke" {
  + app "Karaoke app"
  + music "Music player"
  + lyrics "Lyrics screen"
  + app -> music
  + app -> lyrics
}
app ~> music |Play the song.|
app ~> lyrics |Show the words.|
app <~ music |The stream stopped.
There's no more audio to play.| {style: danger}
app ~> lyrics |Clear the screen.|
app <~ lyrics |Screen cleared.| {style: success}
```

A dot carries its text along an existing connection. `a ~> b` sends from a to b; `a <~ b` sends back from b to a. A bare dot has no caption. `copy` moves an actual value into a destination without removing the original.

Make multiline travelling captions the main narration of a flow. At the decisive handoff, put what is sent and why it matters on **the same dot**. Check that the opening and closing pipes are on different source lines: `\n` inside pipes prints literally. Each line replaces the previous one during the trip, so the whole explanation occupies just one line. Keep simple acknowledgements short.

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

- A nested box shows membership. Removing the last swimmer leaves an empty pool. `inside pool { … }` defines a separate level of detail; `into pool` and `out` move the camera between levels.
- Shapes include `user`, `robot`, `file`, `document`, `database`, `queue`, `bucket`, `cloud`, `ellipse`, `parallelogram` and `diamond`. `{count: 3}` draws a stack. `{image: "./map.svg"}` embeds an image; PNG and JPEG also work.
- `+ a -> b: Yes` labels a directed edge. `+ a -- b` connects without an arrowhead. `~ a -> b => a -> c` reroutes it. `- a -> b` removes it. Layout and routing are automatic.
- Start monochrome. Colour only to show what belongs together, separate figure from ground, or encode a consistent meaning. Keep the meaning legible without hue. Don't give every participant its own colour.
- Theme roles: `accent`, `info`, `success`, `warning`, `danger`, `store`, `external`, `muted`. A node can also set `fill`, `line`, `lip`, `text` and `pattern`. A dot accepts `style` or `color`.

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

- Plain boxes can own typed fields. `+ job.state = "Running"` creates one; `~ job.state = "Failed"` changes its value without changing the box title. People, robots, buckets and files can display named slots, not typed fields.
- Arrays are zero-based. `push` appends a value and `shift` removes the first one. Operations include `~ search.ids swap 0 2`, `~ search.ids pointer i: 1` and `~ search.ids strike: 0..1`. `none` clears a pointer, circle or strike.
- `+ cache.rows = {}` creates a table. `~ cache.rows key "A" = 5` sets an entry. `+ build.seconds = bars { "Test": 6, "Build": 9 }` draws a chart. `~ build.seconds key "Test" = 2` animates a bar on the same scale.
- `{{name: text}}` is a named part of a label. `~ box.name: Done` replaces its text. `attention box slot name` highlights it. A backticked slot can receive `copy page.id -> box slot name`. Fields and backticked slots use monospace; copies require matching text styles and a typed source.

## Text, timing and playback

- Labels support **bold** (`**bold**`), `*italic*`, backticks for code and `~~strike~~`. Line prefixes `#`, `##` and `-#` set heading, subheading and fine print. `{transition: flip}` turns changed lines over. `{transition: retype}` backspaces the old ending, then types the new one.
- `[@danger:bind failed]` and `[@#3983ed:port]` colour a phrase in a node label. Inside backticks, `[@keyword:return] [@function:lookup](id)` works in any language. Other names: `type`, `number`, `literal`, `comment` and film roles. Spans end at `]`. They can sit inside a slot: `{{call: [@function:serve](8000)}}`. A text update `~ app.status: [@danger:failed]` can change the colour; typed data stays literal.
- `+ note |The connection dropped.| {shape: exposition}` overlays text at the centre of the viewport. `~ note |…|` changes it; `- note` reveals the diagram underneath.
- The default is an animated graph. A standalone `still` header selects a static picture; `diagram sequence` selects lifelines. Within an animation, `scene "…" { … }` animates events and `still "…" { … }` holds a picture. `step name` gives a host a cue for controls or synchronized text.
- `par { … }` runs actions together. Only one parallel dot can carry text, and one existing box can change per beat. The visible line limit is 60 characters.
- Run `markgraf film.markgraf --check` yourself after writing or editing. If it fails, read the diagnostic, fix the source and check again. `--play` opens the player. `--frame 3 -o frame.png` renders a moment in seconds. A successful check doesn't tell you what viewers will understand.
