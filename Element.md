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
  - [**tiled**](Tiled) = _[table]_ - table containing attributes of element's background made from a sprites/tiles
  - [**offset**](Offset) = _[table]_ - table containing keys _x_ and _y_ defining offset of element
  - [**drag**](Drag) = _[table]_ - table containing attributes defining draging of element
  - [**content**](Content) = _[table]_ - table containing attributes defining content of element
  - [_mouse events_](Callback) = _[function]_ - functions called on specific mouse event
- #### Methods:
  - [**:style()**](Style#elementstyle) = apply specified style on element
  - [**:group()**](Group) = add element to specified group
  - [**:anchor()**](Anchor) = anchor element to another element
  - [**:Content()**](Content#elementcontent)
  - [**:scroll()**](Content#elementscroll)
  - [**:active()**](Activity#elementactive)
  - [**:visible()**](Visibility#elementvisible)
  - **:drawSelf()** = draw only this element
  - [**:horizontalRange()**](Drag#elementhorizontalrange) = set or get normalized number (0-1) of position of element between horizontal bounds
  - [**:verticalRange()**](Drag#elementsetverticalrange) = set or get normalized number (0-1) of position of element between horizontal bounds
  - [**:dragBounds()**](Drag#elementdragbounds) = set boundaries of dragging. Same as attribute _drag_
  - [**:index()**](Indexes#elementindex)
  - [**:toFront()**](Indexes#elementtofront)
  - **:remove()** = delete element from ticuare



- #### Modifications:
  - v0.8.0
    - added *tiled*
  - v0.7.0
    - renamed *setContent* to *Content*
    - removed * setContentDimensions*
    - merged *setScroll* and *getScroll* to *scroll*
    - merged *setActive* and *getActive* to *active*
    - merged *setVisible* and *getVisible* to *visible*
    - merged *setHorizontalRange* and *getHorizontalRange* to *horizontalRange*
    - merged *setVerticalRange* and *getVerticalRange* to *verticalRange*
    - renamed *setDragBounds* to *dragBounds*
    - merged *setIndex* and *getIndex* to *index*
  - v0.6.0
    - removed *center*
    - added *align*
    - renamed *show* to *view*