## Create Complex Pen in Draw

Those pens can be used to stroke or fill a shape.

_(Note: Parameters in angle brackets are optional.)_

**Linear Gradient**

The linear gradient will be painted along a line defined by `start point` and `end point`.

    pen/fill-pen linear color-1 <offset> color-2 <offset> ... color-n <offset> <start-pos> <end-pos> <spreadMethod>

    color-1 <offset> .. color-n <offset>: gradient stops. color-1 is the `start color`, color-n is the `end color`.

    <start-pos>: start point
    <end-pos>: end point. 
    Those two attributes defines a line where the gradient paints along. If the attribute is not specified,
    the gradient will be paint along a horizontal line inside the shape currently drawing.

    <spreadMethod>: pad, repeat, reflect

Example: [https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Gradients](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Gradients)

**Radial Gradient**

The radial gradient will be painted from `focal point` to the edge of a circle defined by `center point` and `radius`. The `start color` will be painted in `focal point` and the `end color` will be painted in the edge of the circle.

    pen/fill-pen radial color-1 <offset> color-2 <offset> ... color-n <offset> <center-pos radius> <focal-pos> <spreadMethod>
    
    color-1 <offset> .. color-n <offset>: gradient stops. color-1 is the `start color`, color-n is the `end color`.

    <center-pos radius>: center point and radius.
    Those two attributes define a circle where the gradient paints inside. If the attribute is not specified, 
    the gradient will be paint in the center of the shape currently drawing.

    <focal-pos>: focal point. If the attribute not be specified, it's assumed to be at the same place as the center point.

    <spreadMethod>: pad, repeat, reflect

![radial gradient](https://mdn.mozillademos.org/files/727/SVG_Radial_Grandient_Focus_Example.png)

**Pattern**

    pen/fill-pen pattern ... TBD: how to specify a pattern, check SVG
    Description: TBD

**Bitmap**

    pen/fill-pen bitmap image! <crop-rect>
    Description: TBD

## Pen Transformation

When using above pens, we can perform some transformation on them:

    rotate pen angle
    scale  pen scale-x scale-y