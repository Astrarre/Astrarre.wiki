# Astrarre Gui v0
This is Astrarre's GUI API. It exists to assist developers in making GUIs and components for those GUIs. It comes with a rendering abstraction that allows anyone, regardless of background, to create their own components using an intuitive API.

```gradle
repositories {
    maven {
        url 'https://storage.googleapis.com/devan-maven/'
    }
}

dependencies {
    ...
    modImplementation 'io.github.astrarre:astrarre-gui-v1-fabric:<version>'
    // if JiJ
    include('io.github.astrarre:astrarre-access-v0-fabric:<version>')
    include('io.github.astrarre:astrarre-util-v0-fabric:<version>')
    include('io.github.astrarre:astrarre-itemview-v0-fabric:<version>')
    include('io.github.astrarre:astrarre-hash-v0-fabric:<version>')
}
```
**Versions can be found on the main [readme](https://github.com/Astrarre/Astrarre/blob/main/README.md) for this project**

## Order
I prioritized what you are likely to use first, the further down you go, the more advanced it gets.

## Dimensions
In Minecraft, the coordinate grid is scaled in such a way that a 320x240 window is always visible in the center of the screen. If the window of the client threatens to clip this area, the coordinate grid is scaled down. This also means that things are not drawn or positioned relative to the resolution of the user's screen, rather they operate on a much lower resolution grid. For example, filling a rectangle or displaying a 16x icon will produce an image of the same size as most slots in vanilla GUIs.

## Opening a Clientside GUI
A client-side GUI is one that does not need to communicate with the server to function, as a result, they're much simpler.
```java
// opens a new GUI on the client
ARootPanel panel = ARootPanel.open(); 

// modify an already open GUI
Screen screen = ...; 
ARootPanel panel = ARootPanel.getPanel(screen);
```

The root panel is the "root" component, it is where you will add all your components to. 
It is absolutely positioned, which means adding a component at 0, 0, will cause it to appear at the top left side of your screen.

If we want to add components to the center of the screen, we can do that easily via an `ACenteringPanel`. `ACenteringPanel` finds the center of the screen, and shifts all components added to it by that amount.

```java
ARootPanel root = ...;
ACenteringPanel panel = new ACenteringPanel(root, 320 /*width of your gui in pixels*/, 240 /*height of your gui in pixels*/);

// creates one of those flat buttons, they kinda look like inverted slots
// it is positioned at the top left corner of this centered panel
panel.add(AButton.icon(Icons.Groups.button(8, 8))); 
```

![img](https://github.com/Astrarre/Astrarre/blob/1.17/wiki/gui_tut_v1_0.png?raw=true)

We can move the button around, rotate it or scale it via the `Transform3d` which is an abstraction over matrix transforms.

```java
ARootPanel root = ...;
ACenteringPanel panel = new ACenteringPanel(root, 320, 240);

// moves the button 10 pixels to the right and down
panel.add(AButton.icon(Icons.Groups.button(8, 8)).with(Transform3d.translate(10, 10, 0))); 
```

## Opening a Serverside GUI
Serverside GUIs are GUIs that have a serverside component, aka, they require data from the server to display on the client.
```java
ServerPanel.openHandled(player, (comms, clientPanel) -> {
	
}, (comms, serverPanel) -> {

});
```

## Components
Now that you understand how to open a GUI and add components to it, let's go over all of the included components.
