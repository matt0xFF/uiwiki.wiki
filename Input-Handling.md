### Padding

For small UI elements, it can improve usability to have the hoverable/clickable/touchable area be somewhat larger than the UI element itself.

```
/-------\
|       |    // 'O' is button, boundary is clickable area
|   O   |
|       |
\-------/
```
However, if two small elements are near each other, just adding padding to the widget bounds doesn't produce a desirable result:
```
/-----/-------\
|     |       |
|   O |   O   |
|     |       |
\-----\-------/
```
A clean way to solve this problem is to evaluate all the widget bounds in front-to-back order (on input).  If the the cursor is in the widget bounds, break.  But if the cursor is within the padding distance, to keep going looking for a closer bounds, and at the end only forward the event to the closest widget (within the padding distance).