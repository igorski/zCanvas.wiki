# zCanvas.collision

zCanvas.collision is a helper Object that provides convenience methods to resolve collisions between sprite Objects.

## Using collision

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

## Caching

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