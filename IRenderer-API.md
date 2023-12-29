## Performance

In order to maintain a performant render cycle you should always minimize the amount of work the Canvas should do. This includes making state changes to the Canvas context. Instead of doing a sequence of `translate()`, `rotate()`, `scale()` and `translate` to set a transformation, use `transform()` instead.

When possible, use the built-in drawing methods allowing with the `DrawProps` object to render transformed content.

Don't draw things that aren't visible (always check `Sprite.isVisible( viewport )` for an early exist when overriding the Sprite's `draw()`-method).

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