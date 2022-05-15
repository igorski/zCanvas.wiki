# zCanvas.sprite

### constructor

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

### public methods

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

NOTE : this method is designed to work with the "_getChildrenUnderPoint()_"-method of the _zCanvas.canvas_, providing it with _anotherSprite_ that is outside of this range will lead to unexpected, inaccurate results.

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

### event handlers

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

### public properties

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

### protected methods

These are used internally:

```ts
updateAnimation( framesSinceLastRender: number )
```

If the sprite has a spritesheet, this is invoked by the _update()_-method prior to rendering the sprites contents (using _draw()_). This method will verify whether to step between the individual tiles in a spritesheet.

```ts
drawOutline( canvasContext: CanvasRenderingContext2D )
```

Can be used for debugging purposes. This draws an outline (representing the sprites bounding box) onto the given _canvasContext_ (is the 2d context of a HTMLCanvasElement).