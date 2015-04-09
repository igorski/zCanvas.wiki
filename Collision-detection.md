If you're reading this, it's likely you're interested in using zCanvas in a game-related context. zCanvas supplies two different methods for dealing with resolving collision between your game's actors (visualised as zSprites). Regardless of these implementations it's good to know some best practices that should apply to any method of resolving collisions :

Collision detection should occur in your game's loop prior to updating the on-screen content (i.e. in the zSprite's "update"-method). As such, this happens prior to rendering each individual frame, which means this will happen _n_ amount of times per second (where _n_ is the framerate) PER sprite that needs collision detection. This means a lot of calculation, and this is before the number crunching for actually DRAWING the onscreen content occurs, so it's best to keep the amount of calculations to a minimum.

Let's assume that we have a platform-style game with gravity (i.e. our character can "fall" when not standing on a floor) and with projectiles. This means we're likely to check whether our character collides with another object, which can be either a floor (which is OK, but should halt movement) or a projectile (which has devastating results for the characters health, but wouldn't necessarily halt movement).

Instead of querying EVERY game object present in the current scene, it makes more sense to check against the objects that are actually in the vicinity of the character. It is illogical to check whether the character collides with an object that is on the other side of the screen. As such, the zCanvas has a convenience method that will fetch an Array of all sprites that are present at a certain point:

    getChildrenUnderPoint( x, y, width, height, optionalOnlyCollidables )

By invoking this method with the characters current coordinates and dimensions (AND by passing 'true' for the onlyCollidables argument) we'll receive an Array that will contain only zSprites that occupy the canvas at the given area, and thus are elligible for collisions with the character. By passing 'true' for the onlyCollidables argument we're also sure that we only get a list of zSprites that are actually collidable (for instance : the background might be a sprite but has no impact on any other object, so we can omit checking its boundaries).

If the resulting Array has a length larger than 0, we can perform an in-depth check whether we're actually colliding with any of these objects. We can do this at two different resolutions : 

### Bounding box collision detection

First up, this isn't the most accurate of detections. However, it is VERY cheap on CPU resources and might suffice depending on your applications context. If the bounding box of your zSprites (i.e. its width and height) don't contain mostly transparent pixels, this method is the way to go.

zSprites have the following two methods for detection collision using bounding boxes :

    collidesWith( anotherZSprite )

This will return a boolean value indicating whether the current sprite collides with the given _anotherZSprite_.

    collidesWithEdge( anotherZSprite, edge )

A fast query to check whether the given other zSprite collides with an edge of this zSprite-instance. Returns boolean true/false. Edge is a number with one of four possible values:

* 0 : left
* 1 : above
* 2 : right
* 3 : below

which are relative to the edge of the current zSprite instance. A use case for this method could be (in a game context) checking whether a character zSprite is touching a floor zSprite (by testing for edge 1, i.e. below the character sprite) and omit altering it's y-position (gravity causing it to "fall" when not touching any floor).

NOTE : this method is designed to work _solely_ with the "getChildrenUnderPoint"-method of the zCanvas (mentioned above). Providing it with anotherZSprite that is outside of this range will lead to unexpected, inaccurate results. It was designed as a low-cost means to quickly query on which side the two sprites collide.

### Pixel-level collision detection

...is a more expensive variant as it requires more calculations (how it works : the zCanvas will take a snapshot of the onscreen elements at a given rectangle and evaluate the colours of the pixels). To use it you must make sure you have a _unique_ colour that does NOT occur elsewhere on-screen, so you can safely assume that an occurance of this colour defines a specific object (for instance "walls" are a deep pink, and "bullets" are a deep red). The benefit is that when working with mostly transparent sprites the collisions are highly accurate as only adjacent pixels (i.e. right next/above/below eachother) are seen as a collision and anything else ... well, just isn't.

For performing this detection, the zCanvas has the following method:

    checkCollision( aSprite, optRedValue, optGreenValue, optBlueValue, optAlphaValue, optX, optY, optWidth, optHeight )

aSprite is the sprite you want to test collisions for (in our example, the player character). optRedValue, optGreenValue, optBlueValue and optAlphaValue are all optional numerical values in the RGBA spectrum (values between 0 - 255). When not requiring the test of certain colors, these values can be nulled. (i.e. if you only want to check for R value 255 at an alpha value of 255, you can null aGreenValue and aBlueValue to speed up the algorithm). optX and optY are optional coordinates (relative to the canvas) where the check should occur, this defaults to the current x- and y-coordinate of the given sprite. optWidth and optHeight will define the rectangle size of the pixel area, these will default to 1 (essentially resulting in checking one pixel to the left and right and above and below the given sprite). You can increase the optWidth and optHeight values to make the collision threshold less strict.

This method will return one of four possible numbers. 0 indicates no collision occurred, 1 will indicate a horizontal collision, 2 will indicate a vertical collision while 3 will indicate a collision was detected on both the horizontal and vertical axis. You can evaluate these values as required in your game logic, for instance blocking the requested Y movement if we have a vertical collision matching the wall colours (means we hit a floor/ceiling), or decreasing the players "energy level" when we have any collision matching the unique color associated with a bullet.