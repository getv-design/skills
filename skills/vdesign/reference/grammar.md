# The expression language

Expressions are stored as written and resolved when the document is read. They form a
one-way graph: a value may read other values, and nothing may read back. A cycle is
an error, not solved.

## What an expression can contain

|                       |                                                                |
| --------------------- | -------------------------------------------------------------- |
| `12`, `-4`, `1.5`     | a number                                                       |
| `50%`                 | a percentage of the containing box — see below                 |
| `$gap`                | a design token, its name without a hyphen (`$cardW`)           |
| `@poster.title.right` | another node's edge, by id                                     |
| `prev.bottom`         | a relative reference: `parent`, `prev`, `next`, `self`, `root` |
| `+ - * /`             | arithmetic, with the usual precedence                          |
| `( )`                 | grouping                                                       |
| unary `-`             | `(-$gap)`                                                      |

There are **no functions** — no `min`, `max`, `clamp`, `abs`. If you need one, the value is
a literal or the layout needs rethinking.

There are **no units** either: a value is a number, a percentage, or an expression —
`h=480`, not `h=480px`; `w=(100%)`, not `w=100vw`. Units appear only inside a quoted
gradient, which is CSS spelling.

A number is a CSS pixel, `size=` included, never a point. A layout from PowerPoint is already
in pixels (its 24 pt text is `size=32`), so match its numbers rather than its point sizes, and
turn a size a brand gives in points into pixels (× 4/3) before writing it.

## Edges

Any reference names an edge of the box it points at:

| edge        | is                      |
| ----------- | ----------------------- |
| `x`, `left` | the left edge           |
| `y`, `top`  | the top edge            |
| `w`, `h`    | width, height           |
| `right`     | `x + w`                 |
| `bottom`    | `y + h`                 |
| `cx`, `cy`  | the centre on each axis |

```text
x=(@logo.right + $gap)          beside the logo
y=(@poster.title.bottom + 12)     under the headline
x=(parent.cx - self.w / 2)      centred horizontally
```

## Percentages

A bare percentage measures against the **containing box** — the nearest enclosing frame, or
the canvas when it has a size — on the axis the property lives on:

- `x` and `w` measure against the parent's width
- `y` and `h` measure against the parent's height
- anywhere else — `opacity=(50%)` — it is simply `0.5`

```text
w=(100% - $gap * 2)             full width inside a gutter
w=((100% - $gap * 4) / 3)       one of three columns with gaps between
```

Inside a group, a percentage measures the frame around the group. One on a frame, or on
anything directly on an unsized canvas, has no box and is `percent-without-parent`.

## Relative references

`parent`, `prev`, `next`, `self` and `root` need no `@` and take an edge the same way.

```text
y=(prev.y)                      line up with the previous sibling
y=(prev.bottom + $gap)          stack under it
w=(parent.w / 2)                half the container
```

`prev` and `next` are siblings **in layout order**, which sees through groups (a group
carries no geometry). A frame does carry geometry, so `parent` inside one is the frame.

Every reference is read in the coordinates of the node that wrote it. Inside a frame,
`parent.left` and `parent.top` are `0`, `parent.cx` is half the frame's width, and
`parent.right` is its width. A reference to a node
in another frame means the same point on the page, carried into this frame's coordinates.

## Which properties accept an expression

Every number a node takes, where its type takes it: `x`, `y`, `w`, `h` (a connector's `x1`,
`y1`, `x2`, `y2`), `rotation`, `strokeWidth`, `radius` and each corner, `opacity`, `blur`,
`backdrop`, and a text's `size`, `weight`, `lineHeight` and `letterSpacing`. A video's
`start`, `end` and `poster` are literals.

`fill`, `stroke`, `background` and `font` are **names, not numbers**. They take a token name
or a literal value; an expression there is reported as `expression-not-supported`. A vector's
`d` also takes a token name (`d=arrow`) or a literal path, but it is a string: `d=$arrow` or an
expression is refused when the line is read, as `invalid-value`.

Marks inside a text run — `weight=700` on one span — are always literals: a run has no
address for an expression to resolve against.

## Writing values

| you mean                          | you write             |
| --------------------------------- | --------------------- |
| the number 24                     | `x=24`                |
| the token `gap`                   | `x=$gap`              |
| an expression                     | `x=(@a.right + $gap)` |
| the string `accent`               | `fill=accent`         |
| a string with a space             | `name="Hero heading"` |
| a string starting with `$` or `(` | `fill="$literal"`     |
| true                              | `italic`              |
| false                             | omit it               |

Quoting follows JSON: `\"` and `\n` work.

## Tokens

```vd
$gap = 24
$accent = #808080
$display = 34
$label = "Section heading"
```

A bare numeric token is a number; quote it to keep it a string. A token may not hold an
expression — it is a value, not a formula.

**Derived tokens.** A deck from PowerPoint keeps each tint of a theme colour as a token of
its own, and a `derive` line after the tokens says what it was made from:

```vd
$accent1 = #808080
$accent1-lighter-40 = #b3b3b3
derive accent1-lighter-40 accent1 lumMod=60000 lumOff=40000
```

Use the token by name (`fill=accent1-lighter-40`), never its hex. While its `derive` line
is there, the token is drawn from its base as the base is now: `set $accent1 = …` recolours
every tint made from it, and PowerPoint export writes "Accent 1, Lighter 40%" back. The
colour written on the token line is only what an older reader draws. `set` the derived
token itself and its `derive` line goes, so it keeps the colour you gave it. Keep the
`derive` lines when you write the whole document again, and do not write new ones: a tint
you need is a token or a hex of your own.

## Paint: colours, gradients, layers

`fill`, `stroke`, a frame's `background` and a run's `fill` take a **paint**: a colour, a
token naming one, or a gradient in CSS spelling. Quote a gradient — it has spaces.

```vd
$accent = #808080
$glow = "linear-gradient(135deg, accent, #1a1a1a 60%, transparent)"

rect band x=0 y=0 w=(100%) h=480 fill=glow
ellipse poster.orb x=600 y=40 w=240 h=240 fill="radial-gradient(circle at 30% 30%, #fff, accent)"
text poster.title x=64 y=120 w=560 h=64 size=48 weight=700 fill="linear-gradient(90deg, #1a1a1a, #808080)"
  "Ship faster"
```

- `linear-gradient(<angle>, <stops>)` — the angle in `deg` (0 points up, 90 right) or
  `to right`, `to bottom left`…; omitted, it runs top to bottom.
- `radial-gradient([circle|ellipse] [at X% Y%], <stops>)` — centred where asked, reaching
  the farthest corner.
- A stop is a colour or a token name, with an optional `%`. `transparent` fades the
  neighbouring colour out, as in CSS.
- A gradient spans the node's box; on a text node's own `fill` it sweeps the whole box, and on a
  run's `fill` it sweeps that run, over every line the run wraps onto.
- Not supported: `conic-gradient`, `repeating-*`, sizes such as `closest-side`, and a token
  holding a gradient used as a stop of another gradient.
- **Layers.** A shape's `fill` and a frame's or canvas's `background` take a list, first on top, as a
  CSS background: `fill="linear-gradient(#0000, #000C), image(hero), #fff"`. A token may
  hold the whole list. `stroke` and a run's `fill` take one paint.
- `image(<asset>, cover|contain|fill)` is a picture layer, fitted as `image`'s `fit` is
  (default `cover`), cut by the corners and outline. One naming no asset is the warning
  `fill-asset-missing`; the other layers still draw.

## Fonts

```vd
font display = Inter
  fallback "system-ui, -apple-system, sans-serif"
  face fonts/Inter-Regular.woff2 weight=400
  face fonts/Inter-Bold.woff2 weight=700 style=italic
```

`font=display` on a node or a run names the entry. A name with no entry passes straight
through as a CSS font stack, so `font="Arial, sans-serif"` works with no registry at all.

`fallback` is what draws while a face loads, or if it never does. It is one quoted string
holding the whole list, with the commas inside the one pair of quotes and no quotes
around a family: `fallback "Segoe UI, Helvetica Neue, Arial, sans-serif"`.

Each `face` is one font file, with the `weight` (a number) and `style` (`normal` or
`italic`) it draws.

A face can instead be an asset, its file in the document like a picture's:
`face asset=inter-600 weight=600`, with `asset inter-600 = font/woff2 …` from
`vd_add_asset`. Only a font whose licence lets it travel can be added; the asset line's
`license=` says which (`OFL`, `Apache-2.0`, `UFL`, `MIT`). Any other font is named by family,
with a `fallback`, and no face.

## Assets

```vd
asset logo = image/png hash=sha256-9f2c4e8a… bytes=24567
asset hero = image/jpeg hash=sha256-1a77b0c3… bytes=412330 credit="Jane Doe / Unsplash" source="https://unsplash.com/photos/abc" license=Unsplash
```

One asset, one line, with its provenance. `hash` and `bytes` are required: they
name the picture's bytes further down the file.
`credit`, `source` and `license` are optional in the grammar but **not optional
for an image you found** — the bytes end up inside a file someone re-shares.

A `.vd` file is a **text head and a payload tail**, separated by a line reading
`--- payload base64 ---`. Everything above it is the design, and is all you ever
read or write. Everything below it is one line per asset: its hash, a space, and
its bytes as base64. You never write that half, and tools do not show it to you.
The registry's `bytes` and media type tell a reader what a document needs, and
how large, before any bytes arrive.
