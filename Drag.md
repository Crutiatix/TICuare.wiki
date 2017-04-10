A table containing attributes defining a behavior of the element when a mouse is holding it and moving.

- Attribute of:
  - [element](Element)
- Attributes:
  - **enabled** = _[bool]_ (false) - Enable dragging. 
  - **fixed** = _[table]_ ({x=false,y=false}) - define if should be dragging in a given axis fixed or not
    - **x** = _[bool]_ (false)
    - **y** = _[bool]_ (false)
  - **bounds** = _[table]_ (element position) - set dimensions of a line/box, in which is dragging allowed
    - **x** = _[table]_
      - [1] = _[number]_ (element.x) - minimal / from horizontal position
      - [2] = _[number]_ (element.x) - maximal / to horizontal position
    - **y** = _[table]_
      - [1] = _[number]_ (element.y) - minimal / from vertical position
      - [2] = _[number]_ (element.y) - maximal / to vertical position
    - **relative** = _[bool]_ (false) - if _true_ so bound's dimensions are translated acording to actual [anchored](Anchor) element position
