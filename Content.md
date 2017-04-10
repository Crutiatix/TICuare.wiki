Table containing attributes defining a attributes of content drawn inside of element.

You can draw inside an element by setting its content, using element:setContent(). It only takes a function as a parameter, which will be given the ref, x and y attributes. It's needed to add atributes x and y to position of any element which is drawn in content for make it move together with main element when is dragged.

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
  - **element:setContent** (_[function]_) = set content of the element
    - arguments: 
      - _[function]_ - **function** containing drawing something
        - arguments: 
          - _[object]_ - a **reference** to element
          - _[number]_ = **x** position of element's content (+border)
          - _[number]_ = **y** position of element's content (+border)