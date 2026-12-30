# Markgraf source language

This describes the `.markgraf` text language, not the JSON API, host controls or renderer flags. In productions, `<…>` is a metavariable, `[ … ]` is optional, `( … )*` repeats zero or more times, and spaced ` | ` separates alternatives. Other punctuation is literal. In particular `{` and `}` delimit actual blocks or attribute lists. Literal brackets in array syntax and literal pipes in labels are identified separately. Metavariable names are not keywords.

## Document and lexical rules

    <doc>       ::= [ <mode> ] [ seed <uint> ] [ min-font-size <positive> ]
                    [ stretch-nodes ] [ format <format> ]
                    ( color <color-role>: <color> )*
                    ( font serif | font <face>: <font-source> )* ( <item> )*
    <mode>      ::= still | diagram sequence
    <format>    ::= landscape | portrait
    <item>      ::= <statement> | <frame> | step <id> | inside <id> { <doc> }
    <frame>     ::= scene [ <name> ] { <body> }
                  | still [ <name> ] { <body> }
                  | title [ <name> ] { <body> }
    <body>      ::= ( <statement> )*
    <statement> ::= <operation> | seq { <body> } | par { <body> }
    <operation> ::= node, edge, token, data, copy, attention or dive command below
    <digit> ::= ASCII 0 through 9
    <nonzero-digit> ::= ASCII 1 through 9
    <newline> ::= LF | CRLF | CR
    <uint> ::= <digit> ( <digit> )*
    <positive> ::= <uint> [ .<uint> ]

- Header order is fixed. Directives are written on separate lines; mode headers specifically require a statement boundary, font and color values consume the remainder of their line (except a font comment). No mode line means animated; no explicit `animation` directive. A line containing just `still` selects the document mode; `still` with an opening brace on its line is a frame. Modes cannot be repeated or introduced later.
- Keywords and identifiers are case-sensitive. `<id>` starts with an ASCII letter or underscore, then ASCII letters, digits, underscores or hyphens. A hyphen followed by `-` or `>` is not part of the id. Keywords are context-sensitive; a statement-leading keyword can preempt an id. Frame and step names have different grammars.
- Spaces and tabs separate tokens within a statement. Statements end at LF, CR, a `#` line comment, enclosing `}` or EOF. No semicolon separator. Whitespace, blank lines and `#` comments are ignored between statements; indentation is not structural. `#` can instead be data inside delimited labels/strings or a color. Open `par` and `seq` on the same line as the keyword. Operations can span lines only where their grammar accepts it.
- `<uint>` is unsigned decimal digits. `seed` sets the deterministic seed, default 0 (use the signed 32-bit nonnegative range). `<positive>` is digits optionally followed by `.` and digits, greater than zero, no exponent. `min-font-size` sets the readable label floor in CSS pixels, default 12. `stretch-nodes` enables automatic widening for fan-in/fan-out, off by default. `format` sets the frame orientation, default landscape. `color` sets a role globally; a later assignment to the same role replaces the earlier one. `font` is root-only. Color and face vocabularies appear below.

## Frames, state and control flow

- Frames, `step` and `inside` definitions are **document-level items only**. Never nest them in `scene`, `still`, `title`, `seq`, `par` or a node declaration. A separate `inside` document has its own document level. A frame's `<name>` is the trimmed text up to `{` on that line (no embedded `{` or newline); one pair of surrounding double quotes is stripped. No name or empty name means anonymous. Frame names are metadata, not on-canvas headings. Named keyframes must be unique within a document, including all visits to one interior. Anonymous ids use `kf-` followed by a counter; explicit ids can collide with them.
- Bare animated statements run in source order. `scene` groups statements in source order; it neither clears state nor applies them all at once. Its name attaches to the first structural snapshot or flow, not to a dive. An empty scene has no duration. The first snapshot establishes the initial graph. Subsequent operations act on the current graph, including across frame boundaries. Durations derive from the operations, text, layout and playback settings; no duration or sleep statement.
- `still` and `title` flatten their bodies into one structural snapshot and hold it (default hold 1.5 s, potentially longer for opening exposition). Edge labels are shown on settled static snapshots. `still` may have an empty body to hold the current graph. `title` requires a nonempty structural body and differs by metadata, not a separately drawn title. Neither permits tokens, dives or copies. They do not reset state.
- `step <id>` is a unique, zero-duration host cue at the current time, animated mode only. It is not a pause or a visible label. Step names have their own namespace.
- Structural operations are node, edge and data mutations, copy and attention. Flow operations are moving tokens. Dives are `into` and `out`. A pure-flow `seq` groups successive movements in one flow. A pure-flow `par` starts its branches together; `seq` within it orders a branch. In a grouped flow, the continuation of a nested `par` is anchored to its first nonempty branch's last event, not necessarily the longest branch. A structural-only `par` applies its leaves in written order to one snapshot, including nested groups. Dives remain sequential. Mixed structural/flow/dive blocks decompose into ordered steps, not synchronized branches. `copy` is forbidden anywhere under `par`; `attention` must be alone in its structural snapshot.
- In each `par`, **at most one branch** may carry travelling text anywhere in its subtree (nonempty token labels or captioned copies). Separate branches cannot send along the same ordered pair of endpoints, even within nested sequences. Opposite directions are distinct. These checks are recursive. Per structural transition, **at most one existing node** may change its settled label or fields. Multiple compatible changes within it are possible. New and removed nodes do not count as changed existing nodes. This also applies to static snapshots following earlier state.

## Interior documents and validation

    inside <id> { <doc> }
    into <id>
    out

- `inside` defines a separate, initially independent document for a node; it does not display it or execute in the surrounding timeline. Definitions can precede or follow use. `into` requires a currently present node with a definition. It dives, plays the interior, then returns automatically. `out` explicitly marks that retreat; it is optional and requires a preceding unmatched `into` in the same document. Further dives are possible within child documents. An inline open container is not an `inside` definition.
- One `inside` block replays on every visit. Multiple `inside` blocks for one id concatenate as successive visits, sharing graph, field and naming state. Each `into` consumes the next visit; after the last, no further child scenes play. The first block supplies document settings. Interiors share the outer format and fonts; their own role colors override inherited ones.
- In animated mode **with token flow**, all nodes and edges present in animated or flow-bearing snapshots must participate in flow at least once, except topology also present in a `still`/`title` snapshot. Token endpoints and traversed edges count. Exposition nodes, enclosing open boxes and owners with a non-definition variable edit (not merely a definition) are exempt from the node requirement. A label change alone is not a token visit. There is no text command for an internal fill event. A purely structural animation does not trigger this coverage rule.
- Authoring limits apply at each level, including interiors: no more than 6 simultaneously visible top-level boxes, 6 direct children per open container, 14 visible boxes including containers and descendants combined. Exposition overlays are excluded. Parsing success does not imply semantic, layout or rendering validity.
- `keyframe`, `+node`, `+edge`, `+conn`, `-node`, `-edge`, `-conn`, `~edge`, `enter`, `exit` are rejected legacy spellings, not aliases. Neither bare `->` nor `<-` is a movement command.

## Graph statements

Graph state is local to one document. *Live* means present at the point of the operation. Structural statements apply in source order, including within a simultaneous change; a reference cannot depend on a later addition. A leading `+`, `-` or `~` requires horizontal whitespace before the first identifier. Horizontal whitespace around arrows and `=>` is optional. Dots in qualified names are adjacent to both identifiers.

### Nodes and open boxes

    <node-add> ::= + <id> [ <label> ] [ <node-attrs> ] [ <open-body> ]
    <open-body> ::= { <graph-member> ( <graph-member> )* }
    <graph-member> ::= <node-add> | <edge-add>

Addition requires a nonlive ID. Node attributes are accepted only on addition. A node ID remains the same when its label changes.

An opening brace on the declaration line starts an open body if the first non-whitespace, non-comment character inside is `+`; otherwise it starts attributes. With both, attributes come first and the body opens after them on the same line. Empty braces alone are empty attributes. Body statements use ordinary statement terminators. The declaration and body form one implicit `par`, with the parent added first. This is visible containment, not an `inside` subdocument or a new ID scope.

Direct child declarations acquire the enclosing ID as parent and cannot also specify `in`. They may have bodies of their own. Edge additions do not acquire a parent; their endpoints need not be local to the braces. Direct field definitions, changes, deletions, token movements, dives and `seq` are not body members. The parser also accepts a subsequent explicit `par` whose first item is a node addition without `in`: it assigns the enclosing parent to that first item only and does not apply the member filter to the rest of that group.

Outside implicit child placement, `in` assigns the named live parent at addition. Neither form requires a particular parent shape or a prior open body. A node may have at most two containing ancestors, counting both forms together. There is no separate move or reparent operation. A parent survives removal of its last child. A node and any ancestor cannot be joined in either direction by an edge, connection, repoint, `via` result or token. Other container boundaries do not restrict endpoints.

### Label changes

    ~ <id> <label>
    ~ <id>.<id> <label>

Both require a live node, a replacement label and no attribute block. The first replaces the entire template, including its slots, without changing typed fields. The second requires an existing slot in the current template and replaces all its occurrences with text, replacing any stored scalar there; it does not parse a new template. Typed assignments use the data grammar. An active attention target must remain valid in the resulting snapshot.

### Edges, repointing and deletion

    <edge-add> ::= + <id> <link> <id> [ <label> ] [ <edge-attrs> ]
    <link> ::= -> | --
    - <id> <link> <id>
    ~ <id> -> <id> => <id> -> <id>
    - <id> ( via <id> <id> )*

- `->` identifies a directed edge by ordered endpoints. `--` identifies an undirected connection by unordered endpoints. Opposite directed edges and a connection are distinct; self-loops are permitted. Addition needs two live endpoints and a nonlive edge identity. A label is optional, not part of identity, and shown as long as the edge is. The only allowed edge attribute is `line`. Deletion requires the exact live kind and endpoint identity. Neither deletion nor repointing takes labels or attributes.
- Repointing requires a live directed edge on the left. Either or both endpoints may change. The replacement endpoints must be live; the replacement edge must not already be live unless identical to the original. The result is an unlabelled directed edge, even for an unchanged pair. There is no undirected repoint or separate edge relabel.
- Node deletion requires a live node with no live children, no active attention on that owner and no variable operation on it in the same beat. It removes current fields, not their schema history. It does not silently drop incident edges. Every incident edge still live at deletion must be covered by `via`; undirected connections therefore require earlier removal.
- Each `via` takes two whitespace-separated IDs on the deletion line, in predecessor, successor order, without arrows. It requires the directed edge from the predecessor to the deleted node and the directed edge from that node to the successor. It consumes those edges and creates an unlabelled directed edge from predecessor to successor. All clauses test the same pre-deletion edge set: input edges can be shared, but no output may already exist or duplicate another output. The union of consumed edges must cover all remaining incident edges.
- Deleted IDs may be added again. Membership in the live graph and node label templates are snapshotted, but node geometry, containment and style, and edge definitions and colours, are shared by identity across the document. Re-adding replaces that metadata. Repointing and `via` do not transfer line colours; an existing colour entry for the resulting edge identity is left intact.

### Movement tokens

    <id> ~> <id> [ <label> ] [ <token-attrs> ]
    <id> <~ <id> [ <label> ] [ <token-attrs> ]

`~>` travels left to right; `<~` reverses the operands. A statement emits one movement event without changing graph or data state. There is at most one ordinary label, not a node template. With no label the token has no caption. Token style attributes apply only to that event; `transition` is rejected and other unrecognized token keys are ignored.

A caption moves with its dot. It keeps one place for the whole trip: above the dot and to the right if that leaves boxes and arrow labels readable, otherwise the nearest free place. Where nothing is free, it covers as little as it can. In animated graphs only **one line at a time** is visible: actual line breaks in a `|…|` caption replace the previous line during the same trip. A caption folds into two short lines where one long line would not fit beside its arrow. Each line writes itself at 20 characters a second and stands for 0.8 seconds; a trip lasts as long as its lines, and at least 2 seconds.

Graph movement requires a preceding structural snapshot and two live endpoints. It is not a still/title operation. Route selection takes the first live match: directed edge in travel order, reverse directed edge traversed backwards, then undirected connection traversed in the requested direction. No match is an error; neither a new edge nor a multi-edge path is inferred. Only the selected edge and the two endpoints count as visited.

## Labels and strings

    <label> ::= <string>
              | :<line-text>
              | |<pipe-text>|
              | |md<newline><pipe-text>|
    <string> ::= "<quoted-text>"

The enclosing `|` characters are literal. All four forms allow empty text. Delimiters are removed before interpreting the label.

- **Quoted:** preserve whitespace. An unescaped `"` ends the string; an unescaped LF is illegal. `\n`, `\r`, `\t` decode to LF, CR, tab. Backslash followed by any other single BMP character drops the backslash and retains that character, including `"`, `\` or an actual LF. No JSON or Unicode escape decoding. This is separate from the JSON strings in typed data.
- **Colon:** trim the text up to, but not including, CR, LF, `#`, `{`, `}` or end of input. No delimiter escapes. Quotes and pipes here are text.
- **Pipe:** read through the next closing `|`. Each `\|` consumes both characters and contributes one literal pipe. No other escape is decoded at this stage. Braces, hashes, quotes and line breaks are text. The `md` form requires exactly `|md` immediately followed by CRLF, LF or CR; otherwise the ordinary pipe form applies, retaining `md`.
- **Both pipe forms:** split on LF, remove all leading and trailing blank lines, then strip leading spaces/tabs and trailing spaces/tabs/CR on each retained line. Restore **one space** on each nonempty line after the first if it originally had any leading spaces/tabs. Preserve interior spaces, blank lines and LF separators. An all-blank block becomes empty.

### Node templates and inline color

    <slot> ::= {{<slot-name>:<slot-text>}}
    <ink-span> ::= [@<ink>:<span-text>]
    <ink> ::= <color-role> | <hex> | keyword | literal | number | function | type | comment

The square brackets in `<ink-span>` are literal. Node declarations and whole-node relabels parse templates; edge, movement and copy labels do not. This step precedes rich text, including inside backticks. A rich-text backslash does not escape template or ink delimiters.

- Outside slots every `{{` starts a slot. `<slot-name>` starts with an ASCII letter or `_`, followed by ASCII letters, digits, `_` or `-` (including consecutive hyphens; operation operands still require `<id>`). Spaces, tabs, LF and CR are allowed around the name. The first `}}` ends the value. Trim its edges; it may be empty or multiline. No nesting or delimiter escape. A stray `}}` outside a slot is text. Malformed slots fail conversion.
- A slot displays its value, not its name or delimiters. Repeated names share one value; their trimmed initial text must agree exactly. Text replacement changes all occurrences without parsing new slots and clears any scalar payload. A whole relabel replaces the template and all its values. Typed slot writes, copy endpoints and attention require one occurrence. Assigned or copied scalars are literal data; initial and replacement text may contain markup. For copy compatibility, only unescaped backticks in non-slot template text before the slot determine whether it is monospace; slot contents do not affect that test.
- Inline color is parsed separately in each non-slot text segment and each textual slot value. The first `:` separates the ink name from a nonempty body ending at the first `]`. No LF in the body, no nesting, no escaping `]`, no trimming of the body. Unknown, empty or unfinished annotations remain text. Names are exact; only hex, not OKLCH, is accepted as a literal inline color. `keyword`, `literal`, `number`, `function`, `type`, `comment` alias `accent`, `success`, `warning`, `info`, `store`, `muted`, respectively. The annotation contributes only its body to the label. Ordinary graph node text uses the specified ink over the line's default; sequence lifelines and exposition retain the body without the per-span color.

### Rich text

All label forms recognize the following after outer decoding. Inline styles can combine and continue across LF. Only the line size resets at LF.

- At the exact start of a line, `#`, `##` or `-#` followed by one ASCII space consumes that prefix and space. The respective scales are 1.5 (bold), 1.25 and 0.8; otherwise 1. A retained leading space prevents recognition. Size markers are checked even across an open code span.
- A backslash quotes the next character literally, even in code. A final unpaired backslash remains visible. Quoted labels have already passed through string escape decoding.
- A single backtick toggles monospace code. Outside code, `**` toggles bold and, only in `|md` mode, `==` toggles highlight. Unclosed toggles stay active to the end; their markers are not displayed. Code suppresses recognition of the other inline markers, not styles already active.
- Outside code, successive pairs of `~~` delimit strikethrough. An unmatched delimiter is literal.
- Outside code, a single `*` or `_` opens italic after a non-word character or at the start, immediately before non-whitespace. The same delimiter closes after non-whitespace, immediately before a non-word character or the end. Word characters are ASCII letters, digits, `_` and all non-ASCII characters; whitespace here is space, tab, LF or CR. `**` takes priority. Only one italic opener can be pending; unmatched markers remain literal.

### Text limits

The parser permits at most **60 Unicode code points per line**, splitting on CR or LF. For labels it counts visible text after decoding and active markup removal, including spaces and literal markers. A valid node template counts the combined visible text of all parts, including repeated values; malformed templates fall back to ordinary rich-text counting before conversion diagnoses them. Slot replacement text is measured separately, with ink but without slot expansion; the combined label is not rechecked on substitution. Frame names, decoded JSON strings (including keys) and ordinary quoted attribute values count literally. The limit does not apply to identifiers, image or font sources, or raw color values.

The colon scanner and the template parser for node declarations and whole relabels accept only Basic Multilingual Plane (BMP) characters. The quoted and pipe scanners themselves accept supplementary code points, so passing the outer label parser does not imply passing template conversion.

## Attributes

    <attrs> ::= { [ <attr> ( , <attr> )* ] }
    <node-attrs>, <edge-attrs>, <token-attrs> use <attrs> with the matching keys below.
    <attr> ::= <id> : <attr-value>
    <int> ::= <uint>  (attribute context)
    <number> ::= decimal attribute value, quoted or unquoted
    <ordinary-value> ::= <id> | <string> | <digit>(<digit> | .)*

Spaces/tabs are optional around punctuation. No trailing comma, comments or line breaks between attributes. Keys are case-sensitive. A repeated key keeps its last value for semantic checks; all occurrences must scan. `<attr-value>` depends on the key, even for ignored keys:

- `image` requires a quoted string, with normal string escapes but no length check.
- `fill`, `line`, `text`, `lip`, `color` take nonempty raw text through the next comma, `}`, LF or CR, excluding the terminator. Trim it; `#` is not a comment. No surrounding quotes for colors.
- All others take `<ordinary-value>`. The numeric token starts with an ASCII digit and consumes digits and dots only. Quoted values are decoded before key-specific checks, so names and numbers can also be quoted.

Recognized entries by context:

    <node-attr> ::= shape : <shape> | image : <string> | in : <id>
                  | width : <number> | height : <number> | count : <int>
                  | style : <role> | fill : <paint> | line : <color>
                  | text : <color> | lip : <color> | pattern : <pattern>
                  | transition : <transition>
    <edge-attr> ::= line : <color>
    <token-attr> ::= style : <role> | color : <color> | count : <int>

Node declarations ignore other keys. Edge declarations reject every other key. Movement tokens reject `transition` and ignore other unrecognized keys. A token's `color` overrides its `style`; absent both it uses `accent`. A token's `count` is a positive integer, default 1: that many dots make the trip, the one with the caption included. The others are small, set out one after the other and keep arriving for the whole trip. More than 40 look like 40. An edge without `line` uses the default stroke. These are graph rendering semantics; sequence conversion does not carry node or movement styles.

### Shapes, dimensions and content

    <shape> ::= rectangle | rect | cylinder | cyl | database | parallelogram
              | diamond | ellipse | document | doc | cloud | drum | queue
              | user | robot | bucket | file | exposition

- Default `rectangle`; `rect` = `rectangle`, `cyl` and `database` = `cylinder`, `doc` = `document`, `queue` = `drum`. `cylinder` is upright, `drum` horizontal. `user`, `robot`, `bucket`, `file` are actor shapes. `file` and `document` are distinct.
- An omitted node label defaults to the identifier, except that an image or the presence of **both** dimension keys makes it empty. An explicit empty label stays empty. `in` names an already present parent; lookup uses the decoded value literally. It cannot also supply the parent of a node directly nested in an open box.
- `width` and `height` are independent pixel dimensions. Parsing takes a finite numeric prefix if possible, otherwise the dimension is absent; the keys still affect the label default. Ordinary graph sizing starts with one grid cell per unspecified or nonpositive dimension; positive values convert at 32 pixels per cell with a one-cell floor. One cell denotes automatic sizing. Content and shape can affect final bounds. Text lines break at authored newlines, not by wrapping.
- `count` is a positive decimal integer through 2147483647, default 1. It counts the front node plus stacked copies, not distinct identifiers. Typed fields require count 1 and no image, and the shape can't be `bucket` or `file`.
- `image` names a path or URI. The parser does not check the asset. Graph conversion allows images on geometric shapes and exposition, not actors. Sequence conversion rejects them. Ordinary image nodes reserve a caption strip below the picture for nonempty labels. With known natural dimensions, one dimension scales proportionally, two fit the picture proportionally within both bounds, neither caps the longest side at 240 pixels without enlargement. With unknown natural dimensions, omitted width/height default to 160/100 pixels. Image sizing uses parsed dimensions directly, not the ordinary grid floor.
- A graph snapshot can show **one exposition card per level**. Relabel it with `~` or remove it with `-` before adding another. A card cannot be inside an open box, contain boxes, or send or receive a travelling token. Use ordinary graph nodes for those roles.
- `exposition` is a centered viewport overlay, not graph geometry; incident routes are excluded from layout. It can include an image. It trims each line and omits empty visible lines, revealing pages of up to three lines. At completed reveal only the final page is shown. Changed text switches at the relabel midpoint rather than using the ordinary node transition.

### Roles, colors, patterns and transitions

    <role> ::= accent | info | success | warning | danger | store | external | muted
    <color-role> ::= <role> | fine
    <color> ::= <hex> | oklch(<fraction> <color-number> <color-number> [ / <fraction> ])
    <hex> ::= #<hex-digits>
    <fraction> ::= <color-number>[%]
    <paint> ::= [ <color-number>deg ] <color> ( -> <color> )*
    <pattern> ::= dots | hatch | backhatch | crosshatch | waves | diagonal-waves
                | tartan | solid | gradient [ -<direction> ]
    <direction> ::= up | right | down | left | <int>
    <transition> ::= letters | flip | retype

- A node's `style` selects theme-derived fill, outline and text colors. Role color assignments supply hue and chroma for this derivation; film assignments override host colors by role. Explicit `fill`, `line`, `text` override the corresponding parts independently. `lip` sets the lower band and stacked copies; otherwise a resolved fill supplies a deeper shade of its last stop. Unspecified parts without overrides use theme defaults. `fine` is a color role, not a style. It overrides ordinary fine-print ink in boxes; otherwise fine print uses the box text color.
- Hex uses 3, 4, 6 or 8 case-insensitive hexadecimal digits in RGB or RGBA order; short components duplicate their digit. Alpha defaults to opaque. OKLCH fields are lightness, chroma, hue in degrees and optional alpha (default 1). `%` divides lightness or alpha by 100. No component range checks. Whitespace is optional between separable fields and around `/` and `->`, not within `oklch(` or before `%` or `deg`.
- `<color-number>` accepts signed decimals, including a leading or trailing decimal point, and `e`/`E` exponents. The scanner also accepts `NaN`, `Infinity`, `+Infinity`, `-Infinity`. Its decimal token matches `[+-]?[0-9]*(\.[0-9]*)?([eE][+-]?[0-9]*(\.[0-9]*)?)?` and must have a finite numeric prefix.
- Only `fill` accepts a gradient. One stop without an angle is solid; an angle or multiple stops gives a linear gradient with evenly spaced stops. Angles run clockwise from up; default 180 degrees.
- `pattern` applies to the body of an open box, default `dots`. `solid` removes texture. `gradient` is a separate dithered darkening pattern, default down. The suffix joins directly, without spaces. `up`, `right`, `down`, `left` correspond to 0, 90, 180, 270 degrees. Numeric suffixes are nonnegative decimal integers reduced modulo 360.
- `transition` belongs to the node declaration. `letters` (default) changes individual letters; `flip` turns changed lines; `retype` preserves a common prefix, erases the changed ending and types its replacement. Formatting-only changes do not trigger `flip` or `retype`.

### Font faces and asset sources

    <face> ::= regular | bold | italic | bold-italic
             | mono | mono-bold | mono-italic | mono-bold-italic
    <font-source> ::= <path-or-URL>

`font serif` sets the film's text in the bundled serif, once and instead of text faces; monospace faces may stand beside it.

Font sources are nonempty trimmed text up to `#`, CR, LF or end of input. Internal spaces are retained. Quotes and backslashes have no special meaning. Each face may occur once in the whole-film header, not inside a nested document. Text and monospace form independent families. A supplied family replaces the host family as a group; missing faces match within that family. An absent family uses the host or theme. Bold faces register at weight 700, other faces at 400; italic faces are slanted.

Asset resolution is separate from parsing. Film-relative files resolve from the document directory. Supported image formats are static SVG, PNG and JPEG. Native image rendering accepts `.svg`, `.png`, `.jpg`, `.jpeg` paths or self-contained data URIs, not remote URLs; stdin requires data URIs for images. Native fonts are `.ttf` or `.otf` files, not URLs or data URIs; stdin requires absolute film font paths. Desktop embedding also accepts `.woff` and `.woff2` fonts and self-contained data URIs. Relative paths on desktop must remain under the document directory after link resolution. Browser images resolve against the host page and require same-origin or CORS access.

## Data and named-slot updates

### Definitions and literals

    <qualified> ::= <id>.<id>
    + <qualified> = <snapshot>
    <snapshot> ::= <scalar> | <array> | <dictionary> | bars <chart>
    <array> ::= [] | [<scalar>( , <scalar> )*]
    <dictionary> ::= {} | { <pair> ( , <pair> )* }
    <pair> ::= <scalar> : <entry>
    <entry> ::= <scalar> | <record>
    <record> ::= { <member> ( , <member> )* }
    <member> ::= <id> : <scalar>
    <chart> ::= {} | { <bar> ( , <bar> )* }
    <bar> ::= <scalar> : <data-number>
    <scalar> ::= <json-string> | <data-number> | true | false | null | <blank>
    <blank> ::= { "markgraf" : { <option> ( , <option> )* } }
    <option> ::= <json-string> : <json-string>
    <data-number> ::= <integer> [ .<digits> ] [ <exponent> ]
    <exponent> ::= ( e | E ) [ + | - ] <digits>
    <index> ::= <integer>
    <integer> ::= [ - ] ( 0 | <nonzero-digit> ( <digit> )* )
    <digits> ::= <digit> ( <digit> )*

Brackets delimiting arrays and subscripts are literal. The dot joins owner and name without spaces. Require horizontal whitespace after the statement sign, on both sides of `=`, after `bars` and between separate word operands. In collection literals, horizontal whitespace is optional inside delimiters and around commas and colons. No trailing commas, comments or line breaks inside collections, except that `<blank>` also permits CR and LF between its tokens. No data attributes.

- Numbers and indices contain no whitespace; digits are ASCII decimal. No leading `+`, no extra leading zero, no omitted digits in a fraction or exponent. Numbers must convert to finite values. Indices must fit signed 32-bit integers; operation bounds are checked separately.
- `<json-string>` is double quoted. Raw characters below U+0020, double quote and backslash are excluded from its body. Escapes: `\"`, `\\`, `\/`, `\b`, `\f`, `\n`, `\r`, `\t`, `\u` followed by four hexadecimal digits. The 60-code-point line limit applies to decoded strings, including keys and blank options. Data is literal, not label markup. Strings display without quotes, other ordinary scalars in JSON notation.
- `<blank>` requires the option `"type": "empty"`. Optional `"lengthFromText": <json-string>` supplies measurement text, default empty. It displays no text and is a distinct scalar, not `null` or an empty string. The parser takes the first occurrence of each recognized option and ignores other string pairs. In snapshot and entry positions it tries the blank before a dictionary or record; the opening sequence `{ "markgraf": {` commits to a blank, not a dictionary whose first value is a record. The outer object has only that member.
- Arrays contain only scalars, possibly of different types. Dictionary and chart keys are unique by decoded scalar type and value, not spelling or display text. A present `null` differs from absence. Records are nonempty; field names are unique unquoted identifiers. No nested collections beyond these productions. The parser rejects duplicate keys or fields and invalid chart heights. Validation requires all entries of a nonempty ordinary dictionary to be scalars or all to be records; scalar types and record field sets need not match. This rule applies to the result of each edit, not permanently to the dictionary's history.
- `bars` makes a chart rather than a table, including when empty. Heights must be finite nonnegative numbers on definition, edit and copy. A chart uses one scale from its first second to its last, based on the largest value it holds anywhere in the film; zero has no filled length. Keys and record columns use typed key and field-name order, not declaration order (numbers, strings, booleans, null, blanks for scalar keys).

**Ownership.** The node must already exist when the variable is defined. Within a document level, every appearance of that owner ID must have count 1, no image and a shape other than `bucket` or `file`, including appearances before definition or after deletion. Variables are local to the owner, distinct from slots, and cannot be redefined while present. Removing the owner discards its variables and annotations. On re-addition they start absent; the kind of each previously defined name (scalar, array, dictionary or chart) still cannot change. There is no standalone variable deletion or whole-collection reassignment. Relabeling does not change variables.

### Scalar and slot writes

    ~ <qualified> = <scalar>
    ~ <qualified> <label>

`=` updates an existing scalar variable; the scalar type may change. An existing variable of any kind takes precedence over a same-named slot. Only if the variable is absent does `=` instead store a typed scalar in a matching label slot, which must occur exactly once. This does not define a variable or impose variable-owner or font restrictions. The value is literal and remains readable by `copy`.

The label form updates the named slot on a live node, including all occurrences of a repeated name. The label delimiter may immediately follow the name. A label is required; the ordinary colon, quoted and pipe forms apply. This is text replacement, not a new template or typed assignment. It clears any stored scalar, even if the text looks identical. A whole-node relabel replaces the template and its slot contents. The parser selects typed operations by `=`, `[`, or the operation keywords below, not by whether a slot exists.

### Array edits and marks

    ~ <qualified>[<index>] = <scalar>
    ~ <qualified> swap <index> <index>
    ~ <qualified> shift
    ~ <qualified> push <scalar>
    ~ <qualified> pointer <id>: ( <index> | none )
    ~ <qualified> range: ( <interval> | none )
    ~ <qualified> blackboard
    ~ <qualified> circle: ( <index> | none )
    ~ <qualified> strike: ( <interval> | none )
    <interval> ::= <index>..<index>

Only cell assignment permits optional horizontal whitespace before the subscript. No whitespace inside a subscript or interval or before a marker colon; horizontal whitespace is required after that colon. All operations require an array. Let `n` be its current length.

- Cells are zero-based, `0 ≤ index < n`. Assignment replaces one cell. `swap` exchanges two distinct in-bounds indices, even if values are equal. Both leave marks at their indices.
- `push` appends one cell without moving marks. `shift` requires a nonempty array, removes the front cell and decrements all surviving indices. Pointers below 1 disappear; other pointers decrement. Circle and strikes on the removed cell disappear; others decrement. A selection ending at 0 disappears; otherwise decrement both ends, clipping the lower end to 0.
- Arrays start without pointers, selection or blackboard. A pointer name is local to its array. Assignment creates or moves it; multiple names may share a position. The inclusive bounds are `−1 ≤ index ≤ n`, including on empty arrays. The two outside positions are not cells. `none` removes only the named pointer.
- Intervals are inclusive and require `0 ≤ lower ≤ upper < n`. `range` replaces the single selection. `blackboard` switches to an unboxed row without the array name and preserves existing marks. `circle` replaces the single circled cell; `strike` adds the interval to the set of struck cells. Setting either mark enables blackboard implicitly. `none` clears the corresponding selection, circle or entire strike set independently, without enabling or disabling blackboard. There is no switch back. Clears of absent marks are valid. Marks do not change values.

### Dictionary and chart edits

    ~ <qualified> key <scalar> = <entry>
    ~ <qualified> key <scalar> field <id> = <scalar>
    - <qualified> key <scalar>

A key assignment inserts or replaces the entire entry, subject to the dictionary or chart rules. A field assignment requires an existing record at the key and inserts or replaces one field, preserving the others. Removal requires an existing key and removes the entire entry. There is no individual field deletion. Charts support key writes and removals, not record fields.

### Endpoints and copy

    <endpoint> ::= <qualified>
                 | <qualified>[<index>]
                 | <qualified> key <scalar> [ field <id> ]
                 | <id> slot <id>
    copy <endpoint> -> <endpoint> [ <label> ]

An unqualified-by-selector variable endpoint means a scalar variable only, never a slot or whole collection. A subscript must touch the name and select an existing array cell. `key` selects a dictionary or chart entry; `field` requires a key and a record. No subscript can combine with a key or field. A slot endpoint names one occurrence in the owner's label. Pointers, intervals, marks, text selectors, bare nodes and keys themselves are not copy endpoints.

Horizontal whitespace around `->` and before the optional single graph label is normally optional. A terminal key literal needs a boundary: whitespace before `->` or before a quoted or pipe label; a colon label may touch it. No copy attributes.

- Copy requires two different endpoints on live owners, which may be the same node. No edge is required. The source must exist, including the selected key and field. A slot source must hold a typed scalar from `=` or a prior copy; authored text is never parsed as data. Both source and destination slots must occur exactly once.
- Endpoints must agree on monospace versus proportional text. All variable endpoints are monospace. A slot is monospace when inside a backtick span, determined by the parity of unescaped backticks in preceding non-slot template text. Two proportional slots can match each other.
- The destination variable or slot must already exist. A scalar can replace a scalar variable, cell or slot, write a whole scalar entry, or add or replace a field of an existing record. A record can only be written as a whole ordinary dictionary entry. Key destinations may insert absent keys. All ordinary bounds, entry-kind and chart-value rules apply.
- The source is read before the write. Only the destination is assigned, on arrival; no source removal, topology change or attention change. Copy between whole entries with equal typed keys transfers the key label with the value; different keys transfer only the value. Equal-valued transfers still count. Copy must be a single sequential animated operation, never in a static snapshot or anywhere beneath `par`, even alone, inside a nested `seq` or mixed with movement.

### Attention

    attention clear
    attention <endpoint>
    attention <id> slot <id> text <id>
    attention <qualified> pointer <id>

Attention is initially absent. Each statement replaces the one persistent target or clears it. `clear` is a command only at the end of the statement; it can also be an owner ID. Attention must be the sole operation in its structural beat, including a static snapshot. Unlike copy, a singleton parallel structural beat is allowed.

The endpoint must exist as for a read, but a unique slot may contain text or a scalar, with no font restriction. `text` is slot-only: the final identifier must occur exactly once as a case-sensitive substring, counting overlapping matches, in the slot's text after inline color annotations are removed or in the scalar's display text. It is not a quoted string or a whole-word match. The pointer form requires a currently defined pointer on the array, including at a boundary. Parser detail: after an ordinary endpoint, horizontal whitespace starts the optional `text` clause and commits to it; without that clause the terminator must immediately follow the endpoint.

Attention tracks the address, not the value. Conversion rejects deleting the attended owner or removing an entry targeted directly or through a field. Scheduling revalidates the target in every resulting snapshot: a removed pointer, out-of-bounds cell, missing field or slot, or lost or ambiguous substring also invalidates persistent attention. A target must be cleared or changed before it would become invalid.

### Write conflicts

All edits are evaluated in source order, including within a structural parallel beat. Owners and variables can be added earlier in that beat. A variable operation, including a definition or `=` parsed as a variable write, cannot share a beat with deletion of its owner in either order. Across any transition, at most one node present both before and after may differ in its label template or variables; this compares final states, not statement counts. New nodes do not count.

In one animated parallel structural beat, including nested structural sequences, writes to the same address of the same owner and variable conflict, even if unchanged. Addresses are: definition; scalar value; each cell; all cells (`shift`); back (`push`); each typed key; each key/field pair; each pointer name; selection; blackboard; circle; the entire strike set. Set and clear share an address. Additional rules:

- A definition is distinct from subsequent edits. A swap writes both cells; only one swap per array is allowed, even on disjoint pairs. `shift` conflicts with every cell write or swap, not with `push` or markers. `push` conflicts with another `push`, not with individual cells.
- Whole-entry assignment and removal conflict with each other and with every field write at that key. Different fields of the same record are distinct. All strike operations conflict even for disjoint intervals. Implicit blackboard activation by a mark is not a separate blackboard write.
- Slot changes are label updates, not variable-address writes. Static snapshots reduce edits in source order even inside `par`; they allow repeated writes and swaps, with only the final state retained for display. Animated no-op variable assignments, clears and equal-value swaps remain operations.

## Mode-specific rules

Both `still` and `diagram sequence` mode headers retain the ordinary statement grammar but reject top-level `step` at parse time. Each nonempty run of bare statements becomes one implicit frame. Explicit `scene`, `still` and `title` blocks delimit runs; `inside` declarations do not. The header alone creates no frame. These rules apply separately to each parsed document.

### Standalone `still` and graph snapshots

A standalone `still` makes each implicit frame and each `scene` a still. Explicit `still` and `title` keep their kinds. Multiple snapshots are permitted and share graph state. The same snapshot rules apply to `still` and `title` blocks in animated graphs:

- Flatten all nested `seq` and `par` bodies in source order. Apply node, label, slot, edge and field operations to the previous state; take one snapshot and hold it. Repeated writes and swaps are permitted subject to ordinary state checks. Only the resulting state, not the intermediate edits, is presented.
- Movement, `into`, `out` and `copy` are invalid even as sole operations. `attention` (including `clear`) must be the only operation in its snapshot. A `still` may contain no operations; a `title` must contain at least one, not merely a name or empty groups. A title need not be named.
- The browser player displays standalone `still` at the end of its schedule. It also displays an animated graph statically if there are no structural transitions, nonempty flows or dives; holds and step markers alone do not enable playback. CLI `--still` selects the first still or title in timeline order unless given a frame name. The header itself does not select that export option.

### `diagram sequence`

At the root this mode builds one static sequence diagram instead of converting graph frames. Frame names and kinds have no effect; even `still` and `title` bodies may contain messages or be empty. Graph checks on topology, parallel movement, simultaneous edits, crowding and timeline validity do not apply. The sequence builder requires neither a participant nor a message.

- A node addition creates one participant in first-declaration order. Initial participants share the header row. After the first message each new participant occupies its own row. An omitted label defaults to the ID unless the parser supplied an empty label because both dimensions were present. Shapes and aliases are retained; `exposition` is a label without a participant outline. Containment has no layout effect; nested node additions create separate participants. A repeated ID neither replaces nor restarts a participant.
- Node deletion records the current row as the lifeline end without advancing the row or removing the ID. Unknown deletions have no effect. Repeated deletions replace the end row. Later messages and relabels can still reference the ID. `via` has no effect.
- Relabels and textual slot updates change the single final participant label, not a row of history. Template and slot validation applies. A relabel of an undeclared ID stores a template without creating a participant; an addition supplies its own template. A slot update requires a stored template and matching slot.
- Each `~>` or `<~` adds one message row in the indicated direction. Both participants must already be declared; no edge is required. Equal endpoints produce a self-call. Participant and message labels preserve line breaks and wrap; multiline messages remain one message.
- `seq` traverses its children in order. `par` also uses successive rows and shared state. With at least two messages across its descendants it draws a `par` fragment spanning their columns and the group's rows. A divider precedes each subsequent direct child once a previous child has emitted a message.
- Returns are inferred, not specified by arrow spelling. For each message, pop the activation stack back to its sender, or clear it and push the sender if absent. For a non-self message, a receiver still on the stack gives a dashed return and pops back to that receiver; otherwise the call is solid and pushes the receiver. A receiver just popped by this message can resume its bar. A frame containing messages marks its last occupied row; a message on a marked row clears the stack after processing. A trailing participant-creation row can thus prevent that reset.
- Image declarations and all variable operations are errors, including `=` assignments that could target label slots in graph mode. Edge additions, deletions and repoints, `copy`, `attention`, `into`, `out` and the contents of `inside` are parsed but ignored by the sequence builder. Node count, dimensions, node and token style attributes, role overrides, seed, minimum font size, stretching and graph format do not control sequence layout or drawing. Film fonts apply. Shared syntax and attribute checks still run.

A `diagram sequence` header inside a graph's `inside` document changes parsing and grouping there but does not invoke the sequence builder. The graph converter still processes that interior as graph frames, with implicit frames animated; the animated-only unused-topology check is skipped for this mode.

The canonical printer emits only frame bodies in both nonanimated modes. Re-parsing can therefore lose explicit frame boundaries, names and kinds. The comment-preserving formatter retains the original block delimiters.

## Graph checks after parsing

- **Timeline.** Graph source checking accepts a successfully converted root with no keyframes and skips timeline and layout checks in that case. Scheduling requires at least one keyframe at the root and in every converted interior, including unvisited ones. Keyframe and event references must resolve; event IDs must be unique within a flow and dependencies acyclic. Variable states and schemas must remain valid; replaying recorded edits or the copy from the preceding snapshot must reproduce the destination state. At every scheduled visibility boundary both endpoints of every visible edge must be visible.
- **Layout extent.** In addition to count limits, graph source checking bounds the rectangle around everything each keyframe shows at each level: node boxes with the arms of people and the copies of a stack, edge paths and edge labels, but no exposition. The maximum is 552 × 290 layout units for landscape and 290 × 552 for portrait. That is what fits a video shown 720 × 405 pixels large (portrait 405 × 720) with its smallest text, the edge labels, at 12 pixels. `markgraf --check` measures the film in its own fonts and picture sizes, so what it passes is shown whole. Editors and the browser estimate the text widths, which can be a few percent off. Neither depends on the size of the window. It also refuses a `min-font-size` below 12.

## Language sources

Grammar and canonical spelling: `Markgraf.Animation.SurfaceText` and `SurfacePrint`. State, grouping and validation: `Surface`, `Spec`, `Schedule`, `Content`, `Variables`. Text and presentation: `LabelTemplate`, `TextRun`, `Style`, `FilmFonts`. Alternate mode: `Markgraf.Sequence`. The source checker validates syntax, resolved state and layout; asset loading depends on the rendering host.
