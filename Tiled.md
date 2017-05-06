Defines sprites which are used for element's tiled background.

- #### Attribute of:
  - [element](Element)
- #### Attributes:
  - **sprites** = _table_ - table of 3 sprites indexes for default, hover and hold state
  - **key** = _[number]_ (-1) - Colorkey. Number in range 0-15 defining a transparent color.
  - **scale** = _[number]_ (1) - size of sprite multipled by scale
  - **flip** = _[number]_ (0) - Flip sprite: **0** = none, **1** = horizontal, **2** = vertical, **3** = horizontal and vertical
  - **rotate** = _[number]_ (0) - Rotate sprite: **0** = 0°, **1** = 90°, **2** = 180°, **3** = 270°
  - **w** = _[number]_ (1) - number of 8*8 sprites in horizontal
  - **h** = _[number]_ (1) - number of 8*8 sprites in vertical

- #### Modifications:
  - v0.8.0
    - added in this version