# zCanvas.canvas

The core actor of the zCanvas library. Creating an instance of _zCanvas.canvas()_ creates a HTMLCanvasElement that can be inserted into your document to render your graphics. The _zCanvas.canvas_ object then acts as an API to interact with the canvas, add Sprites, etc.

### constructor

    zCanvas.canvas( options )

Constructs a new zCanvas.canvas-instance. The _options_ argument is an Object that supports the following properties (all of which are _optional_):

```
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
* _stretchToFit_ specifies whether or not the canvas should stretch to fill the window width (defaults to false), this will always rescale on window resize / orientation change. See _stretchToFit()_.
* _preventEventBubbling_ specifies whether the canvas should prevent events to bubble down (defaults to false)
* _parentElement_ is a DOM Element that be the container of the generated canvas element. When null during construction, _insertInPage()_ must be invoked.
* _onUpdate_ is a function that will be called prior to rendering all sprites. This function can be used to synchronize a Sprite with its model, for instance in a game loop (also see _Sprite.update()_).
* _viewport_ is an Object describing the optional viewport dimensions (see _setViewport()_ or [Rendering large content within a fixed viewport](https://github.com/igorski/zCanvas/wiki/Rendering-large-content-within-a-fixed-viewport)).
* _handler_ is a Function which is invoked on certain state changes (e.g. viewport positioning) which can be used to sync zCanvas state externally.
* _debug_ is a boolean that specifies whether or not all sprites should render their bounding box for debugging purposes.

### public methods

```
insertInPage( container )
```

Will add the canvas into the HTML page by appending its generated HTMLCanvasElement into the supplied container (which is a DOM node / HTML Element). This will make the canvas actually visible on-screen ;-)

```
getElement()
```

Will return the <canvas>-element which will render the contents of zCanvas in the DOM. This element is created upon construction of a new zCanvas.canvas instance and can be appended to your page by using  _node.appendChild( zCanvasInstance.getElement() );_ where node is a HTMLElement (use of _insertInPage()_ is recommended).

```
preventEventBubbling( value )
```

Where _value_ is a boolean stating whether or not all DOM interaction events that have been captured by the canvas should prevent their default behaviour and stop their propagation (this is false upon construction).

```
addChild( aChildSprite )
```

This will append the given sprite (an instance of _zCanvas.sprite_) to the display list of the canvas. As such, the visual representation of the sprite will be rendered on the screen. This function returns a reference to the zCanvas.canvas-instance the sprite was added to (allowing you to chain operations).

```
removeChild( aChildSprite )
```

Will remove the given sprite from the display list of the canvas (if it was present). Given Sprite _aChildSprite_ is returned.

```
getChildAt( index )
```

Will retrieve the sprite from the display list at the given index number.

```
removeChildAt( index )
```

Will remove a sprite at the given index number from the display list.

```
numChildren()
```

Will return the amount of children present on the canvas' display list. Note this will NOT return the amount of children present within the child sprites individual display lists.

```
getChildren()
```

Will return an array of Sprite-Objects that are present at the lowest level of the canvas' display list.

```
contains( aChildSprite )
```

Will return a boolean indicating whether the given sprite is present on the canvas' display list.

```
invalidate()
```

If the canvas isn't animatable (and as such doesn't render upon each _requestAnimationFrame_) this method should be invoked whenever the state of the canvas has changed (e.g. _when the visual contents should change_). This method will invoke a new render request which updates the visual contents of the zCanvas. This method is proxied and will wait for the next _requestAnimationFrame_ before updating, as such repeated invocations of this method will only execute the resulting render once (when the animation frame callback fires) and not repeatedly for each invocation. Note: when adding/removing children to/from the canvas this method is called automatically.

```
getFrameRate()
```

Will return the frame rate of the canvas instance.

```
getRenderInterval()
```

Will return the time (in milliseconds) between each frame at the current canvas framerate. This can be queried by Sprites in case they require perfectly timed behaviour (NEVER use setTimeout or setInterval as zCanvas' render loop is strictly timed and the only indiciation your need for calculating elapsed time!).

```
setSmoothing( value )
```

Toggle the smoothing of the Canvas' contents. For pixel art-type graphics, setting the smoothing to false will yield crisper results. Setting it to true will result in the Canvas contents be anti-aliased (better for photographic content). By default smoothing is enabled.

```
getWidth()
```

Retrieves the width of the canvas.

```
getHeight()
```

Retrieves the height of the canvas.

```
setDimensions( width, height )
```

Updates the dimensions of the canvas to match the given width and height.

```
setViewport( width, height )
panViewport( x, y, broadcast )
```

Define the optional viewport in which the Canvas contents will be rendered. The viewport is defined as a bounding box. When no defined, the Canvas is rendered in its entiriety. See [Rendering large content within a fixed viewport](https://github.com/igorski/zCanvas/wiki/Rendering-large-content-within-a-fixed-viewport).

```
setBackgroundColor( value )
```

Sets a background color for the canvas. Given value (string) can be either hexadecimal (e.g. _#FF0000_) or RGBA (e.g. _rgba(255,0,0,1)_). By default zCanvas is constructed with a transparent background.

```
isAnimatable()
```

Returns whether the zCanvas is animatable (when false, the zCanvas will require manual rendering when changing its visual contents by invoking the _invalidate()_-method directly or via addition/removal of children in the display list).

```
setAnimatable( value )
```

Sets the animatable state to boolean _value_. When true, the canvas will now render on each _requestAnimationFrame_. When false, only when _invalidate()_ is invoker either directly or via addition/removal of children in the display list).

```
drawImage( imageSource, x, y, width, height, optSourceX, optSourceY, optSourceWidth, optSourceHeight )
```

A safe method to draw the contents of given HTMLImageElement _imageSource_ onto the Canvas in that this method sanitizes all values to ensure no IndexSizeErrors occur (e.g. when image dimensions are 0 or negative / clipped contents exceed the canvas size / source clipping region exceeds image dimensions). In other words: a fail safe method to resolve a bigger problem in your code ;) _x_ and _y_ define the destination coordinate of the image, _width_ and _height_ define the destination size of the image.

The remaining arguments are optional and should be used when you want to render only a specific part of given source image (as opposed to rendering the entire image). _aOptSourceX_ and _aOptSourceY_ define this alternative rectangle's coordinate (relative to the contents of _imageSource_) and _aOptSourceWidth_ and _aOptSourceHeight_ define the dimensions of the alternative rectangle (relative to the contents of _imageSource_).

```
scale( xFactor, yFactor )
```

Scale the contents of the canvas by given factors (_yFactor_ will default to match _xFactor_ when not specified). This can be used to create a full-screen canvas where the content is in fact at a smaller scale (for instance: for a pixel art type game you can afford to have the canvas be at a low resolution and use this method to fill the screen - you might want to disable smoothing there for crisp results -).

```
stretchToFit( value, optMaintainAspectRatio )
```

Given boolean _value_ indicates whether the canvas should stretch to fit the available window dimensions. When true the _width_ defined in the constructor/_setDimensions()_ is taken as the dominant dimension. The canvas will blow up to fit given width in the available window width, when _optMaintainAspectRatio_ is set to true (defaults to false) the canvas height will be scaled by ratio to avoid distortion of content. Note: the canvas container must have the correct CSS positioning to make it actually full screen (e.g. mind the margins and paddings of parent containers!)

Unless _stretchToFit_ was specified during construction of the Canvas, this method has to be invoked manually whenever the orientation/window size changes. Only call this manually when you desire to maintain this logic on your own terms.

```
dispose()
```

Invoking this method will clean up all listeners attached to the canvas and in turn invoke the disposal of all added children.