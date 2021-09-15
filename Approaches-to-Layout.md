There are four big categories of UI layout approaches:

1. Immediate-mode GUIs
    - Has a function like draw(ui state), that directly sends drawing commands.  Doesn't keep extra per-widget state around after drawing is over.  Can have issues with complex layouts.

2. Constructing widgets and doing layouts manually in code.  Using original Mac/iOS APIs etc (not SwiftUI).

    - Can write a function like updateScreen(ui state), that sets all the widget state.  But still need to create widgets separately, and each widget keeps around a bunch of state like its bounds etc.

    - Often create layouts by configuring pre-built widgets with a lot of options 

3. Constructing the GUI in a data format like XML and/or using a GUI builder like XCode/AndroidStudio

    - Doesn't integrate with code as well and not as flexible as the previous two approaches, but easy to get started with.

4. Declarative code-based approaches like SwiftUI/Jetpack compose

    - Building a declarative system in a programming language, then using algorithms to translate it to stateful widgets (it looks like Flutter uses [linear reconciliation and tree surgery](https://medium.com/swlh/explaining-flutter-a879187f717b), Jetpack has a compiler extension, can use tree-diffing, etc) 

## Example
To see how these compare, let's look at creating a menu (let's ignore the submenus for now):

![](https://github.com/matt0xFF/uiwiki/blob/main/images/menu_screenshot.png)

We'll use (somewhat simplified) pseudo-code for the different approaches.

### Immediate Mode
```
maxRowWidth = 0
menuHeight = v_pad
for mi : menuItems {
  rowWidth = textWidth(mi.name)+textWidth(mi.shortcut)+h_pad*3
  maxRowWidth = max(maxRowWidth, rowWidth)
  menuHeight += rowHeight + v_pad
}
menuWidth = maxRowWidth
drawRect(backgroundColor, x, y, menuWidth, menuHeight)
x += h_pad, y += v_pad
for mi : menuItems {
  drawText(mi.name, x, y)
  shortcutX = menuWidth - h_pad - textWidth(mi.shortcut)
  drawText(mi.shortcut, shortcutX, y)
  y += rowHeight
}
```
It's not too bad for a totally custom widget.  There isn't any state duplication, and it should be easy to animate any of the properties by changing one variable.  But the layout doesn't compose very easily, for example the menu bar may need to adjust the open menu position if it is near the right edge of the screen and would fall off the window.  But this would require knowing the menu width, which we can't get until we've already drawn it (although we could store the rendering commands in a buffer and transform them before drawing).

### Widget based

On Android there is a separate measure pass to get the size for layout tasks.  We could implement a menu widget in an Android-like system like this:
```
class MenuWidget : Widget {
  var h_pad = ..., v_pad = ..., backgroundColor = ... rowHeight = ...
  MenuItemWidget {
    LabelWidget name, shortcut
    func measure() {
      name.measure()
      shortcut.measure()
      w = name.getMeasuredWidth() + shortcut.getMeasuredWidth() + h_pad*3
      this.setMeasuredSize(w, rowHeight)
    }
    func draw(bounds rect) {
      var textBottom = rect.maxY-v_pad*.5
      nameRect = rect(bounds.x + h_pad, bounds.y + v_pad*0.5,
        name.getMeasuredWidth(), name.getMeasuredHeight())
      name.draw(nameRect)
      shortcutRect = rect(bounds.maxX-h_pad-shortcut.getMeasuredWidth(), bounds.y + v_pad*0.5,
        shortcut.getMeasuredWidth(), shortcut.getMeasuredHeight())
      shortcut.draw(shortcutRect)
    }
  }
  var items []menuItemWidget
  func setItems(itemData) {
    // create and delete menuItemWidgets as necessary, skipping writing this
  }
  func measure() {
    var maxW = 0
    var height = 0
    for item : items {
      item.measure()
      maxW = max(maxW, item.getMeasuredWidth());
      height += item.getMeasuredHeight();
    }
    height += v_pad // there's one more margin than the item count
    this.setMeasuredSize(maxW, height)
  }
  func draw(bounds rect) {
    var y = bounds.y + v_pad*0.5;
    for item : items {
      itemRect = rect(bounds.x, y, bounds.width, rowHeight)
      item.draw(bounds)
      bounds.y += rowHeight
    }
  }
}
```
We made MenuItemWidget be a nested class with access to the superclass variables, in practice it might be done in a less convenient way.  We might start to think about adding a bunch of layout configuration into a Style object that we can pass around all at once, to make up for being able to use lexical scope less.

Also in this solution it's not clear which widget should be responsible for the padding, I went with each MenuItem having 1/2 of the vertical pad, with another 1/2 for the menu itself (to get a complete pad on the top and bottom).  This wasn't an issue with the immediate-mode approach.

### XML-based:
XML is ordinarily used for combining existing widgets, not fully-custom widgets.

### Declarative-based
Here's an [example](https://github.com/android/compose-samples/blob/73d7f25815e6936e0e815ce975905a6f10744c36/Jetsnack/app/src/main/java/com/example/jetsnack/ui/components/Grid.kt) of a custom layout in Jetpack Compose.  I won't replicate it in the pseudo-language, but it uses lambda functions and is more concise than the object-oriented example (probably because it can take advantage of scope better with the nested lambda).

### Requirements Change
To simulate another real-world task, what if we want to now implement the Mac menu-search system, pictured here:

![](https://github.com/matt0xFF/uiwiki/blob/main/images/menu_screenshot2.png)

(For those not familiar, the pointer also animates by moving around in a small circle).

This would be trivial to do in the immediate-mode paradigm - just add a conditional to do the arrow drawing in the inner loop (and the circular motion can use atan2(time)).

### Alternative approach

Is there any alternative way we could write this code?  Even the immediate-mode code has some repetition (could we have only one `for` loop?), and the widget code is even more verbose.  In a language we could modify to suit our needs, like Scheme/Lisp/Clojure, maybe we could change it to do layout tasks better.  Ideally we would have the state minimization and even shorter code than the immediate mode approach, while maintaining the composability and layout power of the two-pass, widget based approach.

Next: [[A Layout Language]]