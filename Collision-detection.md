# Collision detection

If you're reading this, it's likely you're interested in using zCanvas in a game-related context, but it's not uncommon to require collision resolving in other application contexts. zCanvas supplies two different methods for dealing with resolving collision between your sprites. Regardless of these implementations it's good to know some best practices that should apply to any method of resolving collisions :

### For games

Collision detection should occur in your game's loop prior to updating the on-screen content (e.g. either in the "update"-method of your _zCanvas.sprite_ Objects or in a custom handler provided in the _onUpdate_-property of the _zCanvas.canvas_ initializer Object). As such, this happens prior to rendering each individual frame, which means this will happen _n_ amount of times per second (where _n_ is the framerate) PER sprite that needs collision detection. This means a lot of calculations will occur, and this is before the number crunching for actually DRAWING the onscreen content occurs, so it's best to keep the amount of calculations to a minimum.

Let's assume that we have a platform-style game with gravity (i.e. our character can "fall" when not standing on a floor) and with projectiles. This means we're likely to check whether our character collides with another object, which can be either a floor (which is OK, but should halt movement) or a projectile (which has devastating results for the characters health, but wouldn't necessarily halt movement).

### In general

Instead of querying EVERY game object present in the current scene, it makes more sense to check against the objects that are actually in the vicinity of the sprite. It is illogical to check whether a sprite collides with an object that is on the other side of the screen. As such, [_zCanvas.collision_](https://github.com/igorski/zCanvas/wiki/zCanvas.collision) provides a convenience method that will fetch an Array of all sprites that are present at a certain point:

```ts
Collision.getChildrenUnderPoint( spriteList: Array<Sprite>, x :number, y: number, width: number, height: number, optionalOnlyCollidables: boolean = true )
```

By invoking this method with the sprites current coordinates and dimensions (for numerical values _x_, _y_, _width_ and _height_) we'll receive an Array that will contain only the sprites that occupy the canvas at the given area, and thus are elligible for collisions with your sprite. By passing 'true' for the optional boolean _optionalOnlyCollidables_ argument we're also sure that we only get a list of zSprites that are actually defined to be collidable (for instance : the background might be a sprite but has no impact on any other object, so we can omit checking its boundaries).

If the resulting Array has a length larger than 0, we can perform an in-depth check whether we're actually colliding with any of these objects. We can do this at two different resolutions: 

## Bounding box collision detection

First up: this isn't the most accurate of detections. However, it is VERY cheap on CPU resources and might suffice depending on your applications context. If the bounding box of your sprites (i.e. their _width_ and _height_) don't contain mostly transparent pixels, this method is the way to go.

_zCanvas.sprite_-Objects have the following two methods for detection collision using bounding boxes :

```ts
Sprite.collidesWith( anotherSprite: Sprite ): boolean
```

This will return a boolean value indicating whether the current sprite collides with the given anotherSprite. If you're NOT making a game, but are using zCanvas for interface related purposes, you can query this method directly if you're interested to know whether your sprite collides with a specific other sprite (for instance to create "drag and drop"-functionalities.

```ts
Sprite.collidesWithEdge( anotherSprite: Sprite, edge: number ): boolean
```

A fast query to check whether the given other sprite collides with an edge of this _zCanvas.sprite_-instance. Returns boolean true/false. Edge is a number with one of four possible values:

* 0 : left
* 1 : above
* 2 : right
* 3 : below

which are relative to the edge of the current _zCanvas.sprite_ instance. A use case for this method could be (in a game context) checking whether a character sprite is touching a floor sprite (by testing for edge 1, i.e. below the character sprite) and omit altering it's y-position (gravity causing it to "fall" when not touching any floor).

## Pixel-level collision detection

...is a more expensive variant as it requires more calculations (how it works : the zCanvas will take a snapshot of the onscreen elements at a given rectangle and evaluate the non-transparent values of the pixels). However, depending on your context this might not be a bad solution. In most game situations this might indeed have the potential to use a lot of calculations in the render loop, but clever coding can reduce the toll here (for instance: only make one object collidable - such as a _zCanvas.sprite_ that contains walls/floors as its Bitmap data - and reduce the need for checking collisions for _every_ sprite on your zCanvas, but only between the "player" and the walls). Further more, you can also _cache_ a collidable Bitmap to improve performance.

Consult the _pixelCollision()_- and _cache()_ methods in the [_zCanvas.collision_](https://github.com/igorski/zCanvas/wiki/zCanvas.collision) helper on the implementation.