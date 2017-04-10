Table containing attributes defining a attributes of content drawn inside of element.

You can draw inside an element by setting its **content**, using _element:setContent()_. It only takes a function as a parameter, which will be given the _ref_, _x_ and _y_ attributes. It's needed to add atributes x and y to position of any element which is drawn in content for make it move together with main element when is dragged.

**Scrolling** is set in the content atribute using scroll atribute. You can later set the scroll for a specific axis manually using _element:setScroll({ x, y })_ and retrieve scroll using _element:getScroll()_

Lastly, it's possible to redefine content **dimensions** at runtime with _element:setContentDimensions(width, height)_.

- Attribute of:
  - [**element**](Element)
- Attributes:
  - **w** = _[number]_ (element.w) - virtual width of content. Important when scrolling.
  - **h** = _[number]_ (element.h) - virtual width of content. Important when scrolling.
  - **wrap** = _[bool]_ (false) - if true then clip content by borders of element
  - **scroll** = _[table]_ ({x=0,y=0})- define initial scroll of content
    - **x** = _[number]_ (0) - Number 0 - 1 defining content scroll. 0 is at left, 1 at right.
    - **y** = _[number]_ (0) - Number 0 - 1 defining content scroll. 0 is at top, 1 at bottom.
- Functions:
  - **element:setContent** - _[function]_ > nil
    - arguments: 
      - _[function]_ - **function** containing drawing something
        - arguments: 
          - _[object]_ - a **reference** to element
          - _[number]_ = **x** position of element's content (+border)
          - _[number]_ = **y** position of element's content (+border)
  - **element:setScroll** - _[table]_ > nil
    - arguments:
      - _[table]_
        - **x** = _[number]_ (0) - Number 0 - 1 defining content scroll. 0 is at left, 1 at right.
        - **y** = _[number]_ (0) - Number 0 - 1 defining content scroll. 0 is at top, 1 at bottom.
  - **element:setScroll** - nil > _[table]_
    - return:
      - _[table]_
        - **x** = _[number]_ (0) - Number 0 - 1 defining content scroll. 0 is at left, 1 at right.
        - **y** = _[number]_ (0) - Number 0 - 1 defining content scroll. 0 is at top, 1 at bottom.
  - **element:setContentDimensions** - _[number]_, _[number]_ > nil
    - arguments:
      - **w** = _[number]_ (element.w) - virtual width of content. Important when scrolling.
      - **h** = _[number]_ (element.h) - virtual width of content. Important when scrolling.