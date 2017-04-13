creating:
`ticuare.element({})` or `ticuare.newElement({})`

- #### Attributes:
  - **x** = _[number]_ - x position
  - **y** = _[number]_ - y position
  - **w** = _[number]_ - width
  - **h** = _[number]_ - height
  - [**align**](Align) = _[table]_ - table containing keys _x_ and _y_ defining align. Options: 0,1,2.
  - [**colors**](Colors) = _[table]_ - array of 3 colors defined as numbers in range 0-15
  - [**border**](Border) = _[table]_ - table containing attributes of element's border
  - [**shadow**](Shadow) = _[table]_ - table containing attributes of element's shadow
  - [**text**](Text) = _[table]_ - table containing attributes of element's text
  - [**icon**](Icon) = _[table]_ - table containing attributes of element's icon
  - [**offset**](Offset) = _[table]_ - table containing keys _x_ and _y_ defining offset of element
  - [**drag**](Drag) = _[table]_ - table containing attributes defining draging of element
  - [**content**](Content) = _[table]_ - table containing attributes defining content of element
  - [_mouse events_](Callback) = _[function]_ - functions called on specific mouse event
- #### Methods:
  - [**:style()**](Style#elementstyle) = apply specified style on element
  - [**:group()**](Group) = add element to specified group
  - [**:anchor()**](Anchor) = anchor element to another element
  - [**:setContent()**](Content#elementsetcontent)
  - [**:setContentDimensions()**](Content#elementsetcontentdimensions)
  - [**:setScroll()**](Content#elementsetscroll)
  - [**:getScroll()**](Content#elementgetscroll)
  - [**:setActive()**](Activity#elementsetactive)
  - [**:getActive()**](Activity#elementsetscroll)
  - [**:enable()**](Activity#elementenable)
  - [**:disable()**](Activity#elementdisable)
  - [**:setVisible()**](Visibility#elementsetvisible)
  - [**:getVisible()**](Visibility#elementgetvisible)
  - [**:view()**](Visibility#elementview)
  - [**:hide()**](Visibility#elementhide)
  - **:drawSelf()** = draw only this element
  - [**:setHorizontalRange()**](Drag#elementsethorizontalrange) = set normalized number (0-1) of position of element between horizontal bounds
  - [**:getHorizontalRange()**](Drag#elementgethorizontalrange) = return normalized number (0-1) of position of element between horizontal bounds
  - [**:setVerticalRange()**](Drag#elementsetverticalrange) = set normalized number (0-1) of position of element between horizontal bounds
  - [**:getVerticalRange()**](Drag#elementgetverticalrange) = return normalized number (0-1) of position of element between horizontal bounds
  - [**:setDragBounds()**](Drag#elementsetdragbounds) = set boundaries of dragging. Same as attribute _drag_
  - [**:setIndex()**](Indexes#elementsetindex)
  - [**:getIndex()**](Indexes#elementgetindex)
  - [**:toFront()**](Indexes#elementtofront)
  - **:remove()** = delete element from ticuare



Modifications:
  - v0.6.0
    - removed *center*
    - added *align*
    - renamed *show* to *view*