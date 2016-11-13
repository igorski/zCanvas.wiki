This page documents the API available for zCanvas and zSprite-usage. First up an explanation : a **zCanvas** is basically a wrapper for the HTML5 canvas-element. Creating an instance of a zCanvas will create a new canvas-element which must be appended to your document manually (see public methods below).

A zCanvas is the parent container of **zSprites**. A zSprite can be seen as a "drawable", in other words : an object that has a visual representation. This can be a photo or graphic, or in the context of a game, a bullet, character, etc. zSprites are _children_ of the zCanvas in a concept known as a display list. A zSprite is _only visible_ when it is present on the display list of the zCanvas. zSprites that are added before other sprites (and thus are at a lower index in the display list hierarchy) are visible BELOW the zSprites that are at a higher index to provide a convenient layering system. zSprites can also contain other zSprites, as such they have an internal display list, this allows you to interact with the parent sprite, and have the resulting actions (such as dragging) delegate to the sprites within its own display list.

User interactions (such as mouse actions or touch events) are monitored by the zCanvas. If an action applies to a sprite (for instance if the user presses the canvas and moves the cursor across, the zCanvas will check whether a sprite is present at the coordinate of the action and delegate the movement to the sprite (for instance to update the sprite's coordinates according to the pointer movement). User actions are NOT assigned by adding listeners to sprites, but by overriding the event handling methods of these (see below). This seems cumbersome, but greatly reduces overhead on the CPU by unnecessarily attaching listeners to the canvas, which is also silly as the sprites aren't actual "HTML objects" but merely pixels on the canvas.

For additional interactions (for instance checking for collisions between objects, or pixel walking for extreme precision in collision detection) see the additional pages in this Wiki. 

## zCanvas

### constructor

    zCanvas( width, height, optionalAnimatable, optionalFrameRate, optionalUpdateHandler )

Constructs a new zCanvas-instance. _width_ and _height_ define the dimensions as numbers. _optionalAnimatable_ is an optional boolean value (which defaults to false) that indicates whether the canvas will redraw its contents constantly (when true) or require the user to invoke a render manually. When creating visual content within the context of a render/game loop you'd likely want this to be true. _optionalFrameRate_ defines the frame rate of the canvas, this will default to 60 and is only applicable if the canvas is animateable. _optionalUpdateHandler_ is an optional function that will be called prior to rendering all zSprites. This function can be used to synchronize a zSprite with its model, for instance in a game loop. See _zSprite.update()_.

### "public" methods

    insertInPage( container )

Will add the zCanvas into the HTML page by appending its canvas-element into the supplied container (which is a DOM node / HTML Element). This will make the canvas actually visible on-screen ;-)

    preventEventBubbling( value )

Where _value_ is a boolean stating whether or not all DOM interaction events that have been captured by the zCanvas should prevent their default behaviour and stop their propagation (this is false upon construction).

    getElement()

Will return the <canvas>-element which will render the contents of the zCanvas in the DOM. This element is created upon construction of a new zCanvas and can be appended to your page by using 
_node.appendChild( zCanvasInstance.getElement() );_ where node is a HTMLElement.

    addChild( aChildSprite )

This will append the given sprite (an instance of _zSprite_) to the display list of the zCanvas. As such, the visual representation of the sprite will be rendered onto the canvas. This function returns the reference to the zCanvas the child is added to. As such you can chain operations.

    removeChild( aChildSprite )

Will remove the given sprite from the display list of the zCanvas (if it was present). Given zSprite _aChildSprite_ is returned.

    getChildAt( index )

Will retrieve a sprite from the display list at the given index number.

    removeChildAt( index )

Will remove a sprite at the given index number from the display list.

    invalidate()

If the zCanvas isn't animatable (and as such doesn't render upon each _requestAnimationFrame_) this method should be invoked whenever the state of the zCanvas has changed (e.g. _when the visual contents should change_). This method will invoke a new render request which updates the visual contents of the zCanvas. This method is proxied and will wait for the next _requestAnimationFrame_ before updating, as such repeated invocations of this method will only execute the resulting render once (when the animation frame callback fires) and not repeatedly for each invocation.

    getChildren()

Will return an array of zSprite-Object that are present at the lowest level of the zCanvas' display list.

    getChildrenUnderPoint( x, y, width, height, optionalOnlyCollidables )

Will return an array of zSprite-Objects that are present at the given coordinate and rectangle. This can be used in conjunction with the zSprite _collideWith_-method for fast collision detection. x, y, width and height values are all numbers and relative to the zCanvas pane. optionalOnlyCollidables is an optional boolean (defaults to false). When only collidables are requested, the result will only contain the zSprites that are registered to be collidable (this will prevent background images from appearing in the result). 

    numChildren()

Will return the amount of children present on the zCanvas display list. Note this will NOT return the amount of children present within the zSprites' individual display lists.

    contains( aChildSprite )

Will return a boolean indicating whether the given sprite is present on the zCanvas' display list.

    getFrameRate()

Will return the frame rate of the zCanvas.

    getRenderInterval()

Will return the time (in milliseconds) between each frame at the current zCanvas framerate. This can be queried by zSprites in case they require perfectly timed behaviour (NEVER use setTimeout or setInterval as the zCanvas' render loop is strictly timed and the only indiciation your need for calculating elapsed time!).

    setSmoothing( value )

Toggle the smoothing of the Canvas' contents. For pixel art-type graphics, setting the smoothing to false will yield crisper results. Setting it to true will result in the Canvas contents be anti-aliased (better for photographic content). By default smoothing is enabled.

    getWidth()

Retrieves the width of the canvas

    getHeight()

Retrieves the height of the canvas

    setDimensions( width, height )

Updates the dimensions of the canvas to match the given width and height.

    setBackgroundColor( value )

Sets a background color for the zCanvas. Given value (string) can be either hexadecimal (e.g. _#FF0000_) or RGBA (e.g. _rgba(255,0,0,1)_). By default zCanvas is constructed with a transparent background.

    isAnimatable()

Returns whether the zCanvas is animatable (when false, the zCanvas will require manual rendering when changing its visual contents by invoking the _invalidate()_-method directly or via addition/removal of children in the display list).

    setAnimatable( value )

Sets the animatable state to boolean _value_. When true, the zCanvas will now render on each animationFrame. When false, only when _invalidate()_ is invoker either directly or via addition/removal of children in the display list).

    checkCollision( aSprite, optRedValue, optGreenValue, optBlueValue, optAlphaValue, optX, optY, optWidth, optHeight )

Pixel perfect collision detection that functions by walking the image contents. Have your zSprites query this method in case your application requires high precision for collision detection. This works by evaluating pixel colors, as such you must be sure the only time these colors occur onscreen, is to draw the sprite you want to test for (i.e. make sure only walls and floors are pure green, and only bullets are pure red, for instance).

aSprite is the sprite you want to test collisions for. optRedValue, optGreenValue, optBlueValue and optAlphaValue are all optional numerical values in the RGBA spectrum (values between 0 - 255). When not requiring the test of certain colors, these values can be nulled. (i.e. if you only want to check for R value 255 at an alpha value of 255, you can null aGreenValue and aBlueValue to speed up the algorithm). optX and optY are optional coordinates (relative to the canvas) where the check should occur, this defaults to the current x- and y-coordinate of the given sprite. optWidth and optHeight will define the rectangle size of the pixel area, these will default to 1 (essentially resulting in checking one pixel to the left and right and above and below the given sprite). You can increase the optWidth and optHeight values to make the collision threshold less strict.

This method will return one of four possible numbers. 0 indicates no collision occurred, 1 will indicate a horizontal collision, 2 will indicate a vertical collision while 3 will indicate a collision was detected on both the horizontal and vertical axis.

    dispose()

Inherited from the zCanvas' Disposable-prototype. Invoking this method will clean up all listeners attached to the canvas and in turn invoke the disposal of all added children.

## zSprite

### constructor

    zSprite( x, y, width, height, optionalImage, optionalIsCollidable, optionalMask )

Will construct a new ZSprite-instance. _x_ and _y_ define the coordinates of the sprite while _width_ and _height_ describe the dimensions it occupies on the zCanvas. _optionalImage_ can be either an HTMLImageElement or a base64-encoded string of image data. All formats that are supported by HTML (i.e. .jpg, .gif, .png) are supported. Not passing an image will result in nothing being rendered on the zCanvas (unless you extend this zSprite with custom draw logic (see below) and use it to draw graphics instead of rendering an image). Option boolean value _optionalIsCollidable_ indicates whether this zSprite is elligible for collision checks (more on this later), this defaults to false. Optional boolean value _optionalMask_ can be set to true to use the pixel content of this zSprite as a mask (will affect the underlying zSprites). 

### "public" methods

    setDraggable( value, optionalKeepInBounds )

Toggle the draggable mode of this sprite. If boolean value is true, this sprite receives to mouse / touch events and can be dragged as long as the mouse / touch pointer is held down. optionalKeepInBounds is another boolean indicating whether this zSprite must remain within the bounds of either the zCanvas or the manually set constraint (more on the constraint later), this prevents the zSprite from being moved off-screen.

    getX()

Returns the x-coordinate (number) of the zSprite.

    setX( value )

Sets the x-coordinate (number) of the zSprite.

    getY()

Returns the y-coordinate (number) of the zSprite.

    setY( value )

Sets the y-coordinate (number) of the zSprite.

    getWidth()

Returns the width the zSprite occupies on the zCanvas.

    setWidth( value )

Sets the width (number) of the zSprite. This will also adjust the existing x coordinate to keep the sprites center relative to the old width.

    getHeight()

Returns the height the zSprite occupies on the zCanvas.

    setHeight( value )

Sets the height (number) of the zSprite. This will also adjust the existing y coordinate to keep the sprites center relative to the old height.

    getBounds()

Returns an Object describing the bounding box the zSprite occupies on the zCanvas (contains properties "left" and "top" describing the x- and y-coordinate and properties "width" and "height" describing the width and height).

    getInteractive()

Returns a boolean indicating whether this zSprite is interactive (e.g. will respond to user interactions such as mouse / touch events).

    setInteractive( value )

Sets the interactive state of the zSprite to value. When true, this sprite can respond to user interactions such as mouse / touch events.

    update( timestamp )

This is the method that is invoked by the zCanvas prior to calling the draw-method and can be used to update the state and properties of the zSprite for the next render cycle. The timestamp can be used for calculating properties that should change over time. Using this timestamp has the benefit that no expensive timeouts or intervallic methods have to be used and that your animations will be synced strictly to a clock, which is convenient when the application loses focus (for instance if the user switches tabs in the browser). A likely use case for this method is to update the location of a self-moving Object, or to check for collisions with other zSprites and update the state accordingly (more on collision detection [here](https://github.com/igorski/zCanvas/wiki/Collision-detection)).

(!) This method will NOT be invoked if zCanvas has been constructed with a custom update handler specified.

    updatePosition( aXPosition, aYPosition )

Updates the position of this Sprite, where methods _setX()_ and _setY()_ operate directly on the Sprites coordinates, this method validates the requested coordinates against the defined constraints of this Sprite to ensure it remains within bounds.

    draw( canvasContext )

This is the method that will actually render the zSprite onto the zCanvas so we can actually see it on screen. This method shouldn't be invoked manually as it is invoked by the zCanvas' render cycle. The canvasContext is a reference to the 2D context of the zCanvas on which we can render the visual representation of the zSprite.

    collidesWith( anotherZSprite )

Queries whether the given other zSprite collides with this zSprite-instance, returns a boolean true/false value. This collision checks whether the bounding box of the given sprite overlaps the bounding box of this sprite. If one of either sprites has large transparent areas and you require maximum accuracy, it might be recommend to check collision at [the pixel level](https://github.com/igorski/zCanvas/wiki/Collision-detection).

    collidesWithEdge( anotherZSprite, edge )

A fast query to check whether the given other zSprite collides with an edge of this zSprite-instance. Returns boolean true/false. Edge is a number with one of four possible values:

* 0 : left
* 1 : above
* 2 : right
* 3 : below

which are relative to the edge of the current zSprite instance. A use case for this method could be (in a game context) checking whether a character zSprite is touching a floor zSprite (by testing for edge 1, i.e. below the character sprite) and omit altering it's y-position (gravity causing it to "fall" when not touching any floor).

NOTE : this method is designed to work with the "getChildrenUnderPoint"-method of the zCanvas, providing it with anotherZSprite that is outside of this range will lead to unexpected, inaccurate results.

    updateImage( imageSource, optionalNewWidth, optionalNewHeight )

Updates / replaces the image contents of the zSprite. imageSource can be either an HTMLImageElement or a base64-encoded string of image data. optionalNewWidth and optionalNewHeight can be given in case the dimensions of the zSprite are to be altered to match the new image source.

    setParent( anotherZSprite )

Sets a reference to the parent sprite in case this zSprite is stacked onto the display list of another zSprite. Should never be invoked manually but is invoked automatically during addChild / removeChild-operations.

    getParent()

Retrieves the zSprite this sprite is stacked on to or the zCanvas if the sprite is a direct child of the zCanvas display list.

    setCanvas( zCanvas )

Stores a reference to the zCanvas that will be rendering this sprite (inside property _canvas_).

    setParentConstraint( aLeft, aTop, aWidth, aHeight )

A zSprite can be constrained in its movement (when dragging) to ensure it remains within desired boundaries. A parent constraint specifies the boundaries of this zSprites "container" which can be used when dragging this sprite within boundaries. this constraint will by default be equal to the zCanvas' dimensions (when _setCanvas()_ is invoked) but this method can be invoked to override it to a custom Rectangle where _aLeft_ and _aTop_ describe its x- and y-coordinates and _aWidth_ and _aHeight_ describe its dimensions.

    getParentConstraint()

Returns the constraint the zSprite is bound to. Returns an Object with properties _left_, _top_, _width_ and _height_.

    addChild( aChildSprite )

This will append the given sprite  to the display list of this zSprite. As such, the visual representation of the given child sprite will be rendered onto the canvas. This method returns the zSprite the given _aChildSprite_ is appended to for chaining purposes.

    removeChild( aChildSprite )

Will remove the given sprite from the display list of the zSprite (if it was present). This method returns the removed child.

    getChildAt( index )

Will retrieve a sprite from the display list at the given index number.

    removeChildAt( index )

Will remove a sprite at the given index number from the display list. This method will returned the removed zSprite for chaining purposes.

    numChildren()

Will return the amount of children present on this zSprites display list.

    contains( aChildSprite )

Will return a boolean indicating whether the given sprite is present on the zSprites display list.

    dispose()

Inherited from the zSprite' Disposable-prototype. Invoking this method will also invoke the disposal of all added children. For custom cleanups the "protected" _disposeInternal_-method should be overridden (for instance if your zSprites references other objects who would otherwise remain in memory, i.e. with listeners).

### event handlers

These are invoked by the zCanvas when applicable (for instance "handleMove" is invoked when the draggable state of the zSprite is set to true). As such you don't have to add custom event listeners to a zSprite, but can override these methods in your zSprite instances / deriving classes.

    handlePress( x, y )

Invoked when the user clicks / touches this sprite. This should be seen as a "down" handler. x and y describe the coordinates of the pointer during the interaction.

    handleRelease( x, y )

Invoked when the user releases the click / touch of this sprite. This should be seen as a "up" handler. x and y describe the coordinates of the pointer during the interaction.

    handleClick()

Invoked when the user clicks / taps this sprite. This indicates press and release have followed eachother within a 250 ms window.

    handleMove( x, y )

Invoked when the user moves the mouse / touch pointer when the pointer is held down (i.e. "handleRelease" hasn't fired) and the sprite is draggable. x and y correspond the coordinates of the pointer. When bounds or constraints have been imposed the default behaviour of this method will ensure the sprite remains within the visible area of the zCanvas. You're likely not going to override this unless you really know what it is you want to achieve ;)

    handleInteraction( x, y, event )

Invoked by the zCanvas whenever the user interacts with the canvas, this method basically performs internal checks to see whether the user interaction applies to this zSprite (for instance : to start dragging). This method is only to be overridden when you need very custom behaviour in your zSprite. In most cases, it will suffice to override the above handlers instead.

### "public" properties

    collidable

boolean indicating whether this zSprite can collide (will be queried by collision detection routines).

    isDragging

boolean indicating whether this zSprite is currently being dragged.

    hover

boolean indicating whether the user is currently hovering over this Sprite, note this DOES NOT mean the user is dragging (see protected property _dragging_) this value will ALWAYS be false if the zSprite is not interactive (or when using the library on a touchscreen).

    canvas

A reference to the zCanvas. If the zSprite is not present on a display list (either of the zCanvas or on another zSprite that is present on the zCanvas) this will be null.

    last
    next

Are references to other zSprites present on this Sprites _canvas_. These are appended automatically when using the _addChild()_ and _removeChild()_-methods and function as a linked list for extra speed during rendering.

### "protected methods"

These should be used internally:

    createImageFromSource( base64source )

This method will creates a drawable image from the supplied (string) base64 image source. Uses an internal loader to overcome invalid Canvas drawing states.

    drawOutline( canvasContext )

Can be used for debugging purposes. This draws an outline (representing the sprites bounding box) onto the given _canvasContext_ (is the 2d context of a HTMLCanvasElement).

## Creating zCanvas / zSprite extensions

Both zCanvas and zSprite comes with an "extend()"-method that allows you to instantly inherit the zCanvas/zSprite prototype into your own custom functions.

Example:

    var spriteInheritingFunction = function() {};
    zSprite.extend( spriteInheritingFunction );

    new spriteInheritingFunction() instanceof zSprite; // === true

In case you wish to override the existing methods, but also wish to call the original implementation, you can use the "super()"-method available to all extensions. The method signature is like so:

    InheritingPrototypeName.super( instanceRef, functionName, var_args... )

Where _instanceRef_ is the reference to the zSprite/zCanvas instance calling the function (is likely to be "_this_" in most cases). _fuctionName_ describes the name of the function to call (use "constructor" to call the prototype constructor). _var_args_ is an optional list of comma separated values that are supplied as the arguments to the _functionName_ that is being called.

Example calling parent constructor:

    function spriteInheritingFunction( x, y, w, h ) {
        // calls zSprite's constructor and applies it onto spriteInheritingFunction-instance
        spriteInheritingFunction.super( this, "constructor", x, y, w, h );
    }
    zSprite.extend( spriteInheritingFunction );

Example calling overridden superclass methods:

    spriteInheritingFunction.prototype.setX = function( value ) {
        // something silly, but unique to the "spriteInheritingFunction"
        var delta = this.getX() - value;
        this.setY( this.getY() + delta );

        // calls the original "setX"-method of the zSprite prototype
        spriteInheritingFunction.super( this, "setX", value );
    }

The _extend_-method is also available in the extended zSprite prototypes, the following code as such works:

    function childSprite( x, y, w, h ) {
        childSprite.super( this, "constructor", x, y, w, h );
    }
    zSprite.extend( childSprite );

    function anotherChildSprite( x, y, w, h ) {
        childSprite.super( this, "constructor", x, y, w, h );
    }
    childSprite.extend( anotherChildSprite );

    anotherChildSprite instanceof zSprite; // true
    anotherChildSprite instanceof childSprite; // true