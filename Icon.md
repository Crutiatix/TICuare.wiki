Icons can represent images defined as sprites.

Icon are defined in element by using attribute *icon*. It's attributes are *sprites* which define sprites for default, hover and held state and also *offset* which define local position. Next, known from TIC spr() API function: *key* (colorkey), *measure*(scale), *flip*, *rotate*. And lastly, sprite *extent* which corresponds to number of sprite tiles in x and y axis.

- #### Attribute of:
  - [element](Element)
- #### Attributes:
  - **sprites** = _[table]_ - Array of indexes of sprites in RAM
    - [1] = _[number]_ - number in range 0-511. **Default** sprite.
    - [2] = _[number]_ - number in range 0-511. **Hover** sprite.
    - [3] = _[number]_ - number in range 0-511. **Hold** sprite.
  - [**offset**](Offset)
  - **key** = _[number]_ (-1) - Colorkey. Number in range 0-15 defining a transparent color.
  - **measure** = _[number]_ (1) - size of sprite multipled by scale
  - **flip** = _[number]_ (0) - Flip sprite: **0** = none, **1** = horizontal, **2** = vertical, **3** = horizontal and vertical
  - **rotate** = _[number]_ (0) - Rotate sprite: **0** = 0°, **1** = 90°, **2** = 180°, **3** = 270°
  - **extent** = _[number]_ (1) - x\*y number of 8x8 sprites so value 2 means sprite 16x16.

#### Modifications:
  - v0.6.0
    - renamed scale to measure
    - renamed size to extent