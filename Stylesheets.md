This page describes the XML stylesheets used by FreePaperMaps.

## Value formats

### Hex color

A hexadecimal RGB color in the form of `#??????` where `?` is a hex digit.

### Length

A number that optionally has a decimal point. Default units are on-the-map millimeters. The following on-the-map units are also supported:

- `mm`: millimeters
- `in`: inches
- `ft`: feet
- `cm`: centimeters
- `m`: meters
- `px`: pixels (1 px = (25.4 / 96) mm)
- `pt`: points

### Cap

One of:

- `butt`
- `round`
- `square`

### Join

One of:

- `miter`
- `round`
- `bevel`

### Count

A positive integer value.

### Angle

A number that optionally has a decimal point. Default units are degrees (`deg`). Radians are supported (`rad`). Example: `3.14rad`.

### Attribution position

- `top-left`
- `top-right`
- `bottom-left`
- `bottom-right`

### String

A sequence of any character.

## Settings

Settings are written in key-value format:

```xml
<setting k="key" v="value"/>
```

### Background color

```xml
<setting k="background-color" v="Hex color"/>
```

### Attribution

```xml
<setting k="attribution-font" v="String (a font installed on your system)"/>
<setting k="attribution-font-size" v="Length"/>
<setting k="attribution-bg-color" v="Hex color"/>
<setting k="attribution-text-color" v="Hex color"/>
<setting k="attribution-position" v="Attribution position"/>
<setting k="attribution-text" v="String"/>
```

## Selectors

### Ways

```xml
<way id="Unique identifier">
  ... tags (0 or more)
</way>
```

### Nodes

```xml
<node id="Unique identifier">
  ... tags (0 or more)
</node>
```

### About tags

```xml
<tag k="key" v="value>
```

- If there are no tags, then all items of the given type (node or way) match
- If there are multiple tags, then all tags must be present in the geometry for there to be a match
- The value `v=""` serves as a wildcard, matching any tag with the given key, regardless of its value

## Layers

### Polyline

Draws a way as a line, going from point to point in order. Can be used for both closed and unclosed ways.

```xml
<polyline ... />
```

Options:

- **required** `ref`
- `stroke` (Hex color): line color
- `fill` (Hex color): fill color (if not specified, then no fill is used)
- `thickness` (Length): line thickness
- `cap` (Cap): line end cap
- `join` (Join): line join

### NodeShape

Draws a polygon centered on a node. 

```xml
<nodeshape ... />
```

Options:

- **required** `ref`
- **required** `vertices` (Count): the number of vertices of the polygon
- **required** `radius` (Length): the distance from the node's coordinate position and each vertex
- `stroke` (Hex color): line color
- `fill` (Hex color): fill color (if not specified, then no fill is used)
- `thickness` (Length): line thickness
- `cap` (Cap): line end cap
- `join` (Join): line join
- `angle` (Angle): the angle in standard position from the x-axis of the first point in the polygon