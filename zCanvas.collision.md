# Collision

Collision is a helper class that provides convenience methods to resolve collisions between the Sprites in a Canvas. Collision is available as public property `collision` of a Canvas instance.

## Using collision

Collision exposes the following methods:


```ts
getChildrenInArea(
    spriteList: Sprite[],
    x: number,
    y: number,
    width: number,
    height: number,
    collidablesOnly?: boolean = false
): Sprite[]
```

This method will return an array of _Sprite_-instances that collide at the given coordinate for the given area. _spriteList_ should be an Array of Sprite-instances (such as those returned from the `getChildren()`-method of either the _Canvas_ and _Sprite_ classes). _x_, _y_, _width_ and _height_ values are all numbers and relative to the Canvas pane. _collidablesOnly_ is an optional boolean (defaults to false). When only collidables are requested, the result will only contain the Sprites that are registered to be collidable (this will for instance prevent background images from appearing in the result).

```ts
pixelCollision( sprite1: Sprite, sprite2: Sprite ): Point | undefined
```

The most accurate form of collision detection: by checking at the pixel level whether pixels of two different Sprites occupy the same space. It is also the most _expensive_ form of collision detection, while the method has been optimized to use as little CPU resources as possible, it does add up (check [Collision detection](https://github.com/igorski/zCanvas/wiki/Collision-detection) to determine whether this method is the one that suits your needs. Also read below on how to use caching within the Collision helper.

Given _sprite1_ and _sprite2_ should both be instances of _Sprite_. This method will calculate whether the current position of both sprites causes a collision between the pixels of both sprites sources (can be transparent PNG's). This method will return a Point which describes the coordinate (relative to _sprite1_'s bounding box) where a pixel collision has occurred. This can be used to accurately resolve your collisions (for instance for platform games, see demo2 listed in the README file). When no collision occurred, nothing is returned.

**NOTE** the resources of all Sprites provided to this method must first be cached (!) See the `cache()` method.

```ts
dispose(): void
```

Clears all cached resources. Is invoked automatically when disposing of the _Canvas_.

## Caching

By default, pixel collisions will extrapolate pixel arrays (ImageData) from Sprite Bitmaps for each invocation of `pixelCollision()`. While this is automatically managed for you, it comes at the expense of requires more from the CPU upon collision detection.

This can be fine in the case you only want to detect pixel perfect collisions infrequently (for instance after releasing a dragged Sprite). If however you expect to be calling the collision tests frequently for the same object (for instance: on every frame within a game loop), you can benefit from caching. This implies you must manually control the cache Object lifetime, but the performance gains will be large (though it will consume memory instead of CPU instead). Consider this for instance for collidable terrain in a platform game.

```ts
cache( resourceId: string ): Promise<boolean>
```

Creates a collision mask cache for given resource. This resource must already be [registered](https://github.com/igorski/zCanvas/wiki/Managing-Canvas-resources) inside the Canvas.

```ts
hasCache( resourceId: string ): boolean
```

Tests whether the Collision class already has a cached collision mask for given resource.

```ts
clearCache( resourceId: string ): boolean
```

Clears the cached collision mask for given resource and frees memory. This can be invoked whenever the Sprites using the source resource are no longer needed in your application.