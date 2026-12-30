# Designing the diagram

Pick the drawing that lets a viewer work something out. These are choices, not a mandatory sequence, cast or analogy. If a sentence does the job better, use it.

## Find the frame worth drawing

Write the takeaway privately, then **try to draw the difference between it and a plausible misunderstanding**. “Python added TaskGroup” gives you a logo and a box. “Asking a writer to stop isn't the same as the file being closed” gives you a frame worth pausing on: the request has arrived, the file is still open, and Retry is disabled. End where they can see what became possible.

For a PR, read the diff and its tests. Identify the caller, a concrete input, and the observable result. Separate the library guarantee from the example application's choices. To compare versions, replay the same input up to the same decision; preserve the landmarks and change only what the patch changes. Don't fabricate a broken predecessor for a new feature.

## Choose what should move

| What the viewer needs to see | Markgraf choice | Misleading alternative |
|---|---|---|
| Two parties exchange something | Keep the participants in place. Put the request on `~>` and the actual reply on `<~`. Use `diagram sequence` if order across many callers is the whole issue. | Turning “Retry” or “Failure” into a machine that receives messages. |
| Something remains true after an event | Give the owner a field (`~ writer.file = "open"`) or a named slot on a shape. Use `copy` for a value that survives at its source. | A caption vanishes, taking the only evidence with it. |
| Membership or responsibility | Nest the files in their folder. Use `inside` and `into` only if a mechanism inside explains an otherwise surprising result. Return with its consequence. | An arrow from a folder to its contents implying the folder sent something. |
| A choice depends on data | Show the deciding value at the fork. Circle the inspected array cell or `attention` the field, then follow the selected branch. | Two equally bright routes with only a title saying which won. |
| Amount or identity changes | Keep the same bar scale, array, or table and update it in place. Leave the comparison value visible. | Rebuilding the whole graph and asking the viewer to compare from memory. |

A moving caption is useful for a sentence that belongs to a transfer. A fact needed **after** the trip belongs on the destination or another persistent owner. Don't stop the film for a card with text: it covers the picture. Context the shapes can't supply belongs in the words of the first dot. If two jobs overlap, show both in progress. Sequence the explanation of the overlap, not the work itself. Don't make viewers read two independent changes at once.

## Worked example: when can Retry appear?

[CPython PR #31270](https://github.com/python/cpython/pull/31270) added `asyncio.TaskGroup`: it reports a failure only once every task in the group has ended. In this illustrative app the two writers are tasks in one group, and Retry comes on after the error is caught outside it. Closing the file is the writer's own cleanup, **not** something Python does for arbitrary files.

Waiting has a shape here: a box that isn't empty yet. The film takes 13 seconds and needs two sentences.

```markgraf
par {
  + app "Photo app"
  + app.retry = "off"
  + group "TaskGroup" {
    + photo "Full photo"
    + small "Thumbnail"
  }
  + photo.file = "open"
  + small.file = "open"
  + app -> group
}
app ~> group |Save both files.|
par {
  ~ photo |[@danger:Full photo failed]|
  ~ photo.file = "closed"
}
- photo
~ small |Thumbnail, please stop|
still "One file is still open" {}
~ small.file = "closed"
- small
app <~ group |Nobody is writing any more.| {style: danger}
~ app.retry = "on"
```

An earlier version said the same in 143 seconds: two cards about Python, a sentence on every dot, and the same three boxes throughout. Cut what the viewer could have read faster.

## The vanishing caption test

Pause **after** the request disappears and **before** the outcome. What could still happen? Point to the marks that rule one possibility out. Here, the thumbnail is still in the box, its file is `open` and `retry` is `off`. If closing took ten seconds longer, Retry would stay off ten seconds longer. If a caption alone supplies the answer, put the missing evidence into the picture instead of writing a longer caption. Don't rely on scene names, the surrounding page or the diff to explain a frame. Try the pause with someone who hasn't seen the source; a compiler pass isn't a comprehension test.

## Where these choices come from

- [Google Technical Writing, *Illustrating*](https://developers.google.com/tech-writing/two/illustrations): design for the takeaway, focus attention, and expand a subsystem progressively. Here the takeaway is a design constraint, not a required title card.
- [Julia Evans, *How to teach technical concepts with cartoons*](https://jvns.ca/teach-tech-with-cartoons/): choose a small cast and put it in a revealing interaction. In Markgraf the actual services or tasks can be that cast; no invented character is necessary.
- [Heiser & Tversky, *Diagrams and Descriptions in Acquiring Complex Systems*](https://escholarship.org/uc/item/4s13g11b): arrows helped convey function in mechanical diagrams. We distinguish containment from communication and name what passes along a route.
- [Mayer, *Spatial Contiguity Principle*](https://www.cambridge.org/core/books/multimedia-learning/spatial-contiguity-principle/0824E3ABE3556D77AADBE7714EFA7BCD) and [*The Signaling (or Cueing) Principle*](https://www.cambridge.org/core/books/cambridge-handbook-of-multimedia-learning/signaling-or-cueing-principle-in-multimedia-learning/3972D4ACC628D5B53F7B2B4785DB2B06): keep related words and pictures close and guide attention to relevant evidence. A travelling label is one application, not proof that moving text always reads better.
- [Heer & Robertson, *Animated Transitions in Statistical Data Graphics*](https://vis.stanford.edu/papers/animated-transitions.html): compare direct and staged transformations. Their experiments studied charts, not software reviews. Keeping the same actors and staging a difficult handoff are Markgraf adaptations.

The pause test and the example are design proposals, not measured learning outcomes. See the [Python TaskGroup contract](https://docs.python.org/3/library/asyncio-task.html#task-groups) for the actual cancellation and exit rules.
