In [[Approaches to Layout]] we looked at menu layout code.  For the sake of comparison here is a cleaned up version of the immediate-mode code:

```
func drawMenu(x,y) {
    let menuWidth = 0
    let menuHeight = v_pad
    for mi : menuItems {
      let rowWidth = textWidth(mi.name)+textWidth(mi.shortcut)+h_pad*3
      menuWidth = max(menuWidth, rowWidth)
      menuHeight += rowHeight + v_pad
    }
    drawRect(backgroundColor, x, y, menuWidth, menuHeight)
    x += h_pad, y += v_pad
    for mi : menuItems {
      drawText(mi.name, x, y)
      shortcutX = menuWidth - h_pad - textWidth(mi.shortcut)
      drawText(mi.shortcut, shortcutX, y)
      y += rowHeight
    }    
}
```
Why is this code shorter and unable to do complex layouts, and why is the Android-style custom layout so long?

The root issue is that complex layouts need **two** passes, one to measure and one to draw.  And once you have two separate `measure()` and `draw()` functions, it involves code duplication (`for` loops must be done twice), and replacing local variables with object variables (since previously-local variables need to persist between the `measure()` and `draw()`).

What if we had a new type of function, designed to be called twice?  And two types of local variables, one each for the measure (called **size** below) and **draw** passes?  Naturally, all of the of the **size** variables would also be available in the **draw** pass.  Here's a hypothetical menu layout function written in this way:

```
view-func menu size(menuItems)->(w,h) draw(x,y) {
    drawRect(backgroundColor, x, y, w, h)
    x += h_pad, y += v_pad
    for mi : menuItems {
        let-size rowWidth = textWidth(mi.name)+textWidth(mi.shortcut)+h_pad*3
        w = max(w, rowWidth)
        h += rowHeight + v_pad
    
        drawText(mi.name, x, y)
        let-draw shortcutX = menuWidth - h_pad - textWidth(mi.shortcut)
        drawText(mi.shortcut, shortcutX, y)
        y += rowHeight
    }
}
```
First, a note on the syntax.  This function has two signatures, one for the inputs and outputs for the size pass `size()->(menuItems,w,h)` and one for the inputs of the draw pass `draw(x,y)` (arguments for both can just go in the **size** pass, since those will also be available in the **draw** pass).  In this case, there are multiple, named return values, like Go (having named return values is particularly useful here, since they may be used in the next pass).

There are two ways to declare a variable, `let-size` and `let-draw`.  `let-draw` variables are only available in the draw pass, while `let-size` ones are available in both.  These keywords might be abbreviated in a real system.

It is a bit unintuitive at first to use variables for drawing in lines above where they were set (in the previous **size** pass).  The line `drawRect(backgroundColor, x, y, w, h)` uses the `x` and `y` arguments to the **draw** pass, and the `w` and `h` return values from the `size` pass (for now, we can assume `backgroundColor` is a constant).  It feels a little bit like the rule "trust the recursion".  In this case the rule is "trust the size variables are set when drawing".

Assuming, like recursion, the novelty wears off, what are the results here?  The code is even shorter than the immediate-mode version (we were able to write one `for` loop instead of two).  But can we do advanced layout tasks like the more verbose Android-style code can?

On the [[previous page|Approaches to Layout]], we mentioned we might adjust the menu position (relative to the title) to go the other direction if it would otherwise fall off the screen (pictured below):

![](https://github.com/matt0xFF/uiwiki/blob/main/images/menu_screenshot3.png)

Notice how the menu goes to the left instead of the right.  Let's try writing a menu-bar-layout function that incorporates this dynamically.  It will call each pass of the above `menu` function with `menu.size` and `menu.draw`:

```
view-func menuBar size(menus,screenW,screenH)->(), draw(x,y) {
    drawRect(x, y, screenW, menuBarHeight)
    for m : menus {
        let-size titleRight = x + m.title.size()
        // (code to draw the bar itself with the menu titles would go here)
        if m.open {
            let-size menuWidth, menuHeight = menu.size(m.items)
            let-size menuLeft = x
            if menuLeft+menuWidth > screenW {
                menuLeft = titleRight-menuWidth
            }
            menu.draw(menuLeft, y+barHeight)
        }
        x = titleRight
    }
```
It turns out that it is possible to do that very concisely.

### Conclusions

It appears, by creating the concept of a two-pass function, it is possible to keep the explicitness and flexibility of immediate-mode programming, while having all the capabilities of Android-style two pass layouts.  It is enormously more concise than the object oriented widget code, and even more concise than the immediate-mode code.  The amount of state kept around is minimized.

These days user interfaces are mostly created by trying to combine and configure various pre-built layouts, and the two-pass-function system would be compatible with that approach.  But if creating fully custom/explicit layouts was dramatically easier, perhaps that might also be a viable option, and programming-via-extensive-configuration might be less necessary.