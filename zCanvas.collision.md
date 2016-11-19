# zCanvas.collision

zCanvas.collision is a helper Object that provides convenience methods to resolve collisions between sprite Objects.

## Using collision

Collision is an Object with the following methods:

    pixelCollision( sprite1, sprite2, optionalReturnAsCoordinate )

The most accurate form of collision detection: by checking at the pixel level whether pixels of two different Objects occupy the same space. It is also the most _expensive_ form of collision detection, while the method has been optimized to use as little CPU resources as possible, it does add up (check [Collision detection](https://github.com/igorski/zCanvas/wiki/Collision-detection) to determine whether this method is the one that suits your needs.

Given _sprite1_ and _sprite2_ should both be instances of _zCanvas.sprite_. This method will calculate whether the current position of both sprites causes a collision between the pixels of both sprites Bitmaps (can be transparent PNG's). Boolean value _optionalReturnAsCoordinate_ is optional (defaults to false). When false, this method will return a boolean value true/false to indicate whether a collision has occurred, when true this method will return an Object with numerical properties _x_ and _y_ which determine at what offset (relative to _sprite1_'s bounding box) the pixel collision has occurred. This can be used to accurately resolve your collisions (for instance for platform games, see demo1 listed in the README file).

Note: this method first checks whether the given sprites actually intersect at the bounding box level. If this is false, all pixel walking calculations are omitted (as the end result would be the same: _no collision_).

    getPixelArray( sprite, rect )

Used internally by the _pixelCollision_-method to retrieve an Array of pixels for given _zCanvas.sprite_ instance _sprite_. The pixels are not created from the entirety of given sprites Bitmap, but only for the area described in rectangle (Object w/ numerical values _left_, _top_, _width_ and _height_). This can be used to more efficiently check collisions if only a small area of a sprites Bitmap is affected. 

    getChildrenUnderPoint( spriteList, x, y, width, height, optionalOnlyCollidables )

This method will return an array of _zCanvas.sprite_-Objects that collide at the given coordinate for the given size. _spriteList_ should be an Array of zCanvas.sprite-Objects (such as those returned from the _getChildren()_-method of both the _zCanvas.canvas_ and _zCanvas.sprite_ objects). _x_, _y_, _width_ and _height_ values are all numbers and relative to the canvas pane. _optionalOnlyCollidables_ is an optional boolean (defaults to false), when only collidables are requested, the result will only contain the sprites that are registered to be collidable (this will for instance prevent background images from appearing in the result).