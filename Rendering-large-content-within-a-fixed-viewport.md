Those intending to work with large image content need to proceed with caution as there are two points of interest:

* performance, the larger the canvas dimensions, the more work the CPU has to do to render an image
* browsers come with a limit defining the maximum size for a canvas

The last point differs per browser and sadly there is not an official spec nor API which can be consumed to calculate this upfront. Most browsers claim that the maximum size is 32,767 pixels as the canvas largest size. However, a safe margin of 8,192 x 8,192 pixels is recommended as a maximum to ensure the largest support across browsers / platforms.

### But I _need_ to display contents of that size

Do you really ? While it is possible that you are working with source material that is of extremely high definition, consider down sizing (either the source asset or doing it at runtime) to minimize using more memory than necessary (for instance: if your app is running a phone and you scale the canvas and its contents to fit within the available screen size, it makes sense to also downscale the drawables to the same dimensions).

### No I really, _really need_ to display content of that size because fidelity!

OK, that is possible. Maybe you are using zCanvas to [build an image editor](https://www.igorski.nl/application/bitmappery/), fine. It's still good to consider that there is a difference between requiring a high definition source image, and requiring a canvas of dimensions equal to this image.

The reason being: your users screen will likely never show the full image in its entierity, at the original dimensions.

### Canvas viewport

For this purpose you can define a _viewport_ for your Canvas. The viewport defines the dimensions of the Canvas inside your HTML document. The _content_ inside the Canvas can still be larger, the viewport merely defines the _visual bounds_ of the content.

By adjusting the viewport dimensions on document resize / orientation change or by controlling the viewport position (known as _pan_) either via code or external UI, you can adjust the visible area at runtime. zCanvas will take of performance and only render the visible fragments of the content. This approach has ensured that the BitMappery image editor went from a sluggish response (or even crashing) to a smooth experience across environments.

### Documentation

Consult `setViewport()` and `panViewport()` in the [Canvas API](https://github.com/igorski/zCanvas/wiki/zCanvas.canvas).

There is also the [pannable viewport demo](https://rawgithub.com/igorski/zcanvas/master/examples/demo7.html) inside this repository.

For an advanced example where viewports are used along with panning and zooming, you can view the open source [BitMappery image editor code](https://github.com/igorski/bitmappery/blob/master/src/components/document-canvas/document-canvas.vue) which is built on top of zCanvas and using viewports.