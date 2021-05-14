## Astrarre Rendering v0
```groovy
repositories {
    maven {
        url 'https://storage.googleapis.com/devan-maven/'
    }
}

dependencies {
    ...
    modImplementation 'io.github.astrarre:astrarre-rendering-v0-fabric:<version>'
    //modImplementation 'io.github.astrarre:astrarre-rendering-v0-fabric-lite:<version>' does not include fapi deps
}
```
**Versions can be found on the main [readme](https://github.com/Astrarre/Astrarre/blob/main/README.md) for this project**

This is Astrarre's Rendering API. It allows you to draw images, shapes, text, and items onto the screen. The abstraction is also very simple, so it does not require much prior knowledge to use. For the following examples, we will be using Astrarre-Gui-v0 which provides a default instance for us. If you are a fabric mod and wish to use the abstraction in a different place, then look for the class `MatrixGraphics`

### Graphics2d
Graphics2d contains methods relating to drawing shapes, images, and tooltips on a 2d plane. The Graphics2d coordinate grid looks like this:\
![coord grid](https://github.com/Astrarre/Astrarre/blob/main/wiki/ren_tut_0.png?raw=true)

Few of the methods take a x/y coordinate for offset, to draw an object at an offset, or rotated, or scaled, use the `applyTransformation`'s method
```java
Graphics2d g2d = ...
try(Close ignored = g2d.applyTransformation(Transformation.translate(10, 10, 0)) {
   // everything drawn within this method will be translated by 10 pixels to the right, and 10 pixels down.
}
```
When rotating on a 2d plane for GUIs, remember that the Z-axis is pointing out of the screen, so to 'spin' a component on the 2d plane you should use YAW

### Graphics3d
contains a few 3 dimensional specific methods, like drawing items (this uses the gui item model)