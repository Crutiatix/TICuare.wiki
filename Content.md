Table containing attributes defining a attributes of content drawn inside of element.

- Attribute of:
  - [**element**](Element)
- Attributes:
  - **w** = _[number]_ (element.w) - virtual width of content. Important when scrolling.
  - **h** = _[number]_ (element.h) - virtual width of content. Important when scrolling.
  - **wrap** = _[bool]_ (false) - if true then clip content by borders of element
  - **scroll** = _[table]_ ({x=0,y=0})- define initial scroll of content
    - **x** = _[number]_ (0) - Number 0 - 1 defining content scroll. 0 is at left, 1 at right.
    - **y** = _[number]_ (0) - Number 0 - 1 defining content scroll. 0 is at top, 1 at bottom.