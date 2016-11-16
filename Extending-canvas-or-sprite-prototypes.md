# Creating _zCanvas.canvas_ / _zCanvas.sprite_ extensions

Both canvas and sprite come with an "_extend()_"-method that allows you to instantly inherit their prototype into your own custom functions.

Example:

    const betterSprite = function() {};
    zCanvas.sprite.extend( betterSprite );

    new betterSprite() instanceof zCanvas.sprite; // === true

In case you wish to override the existing methods, but also wish to call the original implementation, you can use the "_super()_"-method available to all extensions. The method signature is like so:

    InheritingPrototypeName.super( instanceRef, functionName, var_args... )

Where _instanceRef_ is the reference to the sprite/canvas instance calling the function (is likely to be "_this_" in most cases). _fuctionName_ describes the name of the function to call while _var_args_ is an optional list of comma separated values that are supplied as the arguments to the _functionName_ that is being called.

Note: to call the constructor specify "_constructor_" as the _functionName_.

Example calling parent constructor:

    function betterSprite( options ) {
        // calls zCanvas.sprite constructor and applies it onto this betterSprite-instance
        betterSprite.super( this, "constructor", options );
    }
    zCanvas.sprite.extend( betterSprite );

Example calling overridden superclass methods:

    betterSprite.prototype.setX = function( value ) {
        // something silly, but unique to the "betterSprite"
        var delta = this.getX() - value;
        this.setY( this.getY() + delta );

        // calls the original "setX"-method of the zSprite prototype
        betterSprite.super( this, "setX", value );
    }

The _extend_-method is also available in the extended canvas/sprite prototypes, the following code as such works:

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