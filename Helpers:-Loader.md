# Loader

Loader is a helper Object that provides convenience methods to load Images and provide a callback mechanism when they are rendered to be rendered as Sprites.

## Using loader

Loader is available in the zCanvas namespace under the "loader"-property, e.g.:

    const Loader = zCanvas.loader;

Loader is an Object with the following methods:

    loadImage( source, callback, optImage )

Where _source_ is a String containing either:

* a base64 encoded representation of an Image
* a path to a file on a remote/local origin
* a path to a Blob URL     

_callback_ is a Function that should be executed once loading has completed and the Image is ready for rendering as a Sprite. _optImage_ is an optional HTMLImageElement that can be passed into the function. This Image will be updated with the new source once loading has completed, if not defined a new Image will be created by the Loader.

Loader is _asynchronous_ (regardless of having been supplied a base64 string - where content is theoretically available - or a URL to a remote file - which has to be downloaded - ). The reason being that having all Image data available is not the same as having a HTMLImageElement pointing to this data and actually be _ready for rendering_. Loader is responsible for ensuring that the Image is always ready when the callback is fired.

Loader will also apply the correct _crossOrigin_-attribute onto the resulting HTMLImageElement when applicable (e.g. when _source_ actually points to a URL on a server of a different origin).

(!) When storing Images on a CDN, ensure that the correct Cross Origin (CORS) headers are provided when accessing the Images, otherwise the zCanvas is not allowed to perform operations on the Image.

## Sprite.setBitmap

If you are changing a Sprite's Bitmap content at runtime (using the _setBitmap()_-method of a Sprite), Loader is actually invoked prior to rendering the new Bitmap. This should ensure that the Sprite will wait rendering until the new Image has been downloaded and been verified to be ready for rendering.