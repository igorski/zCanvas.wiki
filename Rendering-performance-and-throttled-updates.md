When a zCanvas instance has been configured to be animatable, zCanvas will automatically sequence a render cycle to continuously update the visual contents of the canvas. zCanvas uses the `requestAnimationFrame` API to draw whenever the browser is ready for its next paint cycle. There are however some considerations to make with regards to performance and achieved frame rates.

## Sixty or not?

zCanvas assumes that the average frame rate is 60 fps, which is a standard among a large range of devices and browsers and luckily achievable by the most standard consumer devices like a phone that goes back a few years. There are however devices and browsers that have a higher rendering standard (such as the new Apple M1 achieving 120 fps on Chrome).

zCanvas will render as fast as possible to meet the desired frame rate (either the default of 60 fps, or a custom frame rate configured in the zCanvas instance). zCanvas will automatically take care of doing _no unnecessary_ or _the right amount of work_ by deferring the actual rendering.

If your application has no timer based logic in your sprites `update()` or canvas custom `update()`-handlers (for instance to adjust object properties / animate), you will not have to worry about anything.

If however you use the `update()` handlers to proceed to the next step in your "world simulation" (for instance: to move an object to the right at the speed of 2 pixels per frame), you might want to read on as we have three different use cases for throttling...

## framesSinceLastRender

The `update()` methods of your [sprites](https://github.com/igorski/zCanvas/wiki/zCanvas.sprite) or of the custom update handler you optionally provided to your zCanvas constructor, receives two arguments:

```ts
update( timestamp: DOMHighResTimeStamp, framesSinceLastUpdate: number );
```

The _timestamp_ argument is specified in the linked Wiki pages, we are however going to focus on the _framesSinceLastUpdate_ argument here. Basically this number specifies the amount of frames that have rendered since the last time update was invoked and the current invocation. The purpose for this is that this value can be used a scalar for all step based calculations you are doing in your update handlers. Ideally this value is 1, but it can differ (and possibly also whether you want to use the value) depending on one of the following two scenarios:

### I want 60 fps

Then zCanvas got you covered. Even when running on a device that is capable of 120 fps, the rendering will be deferred to only occur at 60 fps. This implies that `update()` is also called sixty times per second (remember that _update always precedes a render_).

_framesSinceLastUpdate_ will always be (around) 1. You can even choose to disregard the value as in most cases the environment is guaranteed to render at that speed. As such, the code in our example can simply be:

```ts
SpriteInstance.update( timestamp: DOMHighResTimeStamp, framesSinceLastUpdate: number ) {
    this.setX( this.getX() + 2 ); // moving 2 pixels to the right per frame
}
```

Simple enough. Please do read about the following scenario though, because you might want to consider the possibility that frames are dropped when your device is under stress :

### I want to throttle speeds or support low power devices

Okay, maybe you don't want 60 fps ? Maybe you are doing something extremely taxing in your render routines (_your code only has little over 16 ms to render each frame after all_) or maybe you want a more retro flavour to your animations and are rendering at a lower frame rate, such as 25 fps. Or maybe you have a brilliant artistic idea and want to adjust frame rates during gameplay, from 60, to 30, to 15. Or MAYBE you want to render at 120 fps and are worried that this affects the performance on devices that can only offer 60 fps ?

Or maybe you are concerned that your application will not perform as well on old phones and are aware that sometimes 60 fps can be achieved, but at others a few frames might be dropped.

In this case you want your "simulation" to proceed at the same speed. In other words: if you want to move 2 pixels per frame at a desired frame rate of 60 fps, your simulation moves at 2px * 60 = 120 pixels per second. If your frame rate is 30 fps, that means you would need to move 4 pixels instead of two (as the frame rate has halved). Luckily the math for this is quite easy:

```ts
SpriteInstance.update( timestamp: DOMHighResTimeStamp, framesSinceLastUpdate: number ) {
    this.setX( this.getX() + 2 * framesSinceLastUpdate );
}
```

Notice how we multiplied the 2 pixels by the amount of frames elapsed between the last update ? This means that your simulation updates at the same rate, even though the screen doesn't. This ensures rock solid timing of your application state under all circumstances.

You can consult [demo #2](https://rawgit.com/igorski/zcanvas/master/examples/demo2.html) to view how adjusting the frame rate at runtime does not affect the game speed.