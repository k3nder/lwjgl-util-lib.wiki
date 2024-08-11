The camera class has many uses, such as serving as a pointer with the checks method, but today we will focus on the 3D scenario and movement through that space.

First we start by creating a variable of type Camera in the window
```java
private Camera camera;
```

Then we initialize the camera in the createComponents of the window, since it does not use OpenGL functions in its creation.
```java
@Override
public void createCompoents() {
   block = new Block(new Vector3f(0));
   camera = Camera.create(WIDTH, HEIGHT);
}
```

Then we apply the camera variables to the shader in the draw with camera.apply
```java
@Override
public void draw() {
  glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
  glClearColor(0.1f, 0.1f, 0.1f, 1.0f);
  shader.use();
  camera.apply(shader);
  block.render(shader);
}
```

Finally, we change the default shader that we put in the previous class to "simple"

```java
@Override
public void initComponents() {
    Cube.CUBE.create(GL_STATIC_DRAW);
    block.init();
    shader = Shaders.getDefaultShader("simple");
}
```

Now you will surely get an empty screen with a dark gray tone, but the block is there, somewhere in that 3D space, only the camera does not appear by default at 0, 0, 0 which is where the block is, so in order to see where the block is, we are going to configure the controls to be able to move the position of the camera.

## Configure camera controllers
To do this we will first configure the key to go back, the S key, remember that we have to configure it in the ControlsCallback, the difference between the KeyCallback and the ControlsCallback is that the controlls will be called for each frame of the window and the KeyCallback will only be called once.

```java
@Override
public void ControlsCallback() {
   if (glfwGetKey(id, GLFW_KEY_S) == GLFW_PRESS) {
     camera.move(Camera.Direction.BACK, 0.01f);
   }
}
```
Now, when you press the S key, you'll see the block for a few seconds. Let's make sure we've set up all the controls just right.

first we will set the deltatime, which will tell us how fast to move depending on how long we have pressed the same key.

```java
private float deltaTime = 0.0f;
private float lastFrame = 0.0f;
```
add these variables to the window class, then add the following to the draw function:
```java
float currentFrame = (float) glfwGetTime();
deltaTime = currentFrame - lastFrame;
lastFrame = currentFrame;
```
then we configure all the W,A,S,D keys and an escape key.
```java
@Override
public void ControlsCallback(){

   if (glfwGetKey(id, GLFW_KEY_W) == GLFW_PRESS) {
      camera.move(Camera.Direction.FRONT, deltaTime);
   } else if (glfwGetKey(id, GLFW_KEY_A) == GLFW_PRESS) {
      camera.move(Camera.Direction.LEFT, deltaTime);
   } else if (glfwGetKey(id, GLFW_KEY_S) == GLFW_PRESS) {
      camera.move(Camera.Direction.BACK, deltaTime);
   } else if (glfwGetKey(id, GLFW_KEY_D) == GLFW_PRESS) {
      camera.move(Camera.Directon.RIGHT, deltaTime);
   } else if (glfwGitKey(id, GLFW_KEY_ESCAPE) == GLFW_PRESS) {
     this.close();
   }
}
```
now we will configure the mouse to control the direction of the camera.

first create a boolean in the window class called `firstMouse`.
```java
private boolean firstMouse;
```

Now we configure the mouse position callback.
```java
@Override
public void MousePosCallback(long id, double x, double y) {
    if (firstMouse) {
       camera.setLastX((float) x);
       camera.setLastY((float) y);
       firstMouse = false;
    }

    camera.rotate(x, y);
    camera.updateRotation();
}
```

last detail we add a new configuration to the window that indicates that the mouse of the window is not shown, to make it more immersive, it is optional.
```java
@Override
public void windowConf() {
   super.windowConf();
   glfwSetInputMode(id, GLFW_CURSOR, GLFW_CURSOR_DISABLED);
}
```