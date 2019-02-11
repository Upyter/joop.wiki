To create a simple window with a rectangle on it, use:
```java
new Window(
  "A title",
  new AreaOf(
    new PosOf(50, 50), 
    new SizeOf(100, 100),
  ),
  new Rect(
    new AreaOf(
      new PosOf(0, 0)
      new SizeOf(100, 100)
    ),
    new Black()
  )
).show();
```
This is the long version. To shorten this, we can use the default constructors:
```java
new Window(
  "A title",
  new AreaOf(50, 50, 100, 100),
  new Rect(0, 0, 100, 100),
).show();
```
This will do the same. Area has some defaults to construct the pos and size objects for us, Shapes are by default black and the rectangle can create the area object for us, too.  
  
We can take this one step further and remove the area argument from window. In this case, the window will take its size from the shape given to it. Because the rectangle has the same size (which is not by accident here), we can remove the area argument from the window.  
  
```java
new Window(
  "A title",
  new Rect(0, 0, 100, 100),
).show();
```
Note that we haven't specified a position for the window. In this case, the window position itself at the center of the screen. This should be even better than the `PosOf(50, 50)` from before.  
  
# Adding multiple shapes  
Currently, a window takes only one shape. If you want to add multiple shapes, you have to use a little trick. 