Using native (OS) widgets, vs custom rendered widgets

* Native
  * React Native
  * AWT
  * Needs to integrate with large native API surface
  * Harder to make behavior consistent across platforms
  * Easier to achieve native look+feel

* Non-Native
  * Flutter
  * Swing
  * Cross-platform consistency, custom widgets easier
  * Some native things hard to replicate
    * ex. international text input, accessibility
      * are there any good cross-platform accessibility APIs?

* Hybrid
  * Rendering for drawing, native widgets for text input?
  * Can run into layering issues
    * How do you handle canvas widget -> native text -> canvas widget
      * Multiple canvases?
      * Require text input widgets to be on top?
  