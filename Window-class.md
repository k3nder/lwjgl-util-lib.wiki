Let's start with the class you are going to use the most apart from GraphicalObject, the Window class is used to create windows in a simple way, and it will be the heart of your game as it will have the base loop, the keyboard and mouse events and is where all the objects of your game will be drawn, this class is an extension of the GLFWWWindow class, added in version 4.0.0 where the GLFWWWindow utils are added, learn to use the GLFWWindow class.

The window class is an abstract class, to create a window you can't do it directly with the main as it is not very useful, so you have to start by creating a new class and extend it to Window (not from awt but from net.k3nder.gl.Window).

```java
import net.k3nder.gl.Window;
import org.lwjgl.glfw.GLFW;
public class MainWindow extends Window {
   public MainWindow() {
    // width height title
    super(800, 900, "my window")
   }
}
```

To start the window:
```java
public static void main(String[] args) {
   GLFW.glfwInit();
   new MainWindow().init();
}
```
This will create a 800 x 600 window with title 'my window' but a window with nothing special, let's start by adding color to it
```java
@Override
public void draw() {
   glClean(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
   glCleanColor(1.0f, 1.0f, 1.0f 1.0f);
}
```
Add this function to your class and it will give a white color to the window. Here, the draw method of the window class is being overwritten. What is being done is cleaning the depth and color buffers of the window and painting it white with the glCleanColor function, to which a color in RGBA with values ​​from 0 to 1 is passed.

### Callbacks
In the window class there are callbacks for all types of user input, here is a table with the functions, all callbacks start with shift and end with Callback

|funcion|params|use|
|-------|------|---|
|ControlsCallback|void|specifically for wasd type controls|
|MousePosCallback|window, x, y|cursor position|
|KeyCallback|window, key, scancode, action, mods|for single touch keyboard|
|MouseScrollCallback|window, x, y|mouse scroll|
|MouseClickCallback|window, button, action, mods|mouse clicks|
|CharCallback|window, char|text entries|
|RefreshCallback|window|refresh window event|
|CloseCallback|window|event close window|
|FocusCallback|window, focus|

> [!NOTE]
> for simple key usage you can simply use the @KeyHandle annotation on a function.

## Examples

### ControlsCallback
```java
@Override
public void ControlsCallback() {
   if (glfwGetKey(GLFW_KEY_W) == GLFW_PRESS) {
     // TODO walk forward
   }
}
```

### MousePosCallback
```java
@Override
public void MousePosCallback(long id, double x, double y) {
  Systen.out.println("mouse in x: " + x + " y: " + y);
}
```

### KeyCallback
```java
@KeyHandle(GLFW_KEY_ESCAPE)
public void EscapeCallback() {
    this.close();
}
```
### MouseScrollCallback
```java
@Override
public void MouseScrollCallback(long id, double x, double y) {
  System.out.println("scroll: x: " + x + " y: " + y);
}
```
### MouseClickCallback
```java
@Override
public void MouseClickCallback(long id, int button, int action, int mods) {
  if ((button == GLFW_MOUSE_BUTTON_LEFT)) {
     System.out.println("clicked left");
  }
}
```
### CharCallback
```java
@Override
public void CharCallback(long id, int character){
  System.out.println("char: " + (char) character);
}
```


If you want to use custom settings for the window you can override the windowConf() function:

```java
@Override
public void window() {
   // your window configuration
}
```


## Util funcions and Variables

In the Window class there are useful functions and variables and in this last section of the Window class we will present them all (there are not many).

### Funcions

|funcion|use|
|-------|---|
|close|close the window|
|hide|hide window|
|show|show hidden window|
|destroy|destroy the window|
|setTitle|set window title|

### Vars

|Var|use|
|---|---|
|native_window|is the window in the form of the GLFWWindow object|

You can see the documentation for glfw [here](https://www.glfw.org/documentation.html), it is in c++ but the functions are identical




