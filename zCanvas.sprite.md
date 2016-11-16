# zCanvas.sprite

### constructor

    zCanvas.sprite( options )

Will construct a new _zCanvas.sprite_ instance. The options argument is an Object that supports the following properties (all of which are optional except for _width_ and _height_):

    {
         x: number,
         y: number,
         width: number,
         height: number,
         bitmap: Image|HTMLCanvasElement|string,
         collidable: boolean,
         mask: boolean,
         sheet: Array.<{ row: number, col: number, amount: number, fpt: 5 }>
    }

 _x_ and _y_ define the coordinates of the sprite (defaults to 0, 0) while required properties _width_ and _height_ describe the dimensions it occupies on the canvas.
_bitmap_ can be either:

*     String (either base64 encoded image data, or URL to local Blob or remote file)
*     HTMLImageElement
*     HTMLCanvasElement

Not passing an bitmap will result in nothing being rendered on the canvas (unless you extend this sprite instance with custom _draw()_-logic (see below) and use it to draw graphics instead of rendering an image).

_collidable_ indicates whether this sprite is elligible for collision checks (more on this later), this defaults to false.
_mask_ can be set to true to use the pixel content of this sprite as a mask (will affect the underlying sprites).
_sheet_ can be provided to use spritesheet based rendering for the sprites Bitmap. See [Spritesheet based animation](https://github.com/igorski/zCanvas/wiki/Spritesheet-based-animation) for more details.

### public methods

    getDraggable()

Query whether this sprite is draggable. Returns boolean value.

    setDraggable( value, optionalKeepInBounds )

Toggle the draggable mode of this sprite. If boolean _value_ is true, this sprite listens to mouse / touch events and can be dragged as long as the mouse / touch pointer is held down. _optionalKeepInBounds_ is another boolean indicating whether this sprites must remain within the bounds of: either the _zCanvas.canvas_ or the manually set constraint (more on the constraint later), this prevents the sprite from being moved off-screen.

    getX()

Returns the x-coordinate (number) of the sprites bounding box.

    setX( value )

Sets the x-coordinate (number) of the bounding box of the sprite.

    getY()

Returns the y-coordinate (number) of the sprites bounding box.

    setY( value )

Sets the y-coordinate (number) of the sprites bounding box.

    getWidth()

Returns the width of the bounding box the sprite occupies on the canvas.

    setWidth( value )

Sets the width (number) of the sprite. This will also adjust the existing x coordinate to keep the sprites center relative to the old width.

    getHeight()

Returns the height of the bounding box the sprite occupies on the canvas.

    setHeight( value )

Sets the height (number) of the sprite. This will also adjust the existing y coordinate to keep the sprites center relative to the old height.

    getBounds()

Returns an Object describing the bounding box the sprite occupies on the canvas (contains properties "left" and "top" describing the x- and y-coordinate and properties "width" and "height" describing the width and height).

    setBounds( left, top, width, height )

Sets the bounding box values of the sprite to given numerical values _left_, _top_, _width_ and _height_.

    getInteractive()

Returns a boolean indicating whether this sprite is interactive (e.g. will respond to user interactions such as mouse / touch events).

    setInteractive( value )

Sets the interactive state of the sprite to _value_. When true, this sprite can respond to user interactions such as mouse / touch events.

    update( timestamp )

This is the method that is invoked by the _zCanvas.canvas_ render cycle just prior to calling the sprites _draw()_-method. This can be used to update the state and properties of the sprite for the next render cycle. The numerical _timestamp_ can be used for calculating properties that should change over time. Using this timestamp has the benefit that no expensive timeouts or intervallic methods have to be used and that your animations will be synced strictly to a clock, which is convenient when the application loses focus (for instance if the user switches tabs in the browser). A likely use case for this method is to update the location of a self-moving Object, or to check for collisions with other sprites and update the state accordingly (more on collision detection [here](https://github.com/igorski/zCanvas/wiki/Collision-detection)).

(!) This method will NOT be invoked if zCanvas has been constructed with a custom _onUpdate_-handler specified.

    draw( canvasContext )

This is the method that will actually render the sprite onto the _zCanvas.canvas_ so we can actually see it on screen. This method shouldn't be invoked manually as it is invoked by the zCanvas' render cycle. The _canvasContext_ is a reference to the 2D-context of the canvas on which we can render the visual representation of the sprite. By default, this method will render the contents of the sprites associated Bitmap at the sprites bounding box relative to the canvas. If a spritesheet was defined for the sprite, this method will render the appropriate tile in the Bitmap.

    collidesWith( anotherSprite )

Queries whether the given _zCanvas.sprite_ _anotherSprite_ collides with this sprite-instance and returns a boolean value. This collision checks whether the bounding box of the given sprite overlaps the bounding box of this sprite. This is a fast operation and can suffice in most cases (e.g. shoot 'em up games). If however, one of either sprites has large transparent areas and you require maximum accuracy, it might be recommended to check collision at [the pixel level](https://github.com/igorski/zCanvas/wiki/Collision-detection).

    getIntersection( anotherSprite )

If the sprite collides with given _anotherSprite_, this method will return a rectangle Object with numerical properties _left_, _top_, _width_ and _height_. These properties describe the intersection area where the collision between the two sprites occurs. If the sprites aren't colliding, _null_ is returned.

    collidesWithEdge( anotherSprite, edge )

A fast query to check whether the given _anotherSprite_ collides with an edge of this sprite. Returns boolean. _edge_ is a number with one of four possible values:

* 0 : left
* 1 : above
* 2 : right
* 3 : below

which are relative to the edge of the current sprite instance. A use case for this method could be (in a game context) checking whether a character sprite is touching a floor sprite (by testing for edge 1, i.e. below the character sprite) and omit altering it's y-position (gravity causing it to "fall" when not touching any floor).

NOTE : this method is designed to work with the "_getChildrenUnderPoint()_"-method of the _zCanvas.canvas_, providing it with _anotherSprite_ that is outside of this range will lead to unexpected, inaccurate results.

    getBitmap()

Retrieve the HTMLImageElement or HTMLCanvasElement that describes the sprites contents.

    setBitmap( image, optionalNewWidth, optionalNewHeight )

Updates / replaces the image contents of the sprite (for instance: to swap spritesheets). Like in the constructor, _image_ can be either a String, HTMLImageElement or HTMLCanvasElement. _optionalNewWidth_ and _optionalNewHeight_ are numerical values which can be supplied in case the bounding box dimensions of the sprite are to be altered to match the new image source.

    setParent( anotherSprite )

Sets a reference to the parent sprite in case this sprite is stacked onto the display list of another sprite. Should never be invoked manually but is invoked automatically during _addChild()_ / _removeChild()_-operations.

    getParent()

If the sprite is stacked onto the display list of another sprite, this returns the parent sprite. If the sprite was added directly onto the _zCanvas.canvas_ display list, it will return the canvas. If the sprite is not present on any display list, this will return _null_.

    setCanvas( zCanvas )

Stores a reference to the _zCanvas.canvas_ instance that will be rendering this sprite.

    setConstraint( aLeft, aTop, aWidth, aHeight )

A sprite can be constrained in its movement (when dragging) to ensure it remains within desired boundaries. A parent constraint specifies the boundaries of this sprites "container". this constraint will by default be equal to the _zCanvas.canvas_ dimensions (when _setCanvas()_ is invoked) but this method can be invoked to override it to a custom Rectangle where numerical values _aLeft_ and _aTop_ describe its x- and y-coordinates and _aWidth_ and _aHeight_ describe its dimensions.

    getConstraint()

Returns the constraint the sprite is bound to. Returns an Object with numerical properties _left_, _top_, _width_ and _height_.

    addChild( childSprite )

This will append given sprite _childSprite_ to the display list of this sprite. As such, the visual representation of the given child sprite will be rendered onto the canvas. This method returns the sprite the given _aChildSprite_ is appended to for chaining purposes.

    removeChild( childSprite )

Will remove given sprite _ childSprite_ from the display list of the sprite (if it was present). This method returns the removed child.

    getChildAt( index )

Will retrieve a sprite from the display list at the given index number.

    removeChildAt( index )

Will remove a sprite at the given index number from the display list. This method will returned the removed sprite (for chaining purposes).

    numChildren()

Will return the amount of children present on this sprites display list.

    contains( childSprite )

Will return a boolean indicating whether the given sprite is present on this sprites display list.

    dispose()

Invoking this method will clean up this sprites display list as well as recursively invoke the disposal of all children on its display list.

### event handlers

These are invoked by the _zCanvas.canvas_ when applicable (for instance "_handleMove()_" is invoked when the draggable state of the sprite is set to true). As such you don't have to add custom event listeners to a sprite, but can override these methods in your sprite instances / deriving classes.

    handlePress( x, y )

Invoked when the user clicks / touches this sprite. This should be seen as a "down" handler. x and y describe the coordinates of the pointer during the interaction.

    handleRelease( x, y )

Invoked when the user releases the click / touch of this sprite. This should be seen as a "up" handler. x and y describe the coordinates of the pointer during the interaction.

    handleClick()

Invoked when the user clicks / taps this sprite. This indicates press and release have followed eachother within a 250 ms window.

    handleMove( x, y )

Invoked when the user moves the mouse / touch pointer when the pointer is held down (i.e. "_handleRelease()_" hasn't fired) and the sprite is draggable. x and y correspond the coordinates of the pointer. When bounds or constraints have been imposed the default behaviour of this method will ensure the sprite remains within the visible area of the zCanvas. You're likely not going to override this unless you really know what it is you want to achieve ;)

    handleInteraction( x, y, event )

Invoked by _zCanvas.canvas_ whenever the user interacts with the canvas, this method basically performs internal checks to see whether the user interaction applies to this sprite (for instance : to start dragging). This method is only to be overridden when you need very custom behaviour in your sprite. In most cases, it will suffice to override the above handlers instead.

### "public" properties

    collidable

boolean indicating whether this sprite can collide with other sprites (will be queried by collision detection routines).

    isDragging

boolean indicating whether this sprite is currently being dragged.

    hover

boolean indicating whether the user is currently hovering over this sprite, note this DOES NOT mean the user is dragging (see protected property _dragging_) this value will ALWAYS be false if the sprite is not interactive (or when using the library on a touchscreen).

    canvas

A reference to the _zCanvas.canvas_ containg the sprite. If the sprite is not present on a display list (either of the _zCanvas.canvas_ or on another sprite that is present on the canvas) this will be _null_.

    sheet

A reference to the spritesheet Array describing the spritesheet that is the sprites Bitmap. If the sprite has no sheet (and merely a single, static image, or no bitmap at all), this will be _null_.

    last
    next

Are references to other sprite present on this sprites _canvas_. These are appended automatically when using the _addChild()_ and _removeChild()_-methods and function as a linked list for extra speed during rendering.

### protected methods

These should be used internally:

    switchAnimation( tileObject )

Switch the current animation that should be playing in this sprites spritesheet. Given _tileObject_ is an entry in this sprites _sheet_-Array (also see [Spritesheet based animation](https://github.com/igorski/zCanvas/wiki/Spritesheet-based-animation))

    updateAnimation()

If the sprite has a spritesheet, this is invoked by the _update()_-method prior to rendering the sprites contents (using _draw()_). This method will verify whether to step between the individual tiles in a spritesheet.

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