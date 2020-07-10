# zCanvas.loader

zCanvas.loader is a helper Object that provides convenience methods to load Images with a callback mechanism ensuring the loaded content is ready to be rendered in/as a sprite.

## Using loader

Loader is an Object with the following methods:

```
loadImage( source, optImage ) : Promise
```

Where _source_ is a String containing either:

* a base64 encoded representation of an Image
* a path to a file on a remote/local origin
* a path to a Blob URL     

_optImage_ is an optional HTMLImageElement that can be passed into the function. This Image will be updated with the new source once loading has completed, if not defined a new Image will be created by the Loader.

loadImage is _asynchronous_ (regardless of having been supplied a base64 string - where content is theoretically available - or a URL to a remote file - which has to be downloaded - ). The reason being that having all Image data available is not the same as having an _HTMLImageElement_ pointing to this data and actually be _ready for rendering_. Loader is responsible for ensuring that the Image is always ready when the callback is fired. As such, _loadImage_ returns a Promise and is best used with _async/await_-syntax where applicable. The Promise will resolve with a wrapped image Object _{ width: number, height: number, image: HTMLImageElement }_

Loader will also apply the correct _crossOrigin_-attribute onto the resulting HTMLImageElement when applicable (e.g. when _source_ actually points to a URL on a server of a different origin).

(!) When storing Images on a CDN, ensure that the correct Cross Origin (CORS) headers are provided when accessing the Images, otherwise the zCanvas is not allowed to perform operations on the Image.

## Using Loader.loadImage with Sprites / Sprite.setBitmap

If you are loading images to be used as the Bitmap source for a zCanvas.Sprite, you can directly use the _Sprite.setBitmap()_ method which invokes _Loader.loadImage()_ internally. This also ensures that the Sprite will defer rendering its contents until the new Image has been downloaded and been verified to be ready for rendering, as such you won't need to manually await the loading of image content.