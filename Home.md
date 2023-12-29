Welcome to the zCanvas wiki!

In this wiki, the API for the zCanvas and related objects is exposed and additionally we delve into some use cases showing real world usage of this library.

### An introduction

This page documents the generic outline for using zCanvas by briefly describing the actors, you can refer to their dedicated Wiki pages for more documentation on their API.

### Core actors

A [zCanvas.canvas](https://github.com/igorski/zCanvas/wiki/zCanvas.canvas) is the root of your zCanvas project. It is basically a wrapper for the HTMLCanvasElement that provides an API to work with sprites and interaction events.

A [zCanvas.sprite](https://github.com/igorski/zCanvas/wiki/zCanvas.sprite) can be seen as a "drawable", in other words : an object that has a visual representation. This can be a photo or graphic, or - in the context of a game - a bullet, character, etc. Sprites are _children_ of the _zCanvas.canvas_ in a concept known as a "Display list", which is a hierarchical list of visual objects. Not only the canvas has this list, but sprites themselves can have a display list (containing other child sprites).

A sprite is _only visible_ when it is present on a Display List (either directly on the _zCanvas.canvas_ or in the list of a another parent _zCanvas.sprite_). Sprites that are added before other sprites (and thus are at a lower index in the display list hierarchy) are visible BELOW the sprites that are at a higher index to provide a convenient layering system.

### Interactions

User interactions (such as mouse actions or touch events) are monitored by the _zCanvas.canvas_ instance. If an action applies to a sprite (for instance if the user clicks/touches the canvas and moves the cursor/pointer across, the canvas will check whether a sprite is present at the coordinate of the action and delegate the movement to the sprite (for instance to update the sprite's coordinates according to the pointer movement).

User actions are NOT assigned by adding listeners to sprites, but by overriding the built-in event handling methods of the sprite prototype (see [zCanvas.sprite event handlers](https://github.com/igorski/zCanvas/wiki/zCanvas.sprite#event-handlers)). This might seem odd, but greatly reduces overhead on the CPU by unnecessarily attaching listeners to the canvas.

For additional interactions (for instance checking for collisions between objects, or pixel walking for extreme precision in collision detection) see the dedicate page on [collision detection](https://github.com/igorski/zCanvas/wiki/Collision-detection).

### API

* [Canvas](https://github.com/igorski/zCanvas/wiki/zCanvas.canvas)
* [Sprite](https://github.com/igorski/zCanvas/wiki/zCanvas.sprite)
* [Loader](https://github.com/igorski/zCanvas/wiki/zCanvas.loader)
* [Canvas.collision](https://github.com/igorski/zCanvas/wiki/zCanvas.collision)
* [IRenderer](https://github.com/igorski/zCanvas/wiki/IRenderer-API)

### Legacy API / migration guide

For users of zCanvas version below 6.0.0

 * [Legacy API / Migration guide](https://github.com/igorski/zCanvas/wiki/Legacy-API---Legacy-migration)

### Use cases

* [Collision detection](https://github.com/igorski/zCanvas/wiki/Collision-detection)
* [Spritesheet based animation](https://github.com/igorski/zCanvas/wiki/Spritesheet-based-animation)
* [Extending canvas or sprite prototypes](https://github.com/igorski/zCanvas/wiki/Extending-canvas-or-sprite-prototypes)
* [Rendering performance and throttled update](https://github.com/igorski/zCanvas/wiki/Rendering-performance-and-throttled-updates)
* [Rendering large content within a fixed viewport](https://github.com/igorski/zCanvas/wiki/Rendering-large-content-within-a-fixed-viewport)