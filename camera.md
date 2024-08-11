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


