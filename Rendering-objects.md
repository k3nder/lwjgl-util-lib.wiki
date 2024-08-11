In this class we will see complex classes such as `Polygon`, `Vertex` and `GraphicalObject`, spoiler, they are the classes that give more problems apart from `Texture`, so if you need to read this Markdown more than once, go ahead and if you continue having problems there is an Issue [here](https://github.com/k3nder/lwjgl-util-lib/issues/new) or read the first part of [learnopengl](https://learnopengl.com)

## Creating a GraphicalObject
GraphicalObject is a class that represents objects that are loadable and that have a polygon, a model and a texture.

This class implements the Initializable, Renderable and Reloadable interfaces, which will mainly cause problems if the object is deformed when loaded. The polygon variable is of the Polygon type. This variable indicates the shape of the object and if it is not configured correctly, the objects come out deformed.

Luckily there is already a Polygon that we can use by default without having to complicate things, this polygon is the CUBE, and it is the one we are going to use for now.

Before creating the Block class that will be the example class, you can download a [texture](https://learnopengl.com/img/textures/wall.jpg)

Let's start by creating an extended Graphical Object class
```java
class Block extends GraphicalObject {
  public Block(Vector3f pos) {
    super();
    model.translate(pos);
    polygon = Cube.CUBE;
    texture = Texture.builder()
                    .colorChanel(GL_RGB)
                    .flipV()
                    .configuration(GL_TEXTURE_WRAP_S, GL_REPEAT)
                    .configuration(GL_TEXTURE_WRAP_T, GL_REPEAT)
                    .configuration(GL_TEXTURE_MIN_FILTER, GL_LINEAR)
                    .configuration(GL_TEXTURE_MAG_FILTER, GL_LINEAR)
                    .source(MainWindow.class.getResourceAsStream("/wall.jpg"))
                    .create();
  }
}
```

Here a graphic object is being created block that in the constructor is passed a position then in the constructor we move the block to the desired position, then we say that as polygon we will use the cube and as texture the wall.jpg, and that's it? The bad thing about using the same polygon for everything is that when you use the init of the object twice it will fail because it tries to overwrite the buffers, so do we clone the polygons? It's not a good idea since each instance of polygon consumes extra memory, so what should we do? What I do is overwrite the init so that the polygon doesn't start and start it manually in the init, it's not complex, it's just calling a function in the init, the same problem exists in texture, so in texture you have to do the same.

```java
class Block extends GraphicalObject {
    public Block(Vector3f pos) {
        super();
        model.translate(pos);
        polygon = Cube.CUBE;
        texture = Texture.builder()
                .colorChanel(GL_RGB)
                .flipV()
                .configuration(GL_TEXTURE_WRAP_S, GL_REPEAT)
                .configuration(GL_TEXTURE_WRAP_T, GL_REPEAT)
                .configuration(GL_TEXTURE_MIN_FILTER, GL_LINEAR)
                .configuration(GL_TEXTURE_MAG_FILTER, GL_LINEAR)
                .source(MainWindow.class.getResourceAsStream("/wall.jpg"))
                .create();
    }

    @Override
    public void init() {
        texture.init();
    }
}
```

In the window class:
```java
@Override
public void initComponents() {
    Cube.CUBE.create(GL_STATIC_DRAW);
}
```

This window function initializes the necessary components, such as graphical objects, shaders or polygons and textures in the window, it is called after starting OpenGL.

If you don't know how to create a window, see the [previous chapter](Window-class)

We are not starting the texture in the window because we are creating a texture object per Block, it is not the most efficient considering that it is the same texture visually, but it is the simplest for now, later we will change it

### Rendering objects in the window
To render an object in the window is simple, but we need something else besides the object and the window, we also need a shader, shaders are somewhat complex luckily lwjgl-util-lib gives us 4 shaders that we can use, if you want to learn how to create your own shader with glsl you will see it in the following class, in this case we will use the shader 'static_model', this shader should be used for pointers or things that are static on the screen, but this is a simple case and using any other would make the block not be seen, since there is no camera, but that of the camera will be seen in the next chapter.

#### Adding shader to window
To add a shader to the window you have to create a variable in the window, when creating the shader, it will use OpenGL functions so you have to create it in the window init, and then in the draw you have to use it

```java
@Override
public void initComponents() {
     Cube.CUBE.create(GL_STATIC_DRAW);
     shader = Shaders.getDefaultShader("static_model");
}
```
and then use the shader
```java
@Override
public void draw() {
    shader.use();
}
```

### Render the object

#### Creating the object instance
We will create the Block in the overridden function createComponents since it does not use OpenGL functions in its creation.
```java
@Override
public void createComponents() {
   // creating the block in the 0, 0, 0
   block = new Block(new Vector3f(0));
}
```

Finally you add the block in the init so that it loads into memory and then use the render in the draw to draw the object

```java
@Override
public void draw() {
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
    glClearColor(0.1f, 0.1f, 0.1f, 1.0f);
    shader.use();
    block.render(shader);
}
```

## Complete example
```java
import net.k3nder.gl.GraphicalObject;
import net.k3nder.gl.Window;
import net.k3nder.gl.objects.Cube;
import net.k3nder.gl.shader.Shader;
import net.k3nder.gl.shader.Shaders;
import net.k3nder.gl.visual.Texture;
import net.k3nder.test.Main;
import org.joml.Vector3f;

import java.io.File;

import static org.lwjgl.opengl.GL11.*;
import static org.lwjgl.opengl.GL15.GL_STATIC_DRAW;

public class MainWindow extends Window {

    public static void main(String[] args) {
        new MainWindow().init();
    }

    public MainWindow() {
        super(800, 600, "My first window");
    }
    private Block block;
    private Shader shader;
    @Override
    public void createComponents() {
        block = new Block(new Vector3f(0, 0,0));
    }
    @Override
    public void initComponents() {
        Cube.CUBE.create(GL_STATIC_DRAW);
        block.init();
        shader = Shaders.getDefaultShader("static_model");
    }

    @Override
    public void draw() {
        glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
        glClearColor(0.1f, 0.1f, 0.1f, 1.0f);
        shader.use();
        block.render(shader);
    }
    @Override
    public void ControlsCallback() {

    }
}
class Block extends GraphicalObject {
    public Block(Vector3f pos) {
        super();
        model.translate(pos);
        polygon = Cube.CUBE;
        texture = Texture.builder()
                .colorChanel(GL_RGB)
                .flipV()
                .configuration(GL_TEXTURE_WRAP_S, GL_REPEAT)
                .configuration(GL_TEXTURE_WRAP_T, GL_REPEAT)
                .configuration(GL_TEXTURE_MIN_FILTER, GL_LINEAR)
                .configuration(GL_TEXTURE_MAG_FILTER, GL_LINEAR)
                .source(MainWindow.class.getResourceAsStream("/wall.jpg"))
                .create();
    }

    @Override
    public void init() {
        texture.init();
    }
}
```