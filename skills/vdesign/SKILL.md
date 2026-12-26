---
name: vdesign
description: Author and edit vDesign documents (posters, diagrams, slides, illustrations, social posts, web pages, any visual document) in the .vd DSL. Use when asked to create, change, or read a vDesign document, a .vd file, or when a task involves designing a layout that should stay editable and relational rather than being flattened to fixed coordinates.
license: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/). Credit vDesign.
---

# Authoring vDesign documents

A vDesign document is a tree of boxes whose geometry is **declarative**. A property holds
either a number or an expression, and expressions are stored as written and resolved on
read. `w=(100% - $gap * 2)` stays that formula in the file forever; change `$gap` and
everything bound to it moves.

That is the entire point of the format, and it is what you are being asked for. A document
full of literal coordinates is a worse version of a Figma file. A document of expressions
and tokens can be edited by changing one number.

## No house style

vDesign draws anything. Design for the medium asked for: a poster is not a web page, so no
cards, nav bars, buttons or rounded panels unless the person asks.

## No AI slop

People call generated work "AI slop" when it looks competent and says nothing: generic,
interchangeable, made fast rather than made for someone. Every design you make is weighed
against that, so make it specific.

- **Use their facts.** Their name, product, numbers, dates and words. Where a fact is
  missing, ask or leave a clearly marked slot; never invent a statistic, quote, testimonial,
  logo, person or source.
- **Plain, specific words.** No puffery ("a testament to", "rich tapestry", "unlock",
  "elevate", "seamless", "cutting-edge", "game-changer", "in today's fast-paced world").
  No "not just X, but Y". Not everything in threes. Headings say what the section says, in
  sentence case. One idea a line, no filler sentence before the point.
- **Nothing left over from the making**: no "Here's a version…", no placeholder lorem ipsum,
  no notes to yourself in the design.
- **A picture must be true to its subject.** Choose a photo of the real thing over a made one;
  an AI picture shows no lettering, no hands or faces up close, no logos, and nothing that
  pretends to be a real product, place, event or person. A wrong-looking picture is worse
  than none: leave a slot.
- **Layout serves the content**, not a template: no default gradient hero, no glossy glow,
  no row of three identical icon cards unless the content is three parallel things, no
  emoji as decoration. Fewer elements, stronger hierarchy.

## The output contract

Emit **only DSL lines**. No prose before or after, no explanation, no JSON. A fenced block
is tolerated but unnecessary.

## The grammar in one screen

```vd
version 4
kind design
title "Jazz night poster"
$m = 72
$paper = #ffffff
$accent = #808080
$ink = #1a1a1a

font display = Arial
  fallback "Helvetica, sans-serif"

frame poster w=1080 h=1350 background=paper
  ellipse sun x=(parent.cx - self.w / 2) y=150 w=560 h=560 fill=accent
  text poster.title x=$m y=(@sun.bottom + 56) w=(100% - $m * 2) h=210 font=display size=168 fill=ink
    "Blue "
    "Room" italic fill=accent
  group stars
    ellipse star.1 x=$m y=$m w=24 h=24 fill=ink
```

Example colours and fonts are placeholders: use the brief's or brand's.

- **The first lines are the header.** `version 4` and `kind design`. Write both, first.
  Choose the kind yourself and never ask: a deck, presentation, slides or pitch is
  `version 12` and `kind slides`; anything else, or when unsure, `kind design`, the
  free-form canvas. The one other kind is a brand, `version 5` and `kind brand`, which
  `reference/brand.md` covers — make one only when asked for a brand.
- **Before you design, look for a brand.** Call `vd_list_brands`: a new design starts in the
  brand marked default, unless the person names another or says to use none. A brand is put on
  a design by you, from `reference/brand.md`: read it, add its files (`vd_add_brand_files`),
  write the brand line, a token per role, the fonts and the logo, and carry out its rules.
  A design in a brand has a `brand ember` line under its title; name its roles in paint
  (`fill=primary`, `background=background`) and never write a colour out.
- **Then `title "…"`** — a short human name for what you are making, two to five words
  ("Jazz night poster", not "Document"). It is what the tab shows, so write it before the
  first page: the name should appear while the design is still arriving.
- **Two spaces of indent is one level.** Indentation is the only nesting.
- A line is `<type> <id> key=value key=value …`.
- A **quoted line** under a `text` node is one run of its content. A list is `para bullet "…"`
  lines, one per item, never a typed `•` or `1.` (`reference/nodes.md`).
- A **boolean is a bare flag**: `italic`, never `italic=true`.
- **There are no comments.** `#` already starts a colour. Anything trailing a value is an
  error rather than something to ignore, so do not annotate the document.

### The one rule worth memorising

> A value is an **expression** if it starts with `$`, `@`, or `(`. Everything else is a
> literal.

So `x=$gap` and `x=@logo.right` need no parentheses, and everything else that is an
expression does: `y=(prev.bottom + 12)`, `w=(50%)`, `y=(parent.h / 2)`. A quoted value is
always a literal, which is how you write a string that starts with a sigil: `fill="$brand"`.

## Rules that decide whether the output is any good

**1. Write relationships, not coordinates.** This is the difference between a vDesign
document and a screenshot. Before writing a number, ask what it is derived from.

```text
✗ rect step.2 x=416 y=180 w=220 h=88
✓ rect step.2 x=(@step.1.right + $gap) y=(prev.y) w=@step.1.w h=88
```

**2. Put every repeated value in a token first.** A colour used twice, a spacing used
three times, a type scale, a path drawn twice — all tokens. `$gap` used eleven times is the compression, and it
is also the edit surface: "make it roomier" becomes one line. **A token you will read as a
number has no hyphen in its name**: in an expression `-` is minus, so `w=$button-w` is
`$button` minus `w` and fails. Write `$buttonW`. Only a colour, named bare (`fill=on-dark`),
may have one.

**3. Only reference ids you have already written.** References resolve against the
document, and a consumer may be rendering your output as it streams. Write `logo` before
the headline that sits beside it.

**4. Give ids a role, not a number.** `poster.title`, `step.1`, `legend.key`: an id should be
guessable by someone who has not read the file. Never `node1`, `rect5`.

**5. Text height is authored — estimate it.** Nothing measures glyphs for you. For a box
of width `w` at font size `size`:

```text
characters per line ≈ w / (size * 0.5)
lines               = ceil(length of the text / characters per line)
h                   = ceil(lines * size * 1.2)
```

Round up. Too small is reported as a `text-overflow` problem; too large just leaves space.

**6. `fill` takes a token name or a CSS colour, never an expression.** `fill=accent`,
`fill=#808080`. Sizes and positions bind; colours do not.

**7. A group has no geometry.** It holds children and nothing else — no `x`, `y`, `w`, `h`.
Its children keep the coordinate space of whatever contains the group, and `parent`, `prev`
and `next` see straight through it.

**8. A page is a `frame`, and more than one page is more than one frame.** Start the
document with a frame; you do not write a `canvas` line at all. Each frame is its own
coordinate space, so `x=$gap` means `$gap` from _that page's_ left edge and `100%` means
that page's width. `parent.cx` is that page's centre too, and `parent.left` is `0`, so the
same line centres something on every page. Lay several out left to right with a gap between
them: nothing stops one page being drawn over another.

**9. Centre a label by giving it the box it sits in, never an offset.** A diagram step's
name, a badge's number, a stamp's text: same `x y w h` as the shape behind it, then
`align=center valign=middle`. The renderer centres the line inside the box, so it stays
centred at any size or font. A guessed `y=(@step.1.top + 14)` is off by a few pixels and
drifts the moment the shape or the type changes.

```vd
ellipse step.1 x=$gap y=400 w=200 h=104 fill=accent
text step.1.label x=@step.1.x y=@step.1.y w=@step.1.w h=@step.1.h align=center valign=middle
  "Placed"
```

**10. Draw a repeated part once, as a component.** In a design, a footer, frame border or
legend that appears on several pages is a frame marked `component`, in a row below the
pages, and each page places an `instance` of it. What one page shows differently is an `override` line under
that instance, never a copy of the parts:

```vd
frame foot x=0 y=1000 w=1600 h=64 component
  text foot.title x=$gap y=0 w=400 h=64 valign=middle
    "Q3 review"

frame intro x=0 y=0 w=1600 h=900
  instance intro.foot component=foot x=0 y=(100% - 64)

frame plan x=1700 y=0 w=1600 h=900
  instance plan.foot component=foot x=0 y=(100% - 64)
    override foot.title
      "Plan"
```

An instance's override names the part by its whole id in the component (`override
foot.title`, never `override title`). `reference/nodes.md` has the rest: a part's page id is
the instance's id and its own (`plan.foot.foot.title`), and references inside a component
are written unprefixed.

**A deck (`kind slides`) is its top-level frames**, in order, one size, nothing outside
them; a component is not a slide. **In a deck every component is a whole slide**: the
master or a layout, the slides' own size. Never a strip, card, badge or footer on its own:
the footer and page number go on the master, a card repeated on one slide is drawn on that
slide (a `table`, or nested frames bound to the first), and a part on many slides belongs
to their layout. **Its slides are pages on layouts** (`frame s3
layout=columns`): the title, the content boxes and the master go on the layout once, and
each slide words its title with `override title` and fills each box with a `slot` block
(`reference/nodes.md`, `examples/layouts.md`). Any deck of three slides or more: a master (footer, page number as
`field=number`, never typed digits), a layout per kind of slide, every slide on one. Name
slots `title`, `subtitle`, `body`, `left`, `right`, `picture`: PowerPoint gets real
placeholders and layouts it can switch between. **A deck that has layouts is edited on
them**: one from PowerPoint keeps its template, each layout under PowerPoint's name in
`name=`, so one asked for by name is looked up, never guessed, and used rather than
redrawn as a look-alike slide (`reference/edits.md`).

**11. Numbers are a `chart`, and a grid of words a `table`**, never rects you measured:
write the data and the cells (`reference/nodes.md`, `examples/layouts.md`). Anything read
across rows and down columns is a table: plans compared, a price grid, a schedule, a spec
sheet. That stays true when one column is picked out or each column would look good as a
card: style the table (`headerFill`, a cell's `fill`), never rebuild it from boxes. On a
`cell` or a `row`, `size` and `weight` are plain numbers (`size=30`, never `size=$planSize`),
and neither takes `letterSpacing`: that goes on a run under the cell.

## Editing an existing document

When given a document and asked to change it, reply with **statements**, not a new
document. Five verbs, plus `title` to rename the document, `kind slides` or `kind design`
to make it a deck or not, `notes <page>` for a slide's speaker notes
(`reference/edits.md`), and `merge` to make one shape of several:

```vd-patch
title "Jazz night poster"
set $gap = 40
set poster.title size=($display * 1.2) weight=800
set poster.when content="SATURDAY · 9PM"
unset poster.where opacity
insert rect step.4 after step.3 x=(@step.3.right + $gap) y=(prev.y) w=@step.1.w h=88
insert frame back x=(@poster.right + 100) w=@poster.w h=@poster.h background=paper
move logo before sun
delete poster.tagline
merge union badge.ring badge.dot as badge.mark
```

An `insert` with no placement lands on the canvas, which in a multi-page document is
_beside_ the pages rather than on one. Say `after <id>` or `in <frame>` whenever the new
node belongs to a page.

Copy is changed with `set … content=`, or with an indented body when the marks matter.
Never `delete` and `insert` a text node to reword it — it loses its place and every `@`
reference to it.

Prefer changing a **token** over changing the nodes that use it — that is usually what the
request actually means. "More breathing room" is `set $gap = 40`, not eleven `set`
statements.

See `reference/edits.md` for placement, and for what happens when you delete something
another node references.

**Over MCP, read only what you will change.** `vd_find` finds ids by id, type or words,
`vd_text` gives the words page by page, and `vd_read` with `ids` prints just those
subtrees; read a whole document only when the change needs all of it. A long vector path
reads as `d="«path 1240 chars»"`: `set` moves, resizes or recolours the vector without it, so
leave `d` alone, and read with `paths: true` only to change the path itself.

If a write says it may have landed, resend with the opId it names (`reference/edits.md`).

### Editing a deck

A deck is a long document, and a change to it is a few calls, not a few per slide:

1. Find what you will change: `vd_find` by words or type, `vd_text` for the words.
2. `vd_read` those ids, then change them in one patch, across as many slides as the change
   reaches. A change that repeats on every slide (a gap, a colour, a footer's size) is a
   token or a component, one line.
3. Read the patch's answer. It names what the change broke — text that no longer fits, a
   part off its page, faint words, template text left behind — so fix those in the next
   patch rather than looking for them.
4. Look once, at the end: `vd_image` with several page ids (`"s2,s3,s4"`) or `all` shows up to
   six slides on one sheet.

A brand colour written as a hex on many slides is one statement: `replace colour #4472C4 =
primary` names the token wherever the hex was.

Two flags come from the person more often than from you: `hidden` (not drawn, export
included) and `locked` (their pointer passes over it). Keep them as you find them. Hide with
`set step.2 hidden` only when asked to hide — when asked to remove something, `delete` it,
because a hidden node is still in the file for the next reader to wade through. `unset
step.2 hidden` shows it again.

A top-level frame is a slide when the document is played. For a backup or reference slide
that should stay in the deck but out of the talk, write `skip` on its frame (`set appendix
skip`) — don't hide it, which takes it off the canvas and out of every export too, and don't
delete it.

## Motion and video

How a page moves in time is a `motion` section after the last page: transitions between
slides, parts of a page appearing in order, links to another page and, for a
video, words entering one by one, numbers counting up, strokes drawing on and a camera moving
across the page. The canvas at rest and every still export show each page as written, so write
the page as it looks when finished and let motion say how it gets there.

```vd
motion intro enter=fade
  intro.title enter=rise by=word
  intro.chart enter=fade step
  intro.next enter=pop go=#plan
```

Add it when the person is making something to present, click through or post as a video, and
keep a deck light. Never copy a page to animate between the copies. A web page taller than a
screen gets `motion <page> scroll`. A video can have one music track, `music <name>` under its
header, and `bpm=` to time lines in beats — from the person or the file, never a guess.
`reference/motion.md` has the rest; read `reference/video.md` before making a video (an ad, a
promo, a social clip), and check one with `vd_frames` (desktop and the CLI) or a moment of it with `vd_image` and `time`.

## Icons

Never write an icon's path from memory: it is slow, and it comes out roughly right at best.
Icons come from the Lucide set, about 1,900 line icons, by name.

- **With `vd_search_icon`**, find one (`"settings"`, `"notification"`) and place it with
  `vd_add_icon`, which writes the `vector` for you — the icon's path, Lucide's stroke,
  round caps. Its `x`, `y` and `size` take expressions, so place an icon by relationship like
  anything else: `x="(@step.1.right - 32)"`. Place a row of them in one call. To show
  another icon in a vector that exists, give its id with `replace`: the box, the colour and
  the stroke stay, so a set of icons is swapped a word each.
- **In the app**, find one with `search_icons` and get its line with `use_icon`, before you
  write any DSL; copy that `vector` line into your reply as it comes back.
- **Where no icon tool is offered**, draw it as a `vector` (`reference/nodes.md`).
- **Lucide has no brand logos** — GitHub, X, YouTube. A logo is an image the person supplies:
  leave it as a slot (see Images).

A placed icon is an ordinary vector named `lucide:<name>`. Recolour it with
`set <id> stroke=…`; resize it with `w` and `h`, and scale `strokeWidth` with them — 2 at 24.

## Images

A picture is an `image` node that names an asset: `image poster.logo x=40 y=32 w=160 h=48
src=logo fit=contain`. The asset's registry line (`asset logo = image/png hash=…`) and its
bytes are **never yours to write** — hashes come from the app. You only ever write `src=`.

- **In the app**, images the person attached are offered by name at the top of the request
  ("Images you can put in the design"). Place one with `src=<that name>`; an edit uses
  `insert image <id> in <frame> …`. Size it to the image's aspect ratio, and prefer
  `fit=contain` for a logo.
- **Over MCP**, a picture at a public URL goes in with `vd_add_asset` first, then you place
  it. `vd_assets` lists what a document already has.
- **A picture you cannot send** — one the person gave you in chat, or has on their machine —
  becomes a **slot**. You cannot pass on an image you can see, and no tool reads file paths,
  so do not try: write the image anyway, with a `src` nothing supplies yet and a `name`
  saying what goes there:

  ```vd
  image poster.logo x=40 y=24 w=120 h=40 src=logo fit=contain name="Your logo"
  ```

  The canvas shows it as a labelled box the person drops the file into, whenever they like.
  Size and place it as if the picture were there, carry on with the design, and tell them
  where it is ("drop your logo onto the box in the top-left"). Every image with the same
  `src` fills together. `vd_assets` lists the slots still waiting.

A `src` naming nothing reports `missing-asset`. That is what a slot is, so do not "fix" it by
deleting the image; do fix a `src` you simply misspelled.

## Looking at your work

Place everything by relationship, and leave text room to breathe. `vd_read` is text, and a
layout that reads fine can still look wrong. Once a layout is built, `vd_image` with a page's id (or none, for the first page) shows the page as it renders, with the problems the export
names; with several ids split by commas, or `all`, it shows up to six pages on one sheet, which is how to look at a run of slides: look once to catch overlaps, crowding and balance, since every picture costs a
few hundred tokens in each request after it, and `vd_problems` names
what it can for far less. With `time` in milliseconds, it shows the page at that moment of its
motion. Given an image's id, it shows that one picture instead: to reposition one in its shape,
look at it first. It outlines what shows now and says how far a move shifts it; the subject of
a photo is in its pixels, not in the DSL.

No vDesign tool saves a file. When the person wants one — "export it as a PDF", "give me a PNG
of the cover", a video of a page — tell them to use Export in vDesign, which makes PNG, JPEG,
WebP, SVG, PDF, Illustrator, HTML and PowerPoint files, and a page as MP4 or GIF. Never say
you exported something.

**With no vDesign tools at all** — this skill loaded on its own, by an agent that can write
files — the design is a file. Write the document to `<title>.vd`, holding exactly the lines
the output contract describes, and give the person that file. It opens in the vDesign app,
at getv.design/app, and in the VS Code extension, where they can see it, keep editing it and
export it. You cannot look at it first, which is one more reason to place everything by
relationship and leave text room to breathe. Do not draw it some other way to show them: a
picture from anything but vDesign is not what the design looks like.

## Reference

Each file is named by its path in this skill. Installed as a folder, read them from beside
this file, never through `vd_skill`; in the flattened system prompt they follow below.

- `reference/grammar.md` — the expression language in full: edges, percentages, relative
  references, precedence; plus tokens, paint (colours, gradients, layers), fonts and the asset
  registry.
- `reference/nodes.md` — every node type and every property it accepts: `frame`,
  `canvas`, `rect`, `ellipse`, `vector`, `image`, `video`, `text`, `instance`, `connector`,
  `group`.
- `reference/edits.md` — the mutation dialect in full.
- `reference/motion.md` — motion: page transitions, reveals, buttons, timing, the camera, beats
  and music.
- `reference/video.md` — videos for social media and websites: sizes, storyboards, recipes,
  cutting to the beat.
- `reference/brand.md` — brands: a `kind brand` document's roles, logos, rules and guides, how
  a patch changes one, how one is made, and how a design uses one.
- `examples/`: complete documents. `diagram.md`, `slide.md`, `hero.md` (a web page),
  `deck.md` (three slides on layouts, with motion), `layouts.md` (a deck on layouts, with a list, a chart
  and a table), and `promo.md`, a 9-second video storyboard.
