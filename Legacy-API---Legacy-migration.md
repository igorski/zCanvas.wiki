Should you for whatever reason wish to use the `5.1.10` version of zCanvas (or below), you can find the original API here. If you wish to know what to update when migrating from an older version to `6.0.0` and up you can read the migration steps.

## Migration steps

In an nutshell, these are the biggest changes:

 * `Collision` is no longer a separate export of the zcanvas package, but a property of the `Canvas` class
 * `Collision.getChildrenUnderPoint()` is renamed to `Collision.getChildrenInArea()`
 * `Sprite.draw()` no longer receives a reference to the Canvas context, but rather an `IRenderer` instance. All context calls should be replaced with public methods of the IRenderer API
 * `CanvasRenderingContext2D.drawImage()`-calls with the 9-arity version of the method should be replaced with `IRenderer.drawCroppedImage()`
 * `Sprite.setBitmap()` no longer exists and should be replaced with `Sprite.setResource()` instead. This means using the `loadResource` method of the `Canvas` class to register resources first
 * several protected properties of the `Canvas` and `Sprite` classes have been renamed. But you should only really use the getter / setter accessors anyway (!)

## Legacy API

### Legacy Canvas class

The core actor of the zCanvas library. Creating an instance of _zCanvas.canvas()_ creates a HTMLCanvasElement that can be inserted into your document to render your graphics. The _zCanvas.canvas_ object then acts as an API to interact with the canvas, add Sprites, etc.

#### constructor

```ts
zCanvas.canvas( options: object )
```

Constructs a new zCanvas.canvas-instance. The _options_ argument is an Object that supports the following properties (all of which are _optional_):

```ts
{
    width: number,
    height: number,
    fps: number,
    scale: number,
    backgroundColor: string,
    animate: boolean,
    smoothing: boolean,
    stretchToFit: boolean,
    preventEventBubbling: boolean,
    parentElement: Element,
    onUpdate: Function,
    viewport: { width: number, height: number },
    handler: Function,
    debug: boolean
}
```

* _width_ and _height_ define the dimensions as numbers (defaults to 300 x 300 pixels)
* _fps_ defines the frame rate of the canvas, this will default to 60 and is only applies when the canvas is animateable.
* _scale_ defines the scale factor of the canvas, this defaults to 1 (also see _setScale()_)
* _backgroundColor_ defines the background color of the canvas, this defaults to null for transparency (also see _setBackgroundColor()_)
* _animate_ is a boolean value that indicates whether the canvas will redraw its contents constantly (on every animation frame, when true) or require the user to invoke a render manually (using _invalidate()_). When creating visual content within the context of a render/game loop you'd likely want this to be true.
* _smoothing_ specifies whether or not to use smoothing (true by default, better for photos) or not (better for pixel art)
* _stretchToFit_ specifies whether or not the canvas should stretch to fill the window (defaults to false), this will always rescale on window resize / orientation change. See _stretchToFit()_.
* _preventEventBubbling_ specifies whether the canvas should prevent events to bubble down (defaults to false)
* _parentElement_ is a DOM Element that be the container of the generated canvas element. When null during construction, _insertInPage()_ must be invoked.
* _onUpdate_ is a function that will be called prior to rendering all sprites. This function can be used to synchronize a Sprite with its model, for instance in a game loop (also see _Sprite.update()_ and [throttled updates](https://github.com/igorski/zCanvas/wiki/Rendering-performance-and-throttled-updates)).
* _viewport_ is an Object describing the optional viewport dimensions (see _setViewport()_ or [rendering large content within a fixed viewport](https://github.com/igorski/zCanvas/wiki/Rendering-large-content-within-a-fixed-viewport)).
* _handler_ is a Function which is invoked on certain state changes (e.g. viewport positioning) which can be used to sync zCanvas state externally.
* _debug_ is a boolean that specifies whether or not all sprites should render their bounding box for debugging purposes.

#### public methods

```ts
insertInPage( container: HTMLElement )
```

Will add the canvas into the HTML page by appending its generated HTMLCanvasElement into the supplied container (which is a DOM node / HTML Element). This will make the canvas actually visible on-screen ;-)

```ts
getElement(): HTMLCanvasElement
```

Will return the <canvas>-element which will render the contents of zCanvas in the DOM. This element is created upon construction of a new zCanvas.canvas instance and can be appended to your page by using  _node.appendChild( zCanvasInstance.getElement() );_ where node is a HTMLElement (use of _insertInPage()_ is recommended).

```ts
preventEventBubbling( value: boolean )
```

Where _value_ is a boolean stating whether or not all DOM interaction events that have been captured by the canvas should prevent their default behaviour and stop their propagation (this is false upon construction).

```ts
addChild( aChildSprite: Sprite ): Canvas
```

This will append the given sprite (an instance of _zCanvas.sprite_) to the display list of the canvas. As such, the visual representation of the sprite will be rendered on the screen. This function returns a reference to the zCanvas.canvas-instance the sprite was added to (allowing you to chain operations).

```ts
removeChild( aChildSprite: Sprite ): Sprite
```

Will remove the given sprite from the display list of the canvas (if it was present). Given Sprite _aChildSprite_ is returned.

```ts
getChildAt( index: number ): Sprite
```

Will retrieve the sprite from the display list at the given index number.

```ts
removeChildAt( index: number ): Sprite
```

Will remove a sprite at the given index number from the display list.

```ts
numChildren(): number
```

Will return the amount of children present on the canvas' display list. Note this will NOT return the amount of children present within the child sprites individual display lists.

```ts
getChildren(): Array<Sprite>
```

Will return an array of Sprite-Objects that are present at the lowest level of the canvas' display list.

```ts
contains( aChildSprite: Sprite ): boolean
```

Whether the given sprite is present on the canvas' display list.

```ts
invalidate()
```

If the canvas isn't animatable (and as such doesn't render upon each _requestAnimationFrame_) this method should be invoked whenever the state of the canvas has changed (e.g. _when the visual contents should change_). This method will invoke a new render request which updates the visual contents of the zCanvas. This method is proxied and will wait for the next _requestAnimationFrame_ before updating, as such repeated invocations of this method will only execute the resulting render once (when the animation frame callback fires) and not repeatedly for each invocation. Note: when adding/removing children to/from the canvas this method is called automatically.

```ts
getFrameRate(): number
```

Will return the frame rate _configured for_ the canvas instance.


```ts
getActualFrameRate(): number
```

Will return the actual frame rate achieved by zCanvas on the environment it is running in. Can be used for performance benchmarks.

```ts
getRenderInterval(): number
```

Will return the time (in milliseconds) between each frame at the current canvas framerate. This can be queried by Sprites in case they require perfectly timed behaviour (NEVER use setTimeout or setInterval as zCanvas' render loop is strictly timed and the only indiciation your need for calculating elapsed time!).

```ts
setSmoothing( value: boolean )
```

Toggle the smoothing of the Canvas' contents. For pixel art-type graphics, setting the smoothing to false will yield crisper results. Setting it to true will result in the Canvas contents be anti-aliased (better for photographic content). By default smoothing is enabled.

```ts
getWidth(): number
```

Retrieves the width of the canvas.

```ts
getHeight(): number
```

Retrieves the height of the canvas.

```ts
setDimensions( width: number, height: number )
```

Updates the dimensions of the canvas to match the given width and height.

```ts
setViewport( width: number, height: number )
panViewport( x: number, y: number, broadcast?: boolean = false )
```

Define the optional viewport in which the Canvas contents will be rendered. The viewport is defined as a bounding box. When no defined, the Canvas is rendered in its entiriety. See [Rendering large content within a fixed viewport](https://github.com/igorski/zCanvas/wiki/Rendering-large-content-within-a-fixed-viewport).

```ts
setBackgroundColor( value: string )
```

Sets a background color for the canvas. Given value (string) can be either hexadecimal (e.g. _#FF0000_) or RGBA (e.g. _rgba(255,0,0,1)_). By default zCanvas is constructed with a transparent background.

```ts
isAnimatable(): boolean
```

Returns whether the zCanvas is animatable (when false, the zCanvas will require manual rendering when changing its visual contents by invoking the _invalidate()_-method directly or via addition/removal of children in the display list).

```ts
setAnimatable( value: boolean )
```

Sets the animatable state to boolean _value_. When true, the canvas will now render on each _requestAnimationFrame_. When false, only when _invalidate()_ is invoker either directly or via addition/removal of children in the display list).

```ts
drawImage(
    imageSource: HTMLImageElement|CanvasElement,
    x: number,
    y: number,
    width: number,
    height: number,
    optSourceX?: number,
    optSourceY?: number,
    optSourceWidth?: number,
    optSourceHeight?: number
)
```

A safe method to draw the contents of given HTMLImageElement _imageSource_ onto the Canvas in that this method sanitizes all values to ensure no IndexSizeErrors occur (e.g. when image dimensions are 0 or negative / clipped contents exceed the canvas size / source clipping region exceeds image dimensions). In other words: a fail safe method to resolve a bigger problem in your code ;) _x_ and _y_ define the destination coordinate of the image, _width_ and _height_ define the destination size of the image.

The remaining arguments are optional and should be used when you want to render only a specific part of given source image (as opposed to rendering the entire image). _aOptSourceX_ and _aOptSourceY_ define this alternative rectangle's coordinate (relative to the contents of _imageSource_) and _aOptSourceWidth_ and _aOptSourceHeight_ define the dimensions of the alternative rectangle (relative to the contents of _imageSource_).

```ts
scale( xFactor: number, yFactor?: number )
```

Scale the contents of the canvas by given factors (_yFactor_ will default to match _xFactor_ when not specified). This can be used to create a full-screen canvas where the content is in fact at a smaller scale (for instance: for a pixel art type game you can afford to have the canvas be at a low resolution and use this method to fill the screen - you might want to disable smoothing there for crisp results -).

```ts
stretchToFit( value: boolean )
```

Given boolean _value_ indicates whether the canvas should stretch to fit the available window dimensions. When true, the _width_ and _height_ defined in the constructor/_setDimensions()_ is used to calculate the dominant axis in relation to the actual window width and height. The canvas will blow up to fill the screen without distorting the canvas contents and _getWidth()_ and _getHeight()_ will return the calculated dimensions. Note: the canvas container must have the correct CSS positioning to make it actually full screen (e.g. mind the margins and paddings of parent containers!)

Unless _stretchToFit_ was specified during construction of the Canvas, this method has to be invoked manually whenever the orientation/window size changes. Only call this manually when you desire to maintain this logic on your own terms.

```ts
dispose()
```

Invoking this method will clean up all listeners attached to the canvas and in turn invoke the disposal of all added children.

### Legacy Sprite class

#### constructor

```
zCanvas.sprite( options )
```

Will construct a new _zCanvas.sprite_ instance. The options argument is an Object that supports the following properties (all of which are optional except for _width_ and _height_):

```ts
{
     x: number,
     y: number,
     width: number,
     height: number,
     bitmap: Image|HTMLCanvasElement|string,
     collidable: boolean,
     interactive: boolean,
     mask: boolean,
     sheet: Array.<{ row: number, col: number, amount: number, fpt: 5, onComplete: Function }>,
     sheetTileWidth: number,
     sheetTileHeight: number
}
```

* _x_ and _y_ define the coordinates of the sprite (defaults to 0, 0) while required properties _width_ and _height_ describe the dimensions it occupies on the canvas.
* _bitmap_ can be either:
 
1. String (either base64 encoded image data, or URL to local Blob or remote file)
2. HTMLImageElement
3. HTMLCanvasElement

Not passing an bitmap will result in nothing being rendered on the canvas (unless you extend this sprite instance with custom _draw()_-logic (see below) and use it to draw graphics instead of rendering an image).

* _collidable_ indicates whether this sprite is elligible for collision checks (more on this later), this defaults to false
* _interactive_ indicates whether this sprite can receive pointer interaction events (also see _setInteractive()_, defaults to false)
* _mask_ can be set to true to use the pixel content of this sprite as a mask (will affect the underlying sprites)
* _sheet_ can be provided to use spritesheet based rendering for the sprites Bitmap. See [Spritesheet based animation](https://github.com/igorski/zCanvas/wiki/Spritesheet-based-animation) for more details
* _sheetTileWidth_ and _sheetTileHeight_ are required when _sheet_ is defined

#### public methods

```ts
getDraggable(): boolean
```

Query whether this sprite is draggable.

```ts
setDraggable( value: boolean, optionalKeepInBounds: boolean = false )
```

Toggle the draggable mode of this sprite. If boolean _value_ is true, this sprite listens to mouse / touch events and can be dragged as long as the mouse / touch pointer is held down. _optionalKeepInBounds_ is another boolean indicating whether this sprites must remain within the bounds of: either the _zCanvas.canvas_ or the manually set constraint (more on the constraint later), this prevents the sprite from being moved off-screen.

```ts
getX(): number
```

Returns the x-coordinate of the sprites bounding box.

```ts
setX( value: number )
```

Sets the x-coordinate (number) of the bounding box of the sprite.

```ts
getY(): number
```

Returns the y-coordinate (number) of the sprites bounding box.

```ts
setY( value: number )
```

Sets the y-coordinate (number) of the sprites bounding box.

```ts
getWidth(): number
```

Returns the width of the bounding box the sprite occupies on the canvas.

```ts
setWidth( value: number )
```

Sets the width (number) of the sprite. This will also adjust the existing x coordinate to keep the sprites center relative to the old width.

```ts
getHeight(): number
```

Returns the height of the bounding box the sprite occupies on the canvas.

```ts
setHeight( value: number )
```

Sets the height (number) of the sprite. This will also adjust the existing y coordinate to keep the sprites center relative to the old height.

```ts
getBounds(): { left: number, top: number, width: number, height: number }
```

Returns an Object describing the bounding box the sprite occupies on the canvas (contains properties "left" and "top" describing the x- and y-coordinate and properties "width" and "height" describing the width and height).

```ts
setBounds( left: number, top: number, width: number, height: number )
```

Sets the bounding box values of the sprite to given numerical values _left_, _top_, _width_ and _height_.

```ts
getInteractive(): boolean
```

Whether this sprite is interactive (e.g. will respond to user interactions such as mouse / touch events).

```ts
setInteractive( value: boolean )
```

Sets the interactive state of the sprite to _value_. When true, this sprite can respond to user interactions such as mouse / touch events.

```ts
update( timestamp: DOMHighResTimeStamp, framesSinceLastUpdate: number )
```

This is the method that is invoked by the _zCanvas.canvas_ render cycle just prior to calling the sprites _draw()_-method. This can be used to update the state and properties of the sprite (or its related model) prior to the next render cycle. The value _timestamp_ can be used for calculating properties that should change over time. Using this timestamp has the benefit that no expensive timeouts or intervallic methods have to be used and that your animations will be synced strictly to a clock, which is convenient when the application loses focus (for instance if the user switches tabs in the browser). A likely use case for this method is to update the location of a self-moving Object, or to check for collisions with other sprites and update the state accordingly (more on collision detection [here](https://github.com/igorski/zCanvas/wiki/Collision-detection)).

_framesSinceLastUpdate_ describes the amount of (requestAnimation)frames that have elapsed since the previous invocation of the `update()`-method. [This value might be of interest if you intend to use the `update()`-method to change the state of your (game) environment to adjust position / animation](https://github.com/igorski/zCanvas/wiki/Rendering-performance-and-throttled-updates).

(!) This method will NOT be invoked if zCanvas has been constructed with a custom _onUpdate_-handler specified.

```ts
draw( canvasContext: CanvasRenderingContext2D, viewport: object = null )
```

This is the method that will actually render the sprite onto the _zCanvas.canvas_ so we can actually see it on screen. This method shouldn't be invoked manually as it is invoked by the zCanvas' render cycle. The _canvasContext_ is a reference to the 2D-context of the canvas on which we can render the visual representation of the sprite, _viewport_ is a reference to the zCanvas viewport (when defined). By default, this method will render the contents of the sprites associated Bitmap at the sprites bounding box relative to the canvas / optional viewport position. If a spritesheet was defined for the sprite, this method will render the appropriate tile in the Bitmap.

```ts
insideBounds( x: number, y: number ): boolean
```

Verifies whether given coordinate is inside the Sprite bounds (comparing with the bounding box supplied by `getBounds()`). This is used internally by `handleInteraction()` to determine whether a Sprite should respond to an event. Can be overridden for custom logic, for instance when your sprite uses transformations during render.

```ts
collidesWith( anotherSprite: Sprite ): boolean
```

Queries whether the given _zCanvas.sprite_ _anotherSprite_ collides with this sprite-instance and returns a boolean value. This collision checks whether the bounding box of the given sprite overlaps the bounding box of this sprite. This is a fast operation and can suffice in most cases (e.g. shoot 'em up games). If however, one of either sprites has large transparent areas and you require maximum accuracy, it might be recommended to check collision at [the pixel level](https://github.com/igorski/zCanvas/wiki/Collision-detection).

```ts
getIntersection( anotherSprite ): { left: number, top: number, width: number, height: number }
```

If the sprite collides with given _anotherSprite_, this method will return a rectangle Object with numerical properties _left_, _top_, _width_ and _height_. These properties describe the intersection area where the collision between the two sprites occurs. If the sprites aren't colliding, _null_ is returned.

```ts
collidesWithEdge( anotherSprite: Sprite, edge: number ): boolean
```

A fast query to check whether the given _anotherSprite_ collides with an edge of this sprite. _edge_ is a number with one of four possible values:

* 0 : left
* 1 : above
* 2 : right
* 3 : below

which are relative to the edge of the current sprite instance. A use case for this method could be (in a game context) checking whether a character sprite is touching a floor sprite (by testing for edge 1, i.e. below the character sprite) and omit altering it's y-position (gravity causing it to "fall" when not touching any floor).

NOTE : this method is designed to work with the "_getChildrenUnderPoint()_"-method of the _Collision_ object, providing it with _anotherSprite_ that is outside of this range will lead to unexpected, inaccurate results.

```ts
getBitmap(): HTMLImageElement|HTMLCanvasElement
```

Retrieves the HTMLImageElement or HTMLCanvasElement that describes the sprites contents.

```ts
setBitmap( image: string|HTMLImageElement|HTMLCanvasElement, optionalNewWidth: number, optionalNewHeight: number ) : Promise
```

Updates / replaces the image contents of the sprite (for instance: to swap spritesheets). Like in the constructor, _image_ can be either a String, HTMLImageElement or HTMLCanvasElement. _optionalNewWidth_ and _optionalNewHeight_ are numerical values which can be supplied in case the bounding box dimensions of the sprite are to be altered to match the new image source. Note: this method is async when given _image_ is an Image element or String data source (as it needs to be resolved first to verify the actual dimensions). Use _async/await_ syntax in the case your code requires the bitmap to be ready (the zCanvas render routine will automatically update when the image has loaded).

```ts
setSheet( sheet: Array<Object>, width?: number, height?: number )
```

Updates / replace the sheet description of the sprite. Like in the constructor, _sheet_ is an Array of _{ row: number, col: number, amount: number, fpt: 5, onComplete: Function }_ objects. _width_ and _height_ describe the size of each individual tile within the sheet. When not provided, these default to the Sprite bounds. See [Spritesheet based animation](https://github.com/igorski/zCanvas/wiki/Spritesheet-based-animation) for more details.

```ts
switchAnimation( sheetIndex: number )
```

Switches the current animation that should be playing in this sprites spritesheet. Given number _sheetIndex_ defines the index in this sprites _sheet_-Array to use (also see [Spritesheet based animation](https://github.com/igorski/zCanvas/wiki/Spritesheet-based-animation))

```ts
setParent( anotherSprite: Sprite|Canvas )
```

Sets a reference to the parent sprite in case this sprite is stacked onto the display list of another sprite. Should never be invoked manually but is invoked automatically during _addChild()_ / _removeChild()_-operations.

```ts
getParent(): Sprite|Canvas
```

If the sprite is stacked onto the display list of another sprite, this returns the parent sprite. If the sprite was added directly onto the _zCanvas.canvas_ display list, it will return the canvas. If the sprite is not present on any display list, this will return _null_.

```ts
setCanvas( zCanvas: Canvas )
```

Stores a reference to the _zCanvas.canvas_ instance that will be rendering this sprite.

```ts
setConstraint( left: number, top: number, width: number, height: number )
```

A sprite can be constrained in its movement (when dragging) to ensure it remains within desired boundaries. A parent constraint specifies the boundaries of this sprites "container". this constraint will by default be equal to the _zCanvas.canvas_ dimensions (when _setCanvas()_ is invoked) but this method can be invoked to override it to a custom Rectangle where numerical values _aLeft_ and _aTop_ describe its x- and y-coordinates and _aWidth_ and _aHeight_ describe its dimensions.

```ts
getConstraint(): { left: number, top: number, width: number, height: number }
```

Returns the constraint the sprite is bound to. Returns an Object with numerical properties _left_, _top_, _width_ and _height_.

```ts
addChild( childSprite: Sprite ): Sprite
```

This will append given sprite _childSprite_ to the display list of this sprite. As such, the visual representation of the given child sprite will be rendered onto the canvas. This method returns the sprite given _aChildSprite_ was appended to for chaining purposes.

```ts
removeChild( childSprite: Sprite ): Sprite
```

Will remove given sprite _ childSprite_ from the display list of the sprite (if it was present). This method returns the removed child.

```ts
getChildAt( index: number ): Sprite
```

Will retrieve a sprite from the display list at the given index number.

```ts
removeChildAt( index: number ): Sprite
```

Will remove a sprite at the given index number from the display list. This method will returned the removed sprite (for chaining purposes).

```ts
numChildren(): number
```

Will return the amount of children present on this sprites display list.

```ts
contains( childSprite: Sprite ): boolean
```

Whether the given sprite is present on this sprites display list.

```ts
dispose()
```

Invoking this method will remove this sprite from its parents display list, clean up this sprites display list as well as recursively invoke the disposal of all its children.

#### event handlers

These are invoked by the _zCanvas.canvas_ when applicable (for instance "_handleMove()_" is invoked when the draggable state of the sprite is set to true). As such you don't have to add custom event listeners to a sprite, but can override these methods in your sprite instances / deriving classes.

```ts
handlePress( x: number, y: number )
```

Invoked when the user clicks / touches this sprite. This should be seen as a "down" handler. x and y describe the coordinates of the pointer during the interaction.

```ts
handleRelease( x: number, y: number )
```

Invoked when the user releases the click / touch of this sprite. This should be seen as a "up" handler. x and y describe the coordinates of the pointer during the interaction.

```ts
handleClick()
```

Invoked when the user clicks / taps this sprite. This indicates press and release have followed each other within a 250 ms window.

```ts
handleMove( x: number, y: number )
```

Invoked when the user moves the mouse / touch pointer when the pointer is held down (i.e. "_handleRelease()_" hasn't fired) and the sprite is draggable. x and y correspond the coordinates of the pointer. When bounds or constraints have been imposed the default behaviour of this method will ensure the sprite remains within the visible area of the zCanvas. You're likely not going to override this unless you really know what it is you want to achieve ;)

```ts
handleInteraction( x: number, y: number, event: Event )
```

Invoked by _zCanvas.canvas_ whenever the user interacts with the canvas, this method basically performs internal checks to see whether the user interaction applies to this sprite (for instance : to start dragging). This method is only to be overridden when you need very custom behaviour in your sprite. In most cases, it will suffice to override the above handlers instead.

#### public properties

```ts
collidable: boolean
```

boolean indicating whether this sprite can collide with other sprites (will be queried by collision detection routines).

```ts
isDragging: boolean
```

boolean indicating whether this sprite is currently being dragged.

```ts
hover: boolean
```

boolean indicating whether the user is currently hovering over this sprite, note this DOES NOT mean the user is dragging (see protected property _dragging_) this value will ALWAYS be false if the sprite is not interactive (or when using the library on a touchscreen).

```ts
canvas: Canvas
```

A reference to the _zCanvas.canvas_ containing the sprite. If the sprite is not present on a display list (either of the _zCanvas.canvas_ or on another sprite that is present on the canvas) this will be _null_.

```ts
last?: Sprite
next?: Sprite
```

Are references to other sprite present on this sprites _canvas_. These are appended automatically when using the _addChild()_ and _removeChild()_-methods and function as a linked list for extra speed during rendering.

#### protected methods

These are used internally:

```ts
updateAnimation( framesSinceLastRender: number )
```

If the sprite has a spritesheet, this is invoked by the _update()_-method prior to rendering the sprites contents (using _draw()_). This method will verify whether to step between the individual tiles in a spritesheet.

```ts
drawOutline( canvasContext: CanvasRenderingContext2D )
```

Can be used for debugging purposes. This draws an outline (representing the sprites bounding box) onto the given _canvasContext_ (is the 2d context of a HTMLCanvasElement).

### Legacy Collision class

zCanvas.collision is a helper Object that provides convenience methods to resolve collisions between sprite Objects.

#### Using collision

Collision is an Object with the following methods:

```ts
Collision.pixelCollision(
    sprite1: Sprite,
    sprite2: Sprite,
    optionalReturnAsCoordinate?: boolean = false
): boolean|{x: number, y: number}
```

The most accurate form of collision detection: by checking at the pixel level whether pixels of two different Objects occupy the same space. It is also the most _expensive_ form of collision detection, while the method has been optimized to use as little CPU resources as possible, it does add up (check [Collision detection](https://github.com/igorski/zCanvas/wiki/Collision-detection) to determine whether this method is the one that suits your needs. Also read below on how to use caching within the Collision helper.

Given _sprite1_ and _sprite2_ should both be instances of _zCanvas.sprite_. This method will calculate whether the current position of both sprites causes a collision between the pixels of both sprites Bitmaps (can be transparent PNG's). Boolean value _optionalReturnAsCoordinate_ is optional (defaults to false). When false, this method will return a boolean value true/false to indicate whether a collision has occurred, when true this method will return an Object with numerical properties _x_ and _y_ which determine at what offset (relative to _sprite1_'s bounding box) the pixel collision has occurred. This can be used to accurately resolve your collisions (for instance for platform games, see demo1 listed in the README file).

Note: this method first checks whether the given sprites actually intersect at the bounding box level. If this is false, all pixel walking calculations are omitted (as the end result would be the same: _no collision_).

```ts
Collision.getPixelArray(
    sprite: Sprite,
    rect: { left: number, top: number, width: number, height: number },
    pixels: Array<number>
)
```

Used internally by the _pixelCollision_-method to retrieve an Array of pixels for given _zCanvas.sprite_ instance _sprite_. The pixels are not created from the entirety of given sprites Bitmap, but only for the area described in rectangle (Object w/ numerical values _left_, _top_, _width_ and _height_). This can be used to more efficiently check collisions if only a small area of a sprites Bitmap is affected. Given _pixels_ array will be sized and populated with the appropriate content (this allows pooling of the same Array instance to prevent garbage collection overhead)

```ts
Collision.getChildrenUnderPoint(
    spriteList: Array<Sprite>,
    x: number,
    y: number,
    width: number,
    height: number,
    optionalOnlyCollidables?: boolean = false
)
```

This method will return an array of _zCanvas.sprite_-Objects that collide at the given coordinate for the given size. _spriteList_ should be an Array of zCanvas.sprite-Objects (such as those returned from the _getChildren()_-method of both the _zCanvas.canvas_ and _zCanvas.sprite_ objects). _x_, _y_, _width_ and _height_ values are all numbers and relative to the canvas pane. _optionalOnlyCollidables_ is an optional boolean (defaults to false), when only collidables are requested, the result will only contain the sprites that are registered to be collidable (this will for instance prevent background images from appearing in the result).

#### Caching

By default, pixel collisions will extrapolate pixel arrays (ImageData) from Sprite Bitmaps for each invocation of `pixelCollision()`. While this is automatically managed for you, it comes at the expense of requires more from the CPU upon collision detection.

This can be fine in the case you only want to detect pixel perfect collisions infrequently (for instance after releasing a dragged Sprite). If however you expect to be calling the collision tests frequently for the same object (for instance: on every frame within a game loop), you can benefit from caching. This implies you must manually control the cache Object lifetime, but the performance gains will be large (though it will consume memory instead of CPU instead). Consider this for instance for collidable terrain in a platform game.

```ts
Collision.cache( bitmap: HTMLImageElement|HTMLCanvasElement ): Promise<boolean>
```

Create a pixel array cache for given bitmap. This bitmap can be specified as the source bitmap for a Sprite (or even be shared among several sprites as you can pool the same image).

```ts
Collision.hasCache( bitmap: HTMLImageElement|HTMLCanvasElement ): boolean
```

Tests whether the Collision utility already has a cached pixel array for given bitmap

```ts
Collision.clearCache( bitmap: HTMLImageElement|HTMLCanvasElement ): boolean
```

Clears the cached pixel array for given bitmap and frees memory. This can be invoked whenever the sprites using the source bitmap are no longer needed in your application.

### Creating _zCanvas.canvas_ / _zCanvas.sprite_ extensions

Both canvas and sprite are class instances which come with an "_extend()_"-method that allows you to instantly inherit their prototype into your own custom functions.

#### How to:

Using _ES5_:

```js
var betterSprite = function( options ) {
    betterSprite.super( this, "constructor", options );
};
zCanvas.sprite.extend( betterSprite );
```

Using _ES6 classes_:

```js
import { sprite } from "zcanvas";
class betterSprite extends sprite {
    constructor( options ) {
        super( options );
    }
}
```

```js
new betterSprite() instanceof zCanvas.sprite; // === true
```

### Overriding methods

Is easy using _ES6 classes_:

```js
class betterSprite extends sprite {
    setX( x ) {
        // custom stuff here...
        super.setX( x ); // call original implementation
    }
}
```

And not that bad in _ES5_ either:

```js
betterSprite.prototype.setX = function( x ) {
    // custom stuff here...
    betterSprite.super( this, "setX", x ); // call original implementation
};
```

Each instance extended using _zCanvas.canvas|sprite.extend()_ will have a _super()_-method available to itself. The method signature is like so:

```
InheritingPrototypeName.super( instanceRef, functionName, var_args... )
```

Where _instanceRef_ is the reference to the sprite/canvas instance calling the function (is likely to be "_this_" in most cases). _fuctionName_ describes the name of the function to call while _var_args_ is an optional list of comma separated values that are supplied as the arguments to the _functionName_ that is being called. Note: to call the constructor specify "_constructor_" as the _functionName_ (as seen in the example above).

The _extend_-method is also available in each extended _zCanvas.canvas|sprite_ prototypes, the following code as such works:

```js
function betterSprite( options ) {
    betterSprite.super( this, "constructor", options );
}
zCanvas.sprite.extend( betterSprite );

function evenBetterSprite( options ) {
    evenBetterSprite.super( this, "constructor", options );
}
betterSprite.extend( evenBetterSprite );

evenBetterSprite instanceof zCanvas.sprite; // === true
evenBetterSprite instanceof betterSprite;   // === true
```

## Example

Using _ES6 classes_:

```js
import { sprite } from "zcanvas";
class betterSprite extends sprite {
    constructor( name, options ) {
        super( options );
        this._name = name; // behaviour unique to "betterSprite"
    }

    setX( value ) {
        // something silly, but unique to this "betterSprite"
        const delta = this.getX() - value;
        this.setY( this.getY() + delta );
        // calls the original "setX"-method of the zCanvas.sprite base class
        super.setX( value );
    }
}
```
Using _ES5_:

```js
function betterSprite( name, options ) {
    betterSprite.super( this, "constructor", options );
    this._name = name; // behaviour unique to "betterSprite"

    this.setX = function( value ) {
        // something silly, but unique to this "betterSprite"
        var delta = this.getX() - value;
        this.setY( this.getY() + delta );
        // calls the original "setX"-method of the zCanvas.sprite prototype
        betterSprite.super( this, "setX", value );
    }
}
betterSprite.extends( zCanvas.sprite );
```