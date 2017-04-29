Sometimes you'll want to create greater number of similar elements. For this purpose TICuare uses a style system. This allows you to apply general **style**s to new elements, removing the need to write unnecessary attributes on each *ticuare.element()*.
Element-specific attributes will not be overwritten by styles.

- #### Attributes:
  - same as in [element](Element)
- #### Methods:
  - ##### **ticuare.Style**
    - define new style
    - arguments:
      - _[table]_ = table containing attributes
    - return:
      - _[object]_ = self element
  - ##### **element:style**
    - apply specified style on element
    - arguments:
      - _[object]_ = style
    - return:
      - _[object]_ = self element

Modifications:
  - v0.7.0
    - renamed *newStyle* to *Style*