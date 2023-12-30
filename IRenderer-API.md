# IRenderer

The `IRenderer` interface is your means to draw content onto the Canvas. If you don't require to extend the basic rendering behaviour of the `Sprite` class, this will happen transparently and you will never have to deal with the renderer.

If you however wish to override _Sprite_ class' basic rendering behaviour (for instance to draw custom graphics), you will be dealing with the renderer as provided to the draw method of the _Sprite_ class :

```ts
draw( renderer: IRenderer, viewport?: Viewport ): void
```

The _renderer_ instance here will be used to batch draw commands on, which will be executed by the zCanvas engine whenever it is time to render. The draw commands closely mimic the API of the [CanvasRenderingContext2D](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D) but provide some abstractions here and there to perform some performance improvements under the hood, abstracting away a little bit of the overhead and math that might be involved in handling certain transformations (such as center based scaled rotation).

## API

The public methods of the `IRenderer` interface are : 

_TODO_

## Performance

In order to maintain a performant render cycle you should always minimize the amount of work the Canvas should do. This includes making state changes to the Canvas context. Instead of doing a sequence of `translate()`, `rotate()`, `scale()` and `translate` to set a transformation, use `transform()` instead.

When possible, use the built-in drawing methods allowing with the `DrawProps` object to render transformed content.

Don't draw things that aren't visible (always check `Sprite.isVisible( viewport )` for an early exit when overriding the Sprite's `draw()`-method).

Apart from being aware of the impact of drawing operations, also ensure that you minimize the impact of the garbage collector. If you for instance repeatedly draw an Array of Points as a line, consider keeping the Array constant and the Coordinates pooled. By keeping strong references to objects that will be reused, these are not eligible for garbage collection and keep both memory pressure and performance equal.

E.g., don't do : 

```ts
draw( renderer: IRenderer, viewport?: Viewport ): void {
    const points = []; // allocate new Array on each render iteration
    for ( let i = 0; i < SIZE; ++i ) {
        // allocate new Point on each loop iteration
        points.push({ x: i, y: i * Math.random() });
    }
    renderer.drawPath( points, "red );
}
```

But do : 

```ts
constructor( opts: SpriteProps ) {
    super( opts );
    this.points = new Array( SIZE ); // declare fixed size Array
    for ( let i = 0; i < SIZE; ++i ) {
        this.points[ i ] = { x: 0, y: 0 }; // fill with Point Objects
    }
}

draw( renderer: IRenderer, viewport?: Viewport ): void {
    for ( let i = 0; i < SIZE; ++i ) {
        const point = this.points[ i ]; // reuse pooled Point
        point.x = i;
        point.y = i * Math.random();
    }
    renderer.drawPath( points, "red );
}
```