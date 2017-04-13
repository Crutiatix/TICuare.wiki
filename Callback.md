Callbacks can be set just like normal attributes or directly to element.

- #### Methods:
  - **onClick**         = button is clicked down
  - **onCleanRelease**  = button is cleanly released (mouse is inside the button)
  - **onRelease**       = button is released (mouse _can_ be outside the button, for instance if the user tries to drag it)
  - **onPress**         = button is hold (called every frame)
  - **onStartHover**    = mouse has started hovering the button
  - **onHover**         = mouse is hovering the button (called every frame)
  - **onReleaseHover**  = mouse is not hovering anymore

#### Modifications:
  - v0.6.0
    - renamed onHold to onPress
