Table containing attributes defining appearance of element's text.

- Attribute of:
  - [element](Element)
- Attributes:
  - **print** = _[string]_ - can be multiline
  - **font** = _[bool]_ (false) - if _true_ use font() instead print()
  - **gap** = _[number]_ (5) - width of a space character. Has a effect if _font_ is _true_.
  - **height** = _[number]_ (font and 8 or 6) - line height. It affects space between lines.
  - **key** = _[table]_ ({colors,-1}) - which colors to change, colorkey - a color which will be transparent/removed. Has a effect if _font_ is _true_.
  - **fixed** = _[bool]_ (false) - Define if a characters should have fixed width. Has a effect if _font_ is _false_.
  - **scale** = _[number]_ (1) - Scale of text
  - [**align**](Align) = _[table]_ - Table containg keys x and y defining horizontal and vertical align
  - [**colors**](Colors) = _[table]_ - if font is true, can contain tables of colors
  - [**shadow**](Shadow) = _[table]_
  - [**offset**](Offset) = _[table]_ 

#### Modifications:
  - v0.7.0
    - key became table
    - colors can contain tables of colors if font is used
  - v0.6.0
    - removed center
    - added align
    - renamed space to gap
    - renamed spacing to height
    - renamed display to print