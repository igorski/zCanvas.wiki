# Creating _zCanvas.canvas_ / _zCanvas.sprite_ extensions

Both canvas and sprite are class instances which come with an "_extend()_"-method that allows you to instantly inherit their prototype into your own custom functions.

## How to:

Using _ES5_:
```
var betterSprite = function( options ) {
    betterSprite.super( this, "constructor", options );
};
zCanvas.sprite.extend( betterSprite );
```

Using _ES6 classes_:
```
import { sprite } from "zcanvas";
class betterSprite extends sprite {
    constructor( options ) {
        super( options );
    }
}
```

```
new betterSprite() instanceof zCanvas.sprite; // === true
```

### Overriding methods

Is easy using _ES6 classes_:
```
class betterSprite extends sprite {
    setX( x ) {
        // custom stuff here...
        super.setX( x ); // call original implementation
    }
}
```

And not that bad in _ES5_ either:

```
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

```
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

```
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

```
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