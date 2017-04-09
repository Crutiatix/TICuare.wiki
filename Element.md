# Element

creating:
`ticuare.element({})` or `ticuare.newElement({})`

Attributes:
- **x** - _[number]_ = x position
- **y** - _[number]_ = y position
- **w** - _[number]_ = width
- **h** - _[number]_ = height
- **center** - _[bool]_ = if _true_ set default point of positioning into center of element
- [**colors**](Colors) - _[table]_ = array of 3 colors defined as numbers in range 0-15
- [**border**](Border) - _[table]_ = table containing attributes of element's border
- [**shadow**](Shadow) - _[table]_ = table containing attributes of element's shadow
- [**text**](Text) - _[table]_ = table containing attributes of element's text
- [**icon**](Icon) - _[table]_ = table containing attributes of element's icon
- [**offset**](Offset) - _[table]_ = table containing keys _x_ and _y_ defining offset of element
- [**drag**](Drag) - _[table]_ = table containing attributes defining draging of element
- [**content**](Content) - _[table]_ = table containing attributes defining content of element
- [_mouse events_](Mouse_events) - _[function]_ = functions called on specific mouse event

Applicable on element:
- [**:style()**](Style) = apply specified style on element
  - **arguments:** style_variable _[object]_ 
  - **return:** self _[object]_ 
- [**:group()**](Group) = add element to specified group
  - **arguments:** group_variable _[object]_ 
  - **return:** self _[object]_ 
- [**:anchor()**](Anchor) = anchor element to another element
  - **arguments:** element_variable _[object]_ 
  - **return:** self _[object]_ 
- **:setContent()**
  - **arguments:** _[function]_ 
- **:setContentDimensions()**
  - **arguments:** width _[number]_ , height _[number]_
- **:setScroll()**
  - **arguments:** 0-1 _[number]_
- **:getScroll()**
  - **return:** 0-1 _[number]_
- **:setActive()**
  - **arguments:** _[bool]_
- **:getActive()**
  - **return:** _[bool]_
- **:enable()**
- **:disable()**
- **:setVisible()**
  - **arguments:** _[bool]_
- **:getVisible()**
  - **return:** _[bool]_
- **:show()**
- **:hide()**
- **:drawSelf()** = draw only this element
- **:setHorizontalRange()** = set normalized number (0-1) of position of element between horizontal bounds
  - **arguments:** 0-1 _[number]_ 
- **:getHorizontalRange()** = return normalized number (0-1) of position of element between horizontal bounds
  - **return:** 0-1 _[number]_ 
- **:setVerticalRange()** = set normalized number (0-1) of position of element between horizontal bounds
  - **arguments:** 0-1 _[number]_ 
- **:getVerticalRange()** = return normalized number (0-1) of position of element between horizontal bounds
  - **return:** 0-1 _[number]_ 
- **:setDragBounds()** = set boundaries of dragging. Same as attribute _drag_
  - **arguments:** {x={min,max},y={min,max}} _[table]_ 
  - **return:** self _[object]_ 
- **:setIndex()**
  - **arguments:** _[number]_
- **:getIndex()**
  - **return:** _[number]_
- **:toFront()**
- **:remove()**
