The colors on charts is very important because can make the difference to have an understandable result or not.

Usually the colors are managed as string, following the syntax defined for CSS, but sometimes this is annoying because its' easier to have the name of the color.

**Charba** provides a package [org.pepstock.charba.client.colors](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/package-summary.html) with:

  * [IsColor](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/IsColor.html) interface to manage colors
  * [Color](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/Color.html) entity to create and manage colors
  * 2 enumerations with
     * all [color names](Colors#html-color-names-table) defined for HTML, by enumeration [HtmlColor](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/HtmlColor.html)
     * all [color names](Colors#gwt-material-color-table) defined for GWT Material, by enumeration [GwtMaterialColor](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/GwtMaterialColor.html)

**Charba**is using [IsColor](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/IsColor.html) and colors as string in the methods where you must define a color.

## Building colors

Even if the usual method is to use strings with are representing colors. Leveraging on colors structure of Charba, you can use color as objects, defined your base colors and play with transparency without creating for a specific string every time.

The [IsColor](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/IsColor.html) interface (and then all colors defined out of the box) has got a method which returns a another color instance, based from source one, as following:

```java
// it can be a static reference
Color myColor = new Color(255,0,0);
// new color based on previous one, which is immutable.
IsColor myColorWithAlpha = myColor.alpha(0.2D);
```
 
Another interesting utility the [ColorBuilder](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/ColorBuilder.html) which can create IsColor instances by a string.

```java
// parses color and creates new color.
// by HEX representation
IsColor myColorHex = ColorBuilder.parse("#FF0000");
// by RGB representation
IsColor myColorRGB = ColorBuilder.parse("rgb(255, 0, 0)");
// by RGBA representation
IsColor myColorRGBA = ColorBuilder.parse("rgba(255, 0, 0, 0.5)");
// by HSL representation
IsColor myColorHSL = ColorBuilder.parse("hsl(100, 100%, 50%)");
// by HSLA representation
IsColor myColorHSLA = ColorBuilder.parse("hsla(100, 100%, 50%, 0.5)");
// by color names representation
IsColor myColorName = ColorBuilder.parse("red");
```

The parser of [ColorBuilder](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/ColorBuilder.html) is able to parse color string representation by HEX, RGB, RGBA, HSL and HSLA.

The parser can also use HTML color names, the only one defined inside of enumeration [HtmlColor](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/HtmlColor.html). 

## Patterns

A pattern represents an opaque object, based on an image, that it can be used to fill or stroke proeprties of a dataset chart.

Apart of the image, to create a pattern you could decide how to repeat the pattern's image. Possible values are:

  * ["repeat"](http://www.gwtproject.org/javadoc/latest/com/google/gwt/canvas/dom/client/Context2d.Repetition.html#REPEAT) (both directions)
  * ["repeat-x"](http://www.gwtproject.org/javadoc/latest/com/google/gwt/canvas/dom/client/Context2d.Repetition.html#REPEAT_X) (horizontal only)
  * ["repeat-y"](http://www.gwtproject.org/javadoc/latest/com/google/gwt/canvas/dom/client/Context2d.Repetition.html#REPEAT_Y) (vertical only)
  * ["no-repeat"](http://www.gwtproject.org/javadoc/latest/com/google/gwt/canvas/dom/client/Context2d.Repetition.html#NO_REPEAT) (neither direction)

If repetition is not specified creating a pattern, a value of ["repeat"](http://www.gwtproject.org/javadoc/latest/com/google/gwt/canvas/dom/client/Context2d.Repetition.html#REPEAT) will be used.

A pattern is an alternative option is to configure a dataset by [Pattern](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/Pattern.html) object, instead of using a color.

[[images/pattern.png|align=center]]

**Pay attention** that patterns are available ONLY at dataset level.

For example, if you wanted to fill a dataset with a pattern from an image you could do the following:

```java
LineDataset dataset = new LineDataset();
      
Pattern pattern = new Pattern(Images.INSTANCE.pattern());
      
dataset.setBackgroundColor(pattern);
dataset.setBorderColor(HtmlColor.Black);
...
dataset.setFill(Fill.origin);
```

where Images.INSTANCE.pattern() is a method of a ClientBundle, where the image is inside the project, as following:


```java
public interface Images extends ClientBundle {

   /**
    * Static reference to be used everywhere.
    */
   Images INSTANCE = GWT.create(Images.class);

   /**
    */
   @Source("/images/crossline-lines.png")
   ImageResource pattern();
```

To avoid to have patterns without loaded images, it's suggested to pre-fetch the images at starting of application, as following, leveraging on GWT [Image](http://www.gwtproject.org/javadoc/latest/com/google/gwt/user/client/ui/Image.html#prefetch-com.google.gwt.safehtml.shared.SafeUri-):

```java
// loads images
Image.prefetch(Images.INSTANCE.pattern().getSafeUri());
```

### Tile builder

**Charba** provides a tile builders which can easily generate canvas or **Charba** patterns with a set of shapes in order to use them in datasets.

[[images/tiles.png|align=center]]

The main class to use this feature is [TilesBuilder](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/tiles/TilesBuilder.html) which provides a set of methods to get a tile as canvas pattern or as **Charba** pattern which can be used into datasets.

```java
DoughnutDataset dataset = chart.newDataset();

Pattern p1 = TilesBuilder.get().createPattern(Shape.square, "#0000FF");
Pattern p2 = TilesBuilder.get().createPattern(Shape.verticalZigzag, "#FFFFFF");
Pattern p3 = TilesBuilder.get().createPattern(Shape.diagonal, "#FF0000");
Pattern p4 = TilesBuilder.get().createPattern(Shape.ring, "#OOFFOO");

dataset.setBackgroundColor(p1, p2, p3, p4);
```

The tiles builder can also create canvas patterns to use wherever you want in your application:

```java
CanvasPattern canvasPattern = TilesBuilder.get().createTile(Shape.square, "#0000FF");
```

This is the [list](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/tiles/Shape.html) of shapes out-of-the-box:

  * backSlashedLine
  * box
  * cross
  * crossDash
  * dash
  * diagonal
  * diamond
  * diamondBox
  * disc
  * dot
  * dotDash
  * doubleDiagonal
  * emptyStar
  * invertedDiagonal
  * invertedDoubleDiagonal
  * invertedTriangle
  * line
  * plus
  * ring
  * slashedLine
  * solid
  * star
  * square
  * triangle
  * weave
  * zigzag
  * verticalLine
  * verticalZigzag

There is also another shape which can use an image and apply (scaling it) into tile, by [ImageShape](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/tiles/ImageShape.html). The vantage is that we can decide the background of the image if it has got a transparent background.

```java
ImageShape imageShape = new ImageShape(Images.INSTANCE.myImage());
...		
Pattern pattern = TilesBuilder.get().createPattern(imageShape, "#990099");
...
```

The tiles builder has got a default configuration which can be updated in order that new configuration can be used for all tiles.

The complete configuration items are described by following table:

| Name | Type | Default  | Description
| ---- | ---- | -------- | -----------
| shape | [Shape](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/tiles/Shape.html) | Shape.square | the shape to apply on tile
| backgroundColor | String - [IsColor](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/IsColor.html) | rgba(100, 100, 100, 0.7) | the background color of tile
| shapeColor | String - [IsColor](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/IsColor.html) | rgba(255, 255, 255, 0.8) | the shape color on tile
| size | int | 20 | the size of the tile (always a square). The minimum size for a tile is **10**.
| lineCap | [LineCap](http://www.gwtproject.org/javadoc/latest/com/google/gwt/canvas/dom/client/Context2d.LineCap.html) | LineCap.ROUND | determines the shape used to draw the end points of lines
| lineJoin | [LineJoin](http://www.gwtproject.org/javadoc/latest/com/google/gwt/canvas/dom/client/Context2d.LineJoin.html) | LineJoin.ROUND | determines the shape used to join two line segments where they meet

## Gradients

A gradient is a special type of image that consists of a progressive transition between two or more colors.

[[images/radialGradient.png|align=center]]

The gradient data type is defined with one of the types listed below.

 * **Linear** where transitions colors progressively along an imaginary line. 
 * **Radial** where transitions colors progressively from a center point (origin).
 
As with any interpolation involving colors, gradients are calculated in the alpha-premultiplied color space. This prevents unexpected shades of gray from appearing when both the color and the opacity are changing.

**Charba** enables the usage of gradient providing some helpful configuration in order to the user to do not use any dimensions or calculate them.

The gradient is mapped into [Gradient](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/Gradient.html), which can configure both Linear and Radial gradients.

**Pay attention** that gradients are available ONLY at dataset level.

### Gradient types

Every gradient must be created setting which type represents. The [gradient type](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/GradientType.html) must be passed to constructor of new gradient. If omitted, the default is [linear](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/GradientType.html#linear).

### Gradient orientation

The **Charba** gradient implementation doesn't provide you to define the imaginary line or the direction from center but provides you a predefined sets of value, which can be used to create the canvas gradient.

The orientation values of the imaginary line or the direction from/to center are defined into an enumeration, [gradient orientation](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/GradientOrientation.html).

<table style="border-width: 1px;">
	<tr>
		<th>Name</th>
		<th>Gradient Type</th>
		<th>Description</th>
		<th></th>
	</tr>
	<tr>
		<td>topDown</td>
		<td>Linear</td>
		<td>From top to bottom (vertical)</td>
		<td><img src="https://raw.githubusercontent.com/wiki/pepstock-org/Charba/images/topDown.png"/></td>
	</tr>
	<tr>
		<td>bottomUp</td>
		<td>Linear</td>
		<td>From bottom to to (vertical)</td>
		<td><img src="https://raw.githubusercontent.com/wiki/pepstock-org/Charba/images/bottomUp.png"/></td>
	</tr>
	<tr>
		<td>leftRight</td>
		<td>Linear</td>
		<td>From left to right (horizontal)</td>
		<td><img src="https://raw.githubusercontent.com/wiki/pepstock-org/Charba/images/leftRight.png"/></td>
	</tr>
	<tr>
		<td>rightLeft</td>
		<td>Linear</td>
		<td>From right to left (horizontal)</td>
		<td><img src="https://raw.githubusercontent.com/wiki/pepstock-org/Charba/images/rightLeft.png"/></td>
	</tr>
	<tr>
		<td>topRight</td>
		<td>Linear</td>
		<td>From top(left) to right(bottom) (diagonal)</td>
		<td><img src="https://raw.githubusercontent.com/wiki/pepstock-org/Charba/images/topRight.png"/></td>
	</tr>
	<tr>
		<td>bottomLeft</td>
		<td>Linear</td>
		<td>From bottom(right) to left(top) (diagonal)</td>
		<td><img src="https://raw.githubusercontent.com/wiki/pepstock-org/Charba/images/bottomLeft.png"/></td>
	</tr>
	<tr>
		<td>topLeft</td>
		<td>Linear</td>
		<td>From top(right) to left(bottom) (diagonal)</td>
		<td><img src="https://raw.githubusercontent.com/wiki/pepstock-org/Charba/images/topLeft.png"/></td>
	</tr>
	<tr>
		<td>bottomRight</td>
		<td>Linear</td>
		<td>From bottom(left) to right(top) (diagonal)</td>
		<td><img src="https://raw.githubusercontent.com/wiki/pepstock-org/Charba/images/bottomRight.png"/></td>
	</tr>
	<tr>
		<td>inOut</td>
		<td>Radial</td>
		<td>From center to the borders</td>
		<td><img src="https://raw.githubusercontent.com/wiki/pepstock-org/Charba/images/inOut.png"/></td>
	</tr>	
	<tr>
		<td>outIn</td>
		<td>Radial</td>
		<td>From borders to the center</td>
		<td><img src="https://raw.githubusercontent.com/wiki/pepstock-org/Charba/images/outIn.png"/></td>
	</tr>	
</table>

### Gradient scope

The **Charba** gradient implementation doesn't provide you to define the imaginary line or the direction from center but provides you a predefined sets of value, which can be used to create the canvas gradient.

The dimension of the area to use to calculate the gradient are defined into an enumeration, [gradient scope](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/GradientScope.html).

<table style="border-width: 1px;">
	<tr style="background-color:">
		<th>Name</th>
		<th>Description</th>
		<th></th>
	</tr>
	<tr>
		<td>canvas</td>
		<td>Uses the whole dimension of canvas</td>
		<td><img src="https://raw.githubusercontent.com/wiki/pepstock-org/Charba/images/canvas.png"/></td>
	</tr>
	<tr>
		<td>chart</td>
		<td>Uses the whole dimension of chart</td>
		<td><img src="https://raw.githubusercontent.com/wiki/pepstock-org/Charba/images/chart.png"/></td>
	</tr>
</table>

### Adding colors to gradient

[[images/linearGradient.png|align=center]]

To complete a gradient configuration, you need to set a list of colors, adds a new color stop to the gradient, setting the offset, as value between 0 and 1 for where the color stop is located, and the color at the stop, as following:

```java
Gradient gradient  = new Gradient(GradientType.linear, GradientOrientation.leftRight, GradientScope.chart);
// setting the 2 colors and their offset
gradient.addColorStop(0, HtmlColor.Orange);
gradient.addColorStop(0.5, HtmlColor.Yellow);
gradient.addColorStop(1, HtmlColor.Purple);

// or setting the 2 colors directly
// with offset 0 and 1
gradient.addColorsStartStop(HtmlColor.Orange, HtmlColor.Purple);
```

### Resizing and Gradients

**Charba** recalculated the gradients every time the dimension of chart or canvas occurs. In this way it maintains always the gradients even if the chart has got a different size comparing with it at creation time.

This is a difference comparing with CHART.js behavior where you define the gradient at configuration but is not responsive.

## Filling modes

Both [line](ChartLine) and [radar](ChartRadar) charts support a `fill` option on the dataset object which can be used to create area between two datasets or a dataset and a boundary.

### Filling modes

**Charba** is providing an enumeration for fixed [filling modes](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/enum/Fill.html). 

On top of these, you can set other kind of filling mode, as following:

| Mode | Type | Values |
| :--- | :--- | :--- |
| Absolute dataset index | int | `1`, `2`, `3`, ... |
| Relative dataset index | String | `"-1"`, `"-2"`, `"+1"`, ... |

[[images/fillingMode.png|align=center]]

To get absolute dataset index, you can get it by `Fill.getFill(int)` and you get a IsFill mode that you can set to **Charba** configuration.

To get relative dataset index, you can get it by `Fill.getFill(String)` and you get a IsFill mode that you can set to **Charba** configuration.

Furthermore **Charba** configuration enables the possibility to set directly absolute or relative filling mode, by `setFill(int)` or `setFill(String)` methods. 

## HTML color names table

| Name | Hex  | RGB  | Color |
| :--- | :--- | :--- | :---- |
| AliceBlue | #F0F8FF | rgb(240,248,255) | ![#F0F8FF](https://placehold.it/150x24/F0F8FF/000000?text=+) |
| AntiqueWhite | #FAEBD7 | rgb(250,235,215) | ![#FAEBD7](https://placehold.it/150x24/FAEBD7/000000?text=+) |
| Aqua | #00FFFF | rgb(0,255,255) | ![#00FFFF](https://placehold.it/150x24/00FFFF/000000?text=+) |
| Aquamarine | #7FFFD4 | rgb(127,255,212) | ![#7FFFD4](https://placehold.it/150x24/7FFFD4/000000?text=+) |
| Azure | #F0FFFF | rgb(240,255,255) | ![#F0FFFF](https://placehold.it/150x24/F0FFFF/000000?text=+) |
| Beige | #F5F5DC | rgb(245,245,220) | ![#F5F5DC](https://placehold.it/150x24/F5F5DC/000000?text=+) |
| Bisque | #FFE4C4 | rgb(255,228,196) | ![#FFE4C4](https://placehold.it/150x24/FFE4C4/000000?text=+) |
| Black | #000000 | rgb(0,0,0) | ![#000000](https://placehold.it/150x24/000000/000000?text=+) |
| BlanchedAlmond | #FFEBCD | rgb(255,235,205) | ![#FFEBCD](https://placehold.it/150x24/FFEBCD/000000?text=+) |
| Blue | #0000FF | rgb(0,0,255) | ![#0000FF](https://placehold.it/150x24/0000FF/000000?text=+) |
| BlueViolet | #8A2BE2 | rgb(138,43,226) | ![#8A2BE2](https://placehold.it/150x24/8A2BE2/000000?text=+) |
| Brown | #A52A2A | rgb(165,42,42) | ![#A52A2A](https://placehold.it/150x24/A52A2A/000000?text=+) |
| BurlyWood | #DEB887 | rgb(222,184,135) | ![#DEB887](https://placehold.it/150x24/DEB887/000000?text=+) |
| CadetBlue | #5F9EA0 | rgb(95,158,160) | ![#5F9EA0](https://placehold.it/150x24/5F9EA0/000000?text=+) |
| Chartreuse | #7FFF00 | rgb(127,255,0) | ![#7FFF00](https://placehold.it/150x24/7FFF00/000000?text=+) |
| Chocolate | #D2691E | rgb(210,105,30) | ![#D2691E](https://placehold.it/150x24/D2691E/000000?text=+) |
| Coral | #FF7F50 | rgb(255,127,80) | ![#FF7F50](https://placehold.it/150x24/FF7F50/000000?text=+) |
| CornflowerBlue | #6495ED | rgb(100,149,237) | ![#6495ED](https://placehold.it/150x24/6495ED/000000?text=+) |
| Cornsilk | #FFF8DC | rgb(255,248,220) | ![#FFF8DC](https://placehold.it/150x24/FFF8DC/000000?text=+) |
| Crimson | #DC143C | rgb(220,20,60) | ![#DC143C](https://placehold.it/150x24/DC143C/000000?text=+) |
| Cyan | #00FFFF | rgb(0,255,255) | ![#00FFFF](https://placehold.it/150x24/00FFFF/000000?text=+) |
| DarkBlue | #00008B | rgb(0,0,139) | ![#00008B](https://placehold.it/150x24/00008B/000000?text=+) |
| DarkCyan | #008B8B | rgb(0,139,139) | ![#008B8B](https://placehold.it/150x24/008B8B/000000?text=+) |
| DarkGoldenRod | #B8860B | rgb(184,134,11) | ![#B8860B](https://placehold.it/150x24/B8860B/000000?text=+) |
| DarkGray | #A9A9A9 | rgb(169,169,169) | ![#A9A9A9](https://placehold.it/150x24/A9A9A9/000000?text=+) |
| DarkGrey | #A9A9A9 | rgb(169,169,169) | ![#A9A9A9](https://placehold.it/150x24/A9A9A9/000000?text=+) |
| DarkGreen | #006400 | rgb(0,100,0) | ![#006400](https://placehold.it/150x24/006400/000000?text=+) |
| DarkKhaki | #BDB76B | rgb(189,183,107) | ![#BDB76B](https://placehold.it/150x24/BDB76B/000000?text=+) |
| DarkMagenta | #8B008B | rgb(139,0,139) | ![#8B008B](https://placehold.it/150x24/8B008B/000000?text=+) |
| DarkOliveGreen | #556B2F | rgb(85,107,47) | ![#556B2F](https://placehold.it/150x24/556B2F/000000?text=+) |
| DarkOrange | #FF8C00 | rgb(255,140,0) | ![#FF8C00](https://placehold.it/150x24/FF8C00/000000?text=+) |
| DarkOrchid | #9932CC | rgb(153,50,204) | ![#9932CC](https://placehold.it/150x24/9932CC/000000?text=+) |
| DarkRed | #8B0000 | rgb(139,0,0) | ![#8B0000](https://placehold.it/150x24/8B0000/000000?text=+) |
| DarkSalmon | #E9967A | rgb(233,150,122) | ![#E9967A](https://placehold.it/150x24/E9967A/000000?text=+) |
| DarkSeaGreen | #8FBC8F | rgb(143,188,143) | ![#8FBC8F](https://placehold.it/150x24/8FBC8F/000000?text=+) |
| DarkSlateBlue | #483D8B | rgb(72,61,139) | ![#483D8B](https://placehold.it/150x24/483D8B/000000?text=+) |
| DarkSlateGray | #2F4F4F | rgb(47,79,79) | ![#2F4F4F](https://placehold.it/150x24/2F4F4F/000000?text=+) |
| DarkSlateGrey | #2F4F4F | rgb(47,79,79) | ![#2F4F4F](https://placehold.it/150x24/2F4F4F/000000?text=+) |
| DarkTurquoise | #00CED1 | rgb(0,206,209) | ![#00CED1](https://placehold.it/150x24/00CED1/000000?text=+) |
| DarkViolet | #9400D3 | rgb(148,0,211) | ![#9400D3](https://placehold.it/150x24/9400D3/000000?text=+) |
| DeepPink | #FF1493 | rgb(255,20,147) | ![#FF1493](https://placehold.it/150x24/FF1493/000000?text=+) |
| DeepSkyBlue | #00BFFF | rgb(0,191,255) | ![#00BFFF](https://placehold.it/150x24/00BFFF/000000?text=+) |
| DimGray | #696969 | rgb(105,105,105) | ![#696969](https://placehold.it/150x24/696969/000000?text=+) |
| DimGrey | #696969 | rgb(105,105,105) | ![#696969](https://placehold.it/150x24/696969/000000?text=+) |
| DodgerBlue | #1E90FF | rgb(30,144,255) | ![#1E90FF](https://placehold.it/150x24/1E90FF/000000?text=+) |
| FireBrick | #B22222 | rgb(178,34,34) | ![#B22222](https://placehold.it/150x24/B22222/000000?text=+) |
| FloralWhite | #FFFAF0 | rgb(255,250,240) | ![#FFFAF0](https://placehold.it/150x24/FFFAF0/000000?text=+) |
| ForestGreen | #228B22 | rgb(34,139,34) | ![#228B22](https://placehold.it/150x24/228B22/000000?text=+) |
| Fuchsia | #FF00FF | rgb(255,0,255) | ![#FF00FF](https://placehold.it/150x24/FF00FF/000000?text=+) |
| Gainsboro | #DCDCDC | rgb(220,220,220) | ![#DCDCDC](https://placehold.it/150x24/DCDCDC/000000?text=+) |
| GhostWhite | #F8F8FF | rgb(248,248,255) | ![#F8F8FF](https://placehold.it/150x24/F8F8FF/000000?text=+) |
| Gold | #FFD700 | rgb(255,215,0) | ![#FFD700](https://placehold.it/150x24/FFD700/000000?text=+) |
| GoldenRod | #DAA520 | rgb(218,165,32) | ![#DAA520](https://placehold.it/150x24/DAA520/000000?text=+) |
| Gray | #808080 | rgb(128,128,128) | ![#808080](https://placehold.it/150x24/808080/000000?text=+) |
| Grey | #808080 | rgb(128,128,128) | ![#808080](https://placehold.it/150x24/808080/000000?text=+) |
| Green | #008000 | rgb(0,128,0) | ![#008000](https://placehold.it/150x24/008000/000000?text=+) |
| GreenYellow | #ADFF2F | rgb(173,255,47) | ![#ADFF2F](https://placehold.it/150x24/ADFF2F/000000?text=+) |
| HoneyDew | #F0FFF0 | rgb(240,255,240) | ![#F0FFF0](https://placehold.it/150x24/F0FFF0/000000?text=+) |
| HotPink | #FF69B4 | rgb(255,105,180) | ![#FF69B4](https://placehold.it/150x24/FF69B4/000000?text=+) |
| IndianRed | #CD5C5C | rgb(205,92,92) | ![#CD5C5C](https://placehold.it/150x24/CD5C5C/000000?text=+) |
| Indigo | #4B0082 | rgb(75,0,130) | ![#4B0082](https://placehold.it/150x24/4B0082/000000?text=+) |
| Ivory | #FFFFF0 | rgb(255,255,240) | ![#FFFFF0](https://placehold.it/150x24/FFFFF0/000000?text=+) |
| Khaki | #F0E68C | rgb(240,230,140) | ![#F0E68C](https://placehold.it/150x24/F0E68C/000000?text=+) |
| Lavender | #E6E6FA | rgb(230,230,250) | ![#E6E6FA](https://placehold.it/150x24/E6E6FA/000000?text=+) |
| LavenderBlush | #FFF0F5 | rgb(255,240,245) | ![#FFF0F5](https://placehold.it/150x24/FFF0F5/000000?text=+) |
| LawnGreen | #7CFC00 | rgb(124,252,0) | ![#7CFC00](https://placehold.it/150x24/7CFC00/000000?text=+) |
| LemonChiffon | #FFFACD | rgb(255,250,205) | ![#FFFACD](https://placehold.it/150x24/FFFACD/000000?text=+) |
| LightBlue | #ADD8E6 | rgb(173,216,230) | ![#ADD8E6](https://placehold.it/150x24/ADD8E6/000000?text=+) |
| LightCoral | #F08080 | rgb(240,128,128) | ![#F08080](https://placehold.it/150x24/F08080/000000?text=+) |
| LightCyan | #E0FFFF | rgb(224,255,255) | ![#E0FFFF](https://placehold.it/150x24/E0FFFF/000000?text=+) |
| LightGoldenRodYellow | #FAFAD2 | rgb(250,250,210) | ![#FAFAD2](https://placehold.it/150x24/FAFAD2/000000?text=+) |
| LightGray | #D3D3D3 | rgb(211,211,211) | ![#D3D3D3](https://placehold.it/150x24/D3D3D3/000000?text=+) |
| LightGrey | #D3D3D3 | rgb(211,211,211) | ![#D3D3D3](https://placehold.it/150x24/D3D3D3/000000?text=+) |
| LightGreen | #90EE90 | rgb(144,238,144) | ![#90EE90](https://placehold.it/150x24/90EE90/000000?text=+) |
| LightPink | #FFB6C1 | rgb(255,182,193) | ![#FFB6C1](https://placehold.it/150x24/FFB6C1/000000?text=+) |
| LightSalmon | #FFA07A | rgb(255,160,122) | ![#FFA07A](https://placehold.it/150x24/FFA07A/000000?text=+) |
| LightSeaGreen | #20B2AA | rgb(32,178,170) | ![#20B2AA](https://placehold.it/150x24/20B2AA/000000?text=+) |
| LightSkyBlue | #87CEFA | rgb(135,206,250) | ![#87CEFA](https://placehold.it/150x24/87CEFA/000000?text=+) |
| LightSlateGray | #778899 | rgb(119,136,153) | ![#778899](https://placehold.it/150x24/778899/000000?text=+) |
| LightSlateGrey | #778899 | rgb(119,136,153) | ![#778899](https://placehold.it/150x24/778899/000000?text=+) |
| LightSteelBlue | #B0C4DE | rgb(176,196,222) | ![#B0C4DE](https://placehold.it/150x24/B0C4DE/000000?text=+) |
| LightYellow | #FFFFE0 | rgb(255,255,224) | ![#FFFFE0](https://placehold.it/150x24/FFFFE0/000000?text=+) |
| Lime | #00FF00 | rgb(0,255,0) | ![#00FF00](https://placehold.it/150x24/00FF00/000000?text=+) |
| LimeGreen | #32CD32 | rgb(50,205,50) | ![#32CD32](https://placehold.it/150x24/32CD32/000000?text=+) |
| Linen | #FAF0E6 | rgb(250,240,230) | ![#FAF0E6](https://placehold.it/150x24/FAF0E6/000000?text=+) |
| Magenta | #FF00FF | rgb(255,0,255) | ![#FF00FF](https://placehold.it/150x24/FF00FF/000000?text=+) |
| Maroon | #800000 | rgb(128,0,0) | ![#800000](https://placehold.it/150x24/800000/000000?text=+) |
| MediumAquaMarine | #66CDAA | rgb(102,205,170) | ![#66CDAA](https://placehold.it/150x24/66CDAA/000000?text=+) |
| MediumBlue | #0000CD | rgb(0,0,205) | ![#0000CD](https://placehold.it/150x24/0000CD/000000?text=+) |
| MediumOrchid | #BA55D3 | rgb(186,85,211) | ![#BA55D3](https://placehold.it/150x24/BA55D3/000000?text=+) |
| MediumPurple | #9370DB | rgb(147,112,219) | ![#9370DB](https://placehold.it/150x24/9370DB/000000?text=+) |
| MediumSeaGreen | #3CB371 | rgb(60,179,113) | ![#3CB371](https://placehold.it/150x24/3CB371/000000?text=+) |
| MediumSlateBlue | #7B68EE | rgb(123,104,238) | ![#7B68EE](https://placehold.it/150x24/7B68EE/000000?text=+) |
| MediumSpringGreen | #00FA9A | rgb(0,250,154) | ![#00FA9A](https://placehold.it/150x24/00FA9A/000000?text=+) |
| MediumTurquoise | #48D1CC | rgb(72,209,204) | ![#48D1CC](https://placehold.it/150x24/48D1CC/000000?text=+) |
| MediumVioletRed | #C71585 | rgb(199,21,133) | ![#C71585](https://placehold.it/150x24/C71585/000000?text=+) |
| MidnightBlue | #191970 | rgb(25,25,112) | ![#191970](https://placehold.it/150x24/191970/000000?text=+) |
| MintCream | #F5FFFA | rgb(245,255,250) | ![#F5FFFA](https://placehold.it/150x24/F5FFFA/000000?text=+) |
| MistyRose | #FFE4E1 | rgb(255,228,225) | ![#FFE4E1](https://placehold.it/150x24/FFE4E1/000000?text=+) |
| Moccasin | #FFE4B5 | rgb(255,228,181) | ![#FFE4B5](https://placehold.it/150x24/FFE4B5/000000?text=+) |
| NavajoWhite | #FFDEAD | rgb(255,222,173) | ![#FFDEAD](https://placehold.it/150x24/FFDEAD/000000?text=+) |
| Navy | #000080 | rgb(0,0,128) | ![#000080](https://placehold.it/150x24/000080/000000?text=+) |
| OldLace | #FDF5E6 | rgb(253,245,230) | ![#FDF5E6](https://placehold.it/150x24/FDF5E6/000000?text=+) |
| Olive | #808000 | rgb(128,128,0) | ![#808000](https://placehold.it/150x24/808000/000000?text=+) |
| OliveDrab | #6B8E23 | rgb(107,142,35) | ![#6B8E23](https://placehold.it/150x24/6B8E23/000000?text=+) |
| Orange | #FFA500 | rgb(255,165,0) | ![#FFA500](https://placehold.it/150x24/FFA500/000000?text=+) |
| OrangeRed | #FF4500 | rgb(255,69,0) | ![#FF4500](https://placehold.it/150x24/FF4500/000000?text=+) |
| Orchid | #DA70D6 | rgb(218,112,214) | ![#DA70D6](https://placehold.it/150x24/DA70D6/000000?text=+) |
| PaleGoldenRod | #EEE8AA | rgb(238,232,170) | ![#EEE8AA](https://placehold.it/150x24/EEE8AA/000000?text=+) |
| PaleGreen | #98FB98 | rgb(152,251,152) | ![#98FB98](https://placehold.it/150x24/98FB98/000000?text=+) |
| PaleTurquoise | #AFEEEE | rgb(175,238,238) | ![#AFEEEE](https://placehold.it/150x24/AFEEEE/000000?text=+) |
| PaleVioletRed | #DB7093 | rgb(219,112,147) | ![#DB7093](https://placehold.it/150x24/DB7093/000000?text=+) |
| PapayaWhip | #FFEFD5 | rgb(255,239,213) | ![#FFEFD5](https://placehold.it/150x24/FFEFD5/000000?text=+) |
| PeachPuff | #FFDAB9 | rgb(255,218,185) | ![#FFDAB9](https://placehold.it/150x24/FFDAB9/000000?text=+) |
| Peru | #CD853F | rgb(205,133,63) | ![#CD853F](https://placehold.it/150x24/CD853F/000000?text=+) |
| Pink | #FFC0CB | rgb(255,192,203) | ![#FFC0CB](https://placehold.it/150x24/FFC0CB/000000?text=+) |
| Plum | #DDA0DD | rgb(221,160,221) | ![#DDA0DD](https://placehold.it/150x24/DDA0DD/000000?text=+) |
| PowderBlue | #B0E0E6 | rgb(176,224,230) | ![#B0E0E6](https://placehold.it/150x24/B0E0E6/000000?text=+) |
| Purple | #800080 | rgb(128,0,128) | ![#800080](https://placehold.it/150x24/800080/000000?text=+) |
| RebeccaPurple | #663399 | rgb(102,51,153) | ![#663399](https://placehold.it/150x24/663399/000000?text=+) |
| Red | #FF0000 | rgb(255,0,0) | ![#FF0000](https://placehold.it/150x24/FF0000/000000?text=+) |
| RosyBrown | #BC8F8F | rgb(188,143,143) | ![#BC8F8F](https://placehold.it/150x24/BC8F8F/000000?text=+) |
| RoyalBlue | #4169E1 | rgb(65,105,225) | ![#4169E1](https://placehold.it/150x24/4169E1/000000?text=+) |
| SaddleBrown | #8B4513 | rgb(139,69,19) | ![#8B4513](https://placehold.it/150x24/8B4513/000000?text=+) |
| Salmon | #FA8072 | rgb(250,128,114) | ![#FA8072](https://placehold.it/150x24/FA8072/000000?text=+) |
| SandyBrown | #F4A460 | rgb(244,164,96) | ![#F4A460](https://placehold.it/150x24/F4A460/000000?text=+) |
| SeaGreen | #2E8B57 | rgb(46,139,87) | ![#2E8B57](https://placehold.it/150x24/2E8B57/000000?text=+) |
| SeaShell | #FFF5EE | rgb(255,245,238) | ![#FFF5EE](https://placehold.it/150x24/FFF5EE/000000?text=+) |
| Sienna | #A0522D | rgb(160,82,45) | ![#A0522D](https://placehold.it/150x24/A0522D/000000?text=+) |
| Silver | #C0C0C0 | rgb(192,192,192) | ![#C0C0C0](https://placehold.it/150x24/C0C0C0/000000?text=+) |
| SkyBlue | #87CEEB | rgb(135,206,235) | ![#87CEEB](https://placehold.it/150x24/87CEEB/000000?text=+) |
| SlateBlue | #6A5ACD | rgb(106,90,205) | ![#6A5ACD](https://placehold.it/150x24/6A5ACD/000000?text=+) |
| SlateGray | #708090 | rgb(112,128,144) | ![#708090](https://placehold.it/150x24/708090/000000?text=+) |
| SlateGrey | #708090 | rgb(112,128,144) | ![#708090](https://placehold.it/150x24/708090/000000?text=+) |
| Snow | #FFFAFA | rgb(255,250,250) | ![#FFFAFA](https://placehold.it/150x24/FFFAFA/000000?text=+) |
| SpringGreen | #00FF7F | rgb(0,255,127) | ![#00FF7F](https://placehold.it/150x24/00FF7F/000000?text=+) |
| SteelBlue | #4682B4 | rgb(70,130,180) | ![#4682B4](https://placehold.it/150x24/4682B4/000000?text=+) |
| Tan | #D2B48C | rgb(210,180,140) | ![#D2B48C](https://placehold.it/150x24/D2B48C/000000?text=+) |
| Teal | #008080 | rgb(0,128,128) | ![#008080](https://placehold.it/150x24/008080/000000?text=+) |
| Thistle | #D8BFD8 | rgb(216,191,216) | ![#D8BFD8](https://placehold.it/150x24/D8BFD8/000000?text=+) |
| Tomato | #FF6347 | rgb(255,99,71) | ![#FF6347](https://placehold.it/150x24/FF6347/000000?text=+) |
| Turquoise | #40E0D0 | rgb(64,224,208) | ![#40E0D0](https://placehold.it/150x24/40E0D0/000000?text=+) |
| Violet | #EE82EE | rgb(238,130,238) | ![#EE82EE](https://placehold.it/150x24/EE82EE/000000?text=+) |
| Wheat | #F5DEB3 | rgb(245,222,179) | ![#F5DEB3](https://placehold.it/150x24/F5DEB3/000000?text=+) |
| White | #FFFFFF | rgb(255,255,255) | ![#FFFFFF](https://placehold.it/150x24/FFFFFF/000000?text=+) |
| WhiteSmoke | #F5F5F5 | rgb(245,245,245) | ![#F5F5F5](https://placehold.it/150x24/F5F5F5/000000?text=+) |
| Yellow | #FFFF00 | rgb(255,255,0) | ![#FFFF00](https://placehold.it/150x24/FFFF00/000000?text=+) |
| YellowGreen | #9ACD32 | rgb(154,205,50) | ![#9ACD32](https://placehold.it/150x24/9ACD32/000000?text=+) |

## GWT Material color table

| Name | Hex  | RGB  | Color |
| :--- | :--- | :--- | :---- |
| RED_LIGHTEN_5 | #ffebee | rgb(255,235,238) | ![#ffebee](https://placehold.it/150x24/ffebee/000000?text=+) |
| RED_LIGHTEN_4 | #ffcdd2 | rgb(255,205,210) | ![#ffcdd2](https://placehold.it/150x24/ffcdd2/000000?text=+) |
| RED_LIGHTEN_3 | #ef9a9a | rgb(239,154,154) | ![#ef9a9a](https://placehold.it/150x24/ef9a9a/000000?text=+) |
| RED_LIGHTEN_2 | #e57373 | rgb(229,115,115) | ![#e57373](https://placehold.it/150x24/e57373/000000?text=+) |
| RED_LIGHTEN_1 | #ef5350 | rgb(239,83,80) | ![#ef5350](https://placehold.it/150x24/ef5350/000000?text=+) |
| RED | #f44336 | rgb(244,67,54) | ![#f44336](https://placehold.it/150x24/f44336/000000?text=+) |
| RED_DARKEN_1 | #e53935 | rgb(229,57,53) | ![#e53935](https://placehold.it/150x24/e53935/000000?text=+) |
| RED_DARKEN_2 | #d32f2f | rgb(211,47,47) | ![#d32f2f](https://placehold.it/150x24/d32f2f/000000?text=+) |
| RED_DARKEN_3 | #c62828 | rgb(198,40,40) | ![#c62828](https://placehold.it/150x24/c62828/000000?text=+) |
| RED_DARKEN_4 | #b71c1c | rgb(183,28,28) | ![#b71c1c](https://placehold.it/150x24/b71c1c/000000?text=+) |
| RED_ACCENT_1 | #ff8a80 | rgb(255,138,128) | ![#ff8a80](https://placehold.it/150x24/ff8a80/000000?text=+) |
| RED_ACCENT_2 | #ff5252 | rgb(255,82,82) | ![#ff5252](https://placehold.it/150x24/ff5252/000000?text=+) |
| RED_ACCENT_3 | #ff1744 | rgb(255,23,68) | ![#ff1744](https://placehold.it/150x24/ff1744/000000?text=+) |
| RED_ACCENT_4 | #d50000 | rgb(213,0,0) | ![#d50000](https://placehold.it/150x24/d50000/000000?text=+) |
| PINK_LIGHTEN_5 | #fce4ec | rgb(252,228,236) | ![#fce4ec](https://placehold.it/150x24/fce4ec/000000?text=+) |
| PINK_LIGHTEN_4 | #f8bbd0 | rgb(248,187,208) | ![#f8bbd0](https://placehold.it/150x24/f8bbd0/000000?text=+) |
| PINK_LIGHTEN_3 | #f48fb1 | rgb(244,143,177) | ![#f48fb1](https://placehold.it/150x24/f48fb1/000000?text=+) |
| PINK_LIGHTEN_2 | #f06292 | rgb(240,98,146) | ![#f06292](https://placehold.it/150x24/f06292/000000?text=+) |
| PINK_LIGHTEN_1 | #ec407a | rgb(236,64,122) | ![#ec407a](https://placehold.it/150x24/ec407a/000000?text=+) |
| PINK | #e91e63 | rgb(233,30,99) | ![#e91e63](https://placehold.it/150x24/e91e63/000000?text=+) |
| PINK_DARKEN_1 | #d81b60 | rgb(216,27,96) | ![#d81b60](https://placehold.it/150x24/d81b60/000000?text=+) |
| PINK_DARKEN_2 | #c2185b | rgb(194,24,91) | ![#c2185b](https://placehold.it/150x24/c2185b/000000?text=+) |
| PINK_DARKEN_3 | #ad1457 | rgb(173,20,87) | ![#ad1457](https://placehold.it/150x24/ad1457/000000?text=+) |
| PINK_DARKEN_4 | #880e4f | rgb(136,14,79) | ![#880e4f](https://placehold.it/150x24/880e4f/000000?text=+) |
| PINK_ACCENT_1 | #ff80ab | rgb(255,128,171) | ![#ff80ab](https://placehold.it/150x24/ff80ab/000000?text=+) |
| PINK_ACCENT_2 | #ff4081 | rgb(255,64,129) | ![#ff4081](https://placehold.it/150x24/ff4081/000000?text=+) |
| PINK_ACCENT_3 | #f50057 | rgb(245,0,87) | ![#f50057](https://placehold.it/150x24/f50057/000000?text=+) |
| PINK_ACCENT_4 | #c51162 | rgb(197,17,98) | ![#c51162](https://placehold.it/150x24/c51162/000000?text=+) |
| PURPLE_LIGHTEN_5 | #f3e5f5 | rgb(243,229,245) | ![#f3e5f5](https://placehold.it/150x24/f3e5f5/000000?text=+) |
| PURPLE_LIGHTEN_4 | #e1bee7 | rgb(225,190,231) | ![#e1bee7](https://placehold.it/150x24/e1bee7/000000?text=+) |
| PURPLE_LIGHTEN_3 | #ce93d8 | rgb(206,147,216) | ![#ce93d8](https://placehold.it/150x24/ce93d8/000000?text=+) |
| PURPLE_LIGHTEN_2 | #ba68c8 | rgb(186,104,200) | ![#ba68c8](https://placehold.it/150x24/ba68c8/000000?text=+) |
| PURPLE_LIGHTEN_1 | #ab47bc | rgb(171,71,188) | ![#ab47bc](https://placehold.it/150x24/ab47bc/000000?text=+) |
| PURPLE | #9c27b0 | rgb(156,39,176) | ![#9c27b0](https://placehold.it/150x24/9c27b0/000000?text=+) |
| PURPLE_DARKEN_1 | #8e24aa | rgb(142,36,170) | ![#8e24aa](https://placehold.it/150x24/8e24aa/000000?text=+) |
| PURPLE_DARKEN_2 | #7b1fa2 | rgb(123,31,162) | ![#7b1fa2](https://placehold.it/150x24/7b1fa2/000000?text=+) |
| PURPLE_DARKEN_3 | #6a1b9a | rgb(106,27,154) | ![#6a1b9a](https://placehold.it/150x24/6a1b9a/000000?text=+) |
| PURPLE_DARKEN_4 | #4a148c | rgb(74,20,140) | ![#4a148c](https://placehold.it/150x24/4a148c/000000?text=+) |
| PURPLE_ACCENT_1 | #ea80fc | rgb(234,128,252) | ![#ea80fc](https://placehold.it/150x24/ea80fc/000000?text=+) |
| PURPLE_ACCENT_2 | #e040fb | rgb(224,64,251) | ![#e040fb](https://placehold.it/150x24/e040fb/000000?text=+) |
| PURPLE_ACCENT_3 | #d500f9 | rgb(213,0,249) | ![#d500f9](https://placehold.it/150x24/d500f9/000000?text=+) |
| PURPLE_ACCENT_4 | #aa00ff | rgb(170,0,255) | ![#aa00ff](https://placehold.it/150x24/aa00ff/000000?text=+) |
| DEEP_PURPLE_LIGHTEN_5 | #ede7f6 | rgb(237,231,246) | ![#ede7f6](https://placehold.it/150x24/ede7f6/000000?text=+) |
| DEEP_PURPLE_LIGHTEN_4 | #d1c4e9 | rgb(209,196,233) | ![#d1c4e9](https://placehold.it/150x24/d1c4e9/000000?text=+) |
| DEEP_PURPLE_LIGHTEN_3 | #b39ddb | rgb(179,157,219) | ![#b39ddb](https://placehold.it/150x24/b39ddb/000000?text=+) |
| DEEP_PURPLE_LIGHTEN_2 | #9575cd | rgb(149,117,205) | ![#9575cd](https://placehold.it/150x24/9575cd/000000?text=+) |
| DEEP_PURPLE_LIGHTEN_1 | #7e57c2 | rgb(126,87,194) | ![#7e57c2](https://placehold.it/150x24/7e57c2/000000?text=+) |
| DEEP_PURPLE | #673ab7 | rgb(103,58,183) | ![#673ab7](https://placehold.it/150x24/673ab7/000000?text=+) |
| DEEP_PURPLE_DARKEN_1 | #5e35b1 | rgb(94,53,177) | ![#5e35b1](https://placehold.it/150x24/5e35b1/000000?text=+) |
| DEEP_PURPLE_DARKEN_2 | #512da8 | rgb(81,45,168) | ![#512da8](https://placehold.it/150x24/512da8/000000?text=+) |
| DEEP_PURPLE_DARKEN_3 | #4527a0 | rgb(69,39,160) | ![#4527a0](https://placehold.it/150x24/4527a0/000000?text=+) |
| DEEP_PURPLE_DARKEN_4 | #311b92 | rgb(49,27,146) | ![#311b92](https://placehold.it/150x24/311b92/000000?text=+) |
| DEEP_PURPLE_ACCENT_1 | #b388ff | rgb(179,136,255) | ![#b388ff](https://placehold.it/150x24/b388ff/000000?text=+) |
| DEEP_PURPLE_ACCENT_2 | #7c4dff | rgb(124,77,255) | ![#7c4dff](https://placehold.it/150x24/7c4dff/000000?text=+) |
| DEEP_PURPLE_ACCENT_3 | #651fff | rgb(101,31,255) | ![#651fff](https://placehold.it/150x24/651fff/000000?text=+) |
| DEEP_PURPLE_ACCENT_4 | #6200ea | rgb(98,0,234) | ![#6200ea](https://placehold.it/150x24/6200ea/000000?text=+) |
| INDIGO_LIGHTEN_5 | #e8eaf6 | rgb(232,234,246) | ![#e8eaf6](https://placehold.it/150x24/e8eaf6/000000?text=+) |
| INDIGO_LIGHTEN_4 | #c5cae9 | rgb(197,202,233) | ![#c5cae9](https://placehold.it/150x24/c5cae9/000000?text=+) |
| INDIGO_LIGHTEN_3 | #9fa8da | rgb(159,168,218) | ![#9fa8da](https://placehold.it/150x24/9fa8da/000000?text=+) |
| INDIGO_LIGHTEN_2 | #7986cb | rgb(121,134,203) | ![#7986cb](https://placehold.it/150x24/7986cb/000000?text=+) |
| INDIGO_LIGHTEN_1 | #5c6bc0 | rgb(92,107,192) | ![#5c6bc0](https://placehold.it/150x24/5c6bc0/000000?text=+) |
| INDIGO | #3f51b5 | rgb(63,81,181) | ![#3f51b5](https://placehold.it/150x24/3f51b5/000000?text=+) |
| INDIGO_DARKEN_1 | #3949ab | rgb(57,73,171) | ![#3949ab](https://placehold.it/150x24/3949ab/000000?text=+) |
| INDIGO_DARKEN_2 | #303f9f | rgb(48,63,159) | ![#303f9f](https://placehold.it/150x24/303f9f/000000?text=+) |
| INDIGO_DARKEN_3 | #283593 | rgb(40,53,147) | ![#283593](https://placehold.it/150x24/283593/000000?text=+) |
| INDIGO_DARKEN_4 | #1a237e | rgb(26,35,126) | ![#1a237e](https://placehold.it/150x24/1a237e/000000?text=+) |
| INDIGO_ACCENT_1 | #8c9eff | rgb(140,158,255) | ![#8c9eff](https://placehold.it/150x24/8c9eff/000000?text=+) |
| INDIGO_ACCENT_2 | #536dfe | rgb(83,109,254) | ![#536dfe](https://placehold.it/150x24/536dfe/000000?text=+) |
| INDIGO_ACCENT_3 | #3d5afe | rgb(61,90,254) | ![#3d5afe](https://placehold.it/150x24/3d5afe/000000?text=+) |
| INDIGO_ACCENT_4 | #304ffe | rgb(48,79,254) | ![#304ffe](https://placehold.it/150x24/304ffe/000000?text=+) |
| BLUE_LIGHTEN_5 | #e3f2fd | rgb(227,242,253) | ![#e3f2fd](https://placehold.it/150x24/e3f2fd/000000?text=+) |
| BLUE_LIGHTEN_4 | #bbdefb | rgb(187,222,251) | ![#bbdefb](https://placehold.it/150x24/bbdefb/000000?text=+) |
| BLUE_LIGHTEN_3 | #90caf9 | rgb(144,202,249) | ![#90caf9](https://placehold.it/150x24/90caf9/000000?text=+) |
| BLUE_LIGHTEN_2 | #64b5f6 | rgb(100,181,246) | ![#64b5f6](https://placehold.it/150x24/64b5f6/000000?text=+) |
| BLUE_LIGHTEN_1 | #42a5f5 | rgb(66,165,245) | ![#42a5f5](https://placehold.it/150x24/42a5f5/000000?text=+) |
| BLUE | #2196f3 | rgb(33,150,243) | ![#2196f3](https://placehold.it/150x24/2196f3/000000?text=+) |
| BLUE_DARKEN_1 | #1e88e5 | rgb(30,136,229) | ![#1e88e5](https://placehold.it/150x24/1e88e5/000000?text=+) |
| BLUE_DARKEN_2 | #1976d2 | rgb(25,118,210) | ![#1976d2](https://placehold.it/150x24/1976d2/000000?text=+) |
| BLUE_DARKEN_3 | #1565c0 | rgb(21,101,192) | ![#1565c0](https://placehold.it/150x24/1565c0/000000?text=+) |
| BLUE_DARKEN_4 | #0d47a1 | rgb(13,71,161) | ![#0d47a1](https://placehold.it/150x24/0d47a1/000000?text=+) |
| BLUE_ACCENT_1 | #82b1ff | rgb(130,177,255) | ![#82b1ff](https://placehold.it/150x24/82b1ff/000000?text=+) |
| BLUE_ACCENT_2 | #448aff | rgb(68,138,255) | ![#448aff](https://placehold.it/150x24/448aff/000000?text=+) |
| BLUE_ACCENT_3 | #2979ff | rgb(41,121,255) | ![#2979ff](https://placehold.it/150x24/2979ff/000000?text=+) |
| BLUE_ACCENT_4 | #2962ff | rgb(41,98,255) | ![#2962ff](https://placehold.it/150x24/2962ff/000000?text=+) |
| LIGHT_BLUE_LIGHTEN_5 | #e1f5fe | rgb(225,245,254) | ![#e1f5fe](https://placehold.it/150x24/e1f5fe/000000?text=+) |
| LIGHT_BLUE_LIGHTEN_4 | #b3e5fc | rgb(179,229,252) | ![#b3e5fc](https://placehold.it/150x24/b3e5fc/000000?text=+) |
| LIGHT_BLUE_LIGHTEN_3 | #81d4fa | rgb(129,212,250) | ![#81d4fa](https://placehold.it/150x24/81d4fa/000000?text=+) |
| LIGHT_BLUE_LIGHTEN_2 | #4fc3f7 | rgb(79,195,247) | ![#4fc3f7](https://placehold.it/150x24/4fc3f7/000000?text=+) |
| LIGHT_BLUE_LIGHTEN_1 | #29b6f6 | rgb(41,182,246) | ![#29b6f6](https://placehold.it/150x24/29b6f6/000000?text=+) |
| LIGHT_BLUE | #03a9f4 | rgb(3,169,244) | ![#03a9f4](https://placehold.it/150x24/03a9f4/000000?text=+) |
| LIGHT_BLUE_DARKEN_1 | #039be5 | rgb(3,155,229) | ![#039be5](https://placehold.it/150x24/039be5/000000?text=+) |
| LIGHT_BLUE_DARKEN_2 | #0288d1 | rgb(2,136,209) | ![#0288d1](https://placehold.it/150x24/0288d1/000000?text=+) |
| LIGHT_BLUE_DARKEN_3 | #0277bd | rgb(2,119,189) | ![#0277bd](https://placehold.it/150x24/0277bd/000000?text=+) |
| LIGHT_BLUE_DARKEN_4 | #01579b | rgb(1,87,155) | ![#01579b](https://placehold.it/150x24/01579b/000000?text=+) |
| LIGHT_BLUE_ACCENT_1 | #80d8ff | rgb(128,216,255) | ![#80d8ff](https://placehold.it/150x24/80d8ff/000000?text=+) |
| LIGHT_BLUE_ACCENT_2 | #40c4ff | rgb(64,196,255) | ![#40c4ff](https://placehold.it/150x24/40c4ff/000000?text=+) |
| LIGHT_BLUE_ACCENT_3 | #00b0ff | rgb(0,176,255) | ![#00b0ff](https://placehold.it/150x24/00b0ff/000000?text=+) |
| LIGHT_BLUE_ACCENT_4 | #0091ea | rgb(0,145,234) | ![#0091ea](https://placehold.it/150x24/0091ea/000000?text=+) |
| CYAN_LIGHTEN_5 | #e0f7fa | rgb(224,247,250) | ![#e0f7fa](https://placehold.it/150x24/e0f7fa/000000?text=+) |
| CYAN_LIGHTEN_4 | #b2ebf2 | rgb(178,235,242) | ![#b2ebf2](https://placehold.it/150x24/b2ebf2/000000?text=+) |
| CYAN_LIGHTEN_3 | #80deea | rgb(128,222,234) | ![#80deea](https://placehold.it/150x24/80deea/000000?text=+) |
| CYAN_LIGHTEN_2 | #4dd0e1 | rgb(77,208,225) | ![#4dd0e1](https://placehold.it/150x24/4dd0e1/000000?text=+) |
| CYAN_LIGHTEN_1 | #26c6da | rgb(38,198,218) | ![#26c6da](https://placehold.it/150x24/26c6da/000000?text=+) |
| CYAN | #00bcd4 | rgb(0,188,212) | ![#00bcd4](https://placehold.it/150x24/00bcd4/000000?text=+) |
| CYAN_DARKEN_1 | #00acc1 | rgb(0,172,193) | ![#00acc1](https://placehold.it/150x24/00acc1/000000?text=+) |
| CYAN_DARKEN_2 | #0097a7 | rgb(0,151,167) | ![#0097a7](https://placehold.it/150x24/0097a7/000000?text=+) |
| CYAN_DARKEN_3 | #00838f | rgb(0,131,143) | ![#00838f](https://placehold.it/150x24/00838f/000000?text=+) |
| CYAN_DARKEN_4 | #006064 | rgb(0,96,100) | ![#006064](https://placehold.it/150x24/006064/000000?text=+) |
| CYAN_ACCENT_1 | #84ffff | rgb(132,255,255) | ![#84ffff](https://placehold.it/150x24/84ffff/000000?text=+) |
| CYAN_ACCENT_2 | #18ffff | rgb(24,255,255) | ![#18ffff](https://placehold.it/150x24/18ffff/000000?text=+) |
| CYAN_ACCENT_3 | #00e5ff | rgb(0,229,255) | ![#00e5ff](https://placehold.it/150x24/00e5ff/000000?text=+) |
| CYAN_ACCENT_4 | #00b8d4 | rgb(0,184,212) | ![#00b8d4](https://placehold.it/150x24/00b8d4/000000?text=+) |
| TEAL_LIGHTEN_5 | #e0f2f1 | rgb(224,242,241) | ![#e0f2f1](https://placehold.it/150x24/e0f2f1/000000?text=+) |
| TEAL_LIGHTEN_4 | #b2dfdb | rgb(178,223,219) | ![#b2dfdb](https://placehold.it/150x24/b2dfdb/000000?text=+) |
| TEAL_LIGHTEN_3 | #80cbc4 | rgb(128,203,196) | ![#80cbc4](https://placehold.it/150x24/80cbc4/000000?text=+) |
| TEAL_LIGHTEN_2 | #4db6ac | rgb(77,182,172) | ![#4db6ac](https://placehold.it/150x24/4db6ac/000000?text=+) |
| TEAL_LIGHTEN_1 | #26a69a | rgb(38,166,154) | ![#26a69a](https://placehold.it/150x24/26a69a/000000?text=+) |
| TEAL | #009688 | rgb(0,150,136) | ![#009688](https://placehold.it/150x24/009688/000000?text=+) |
| TEAL_DARKEN_1 | #00897b | rgb(0,137,123) | ![#00897b](https://placehold.it/150x24/00897b/000000?text=+) |
| TEAL_DARKEN_2 | #00796b | rgb(0,121,107) | ![#00796b](https://placehold.it/150x24/00796b/000000?text=+) |
| TEAL_DARKEN_3 | #00695c | rgb(0,105,92) | ![#00695c](https://placehold.it/150x24/00695c/000000?text=+) |
| TEAL_DARKEN_4 | #004d40 | rgb(0,77,64) | ![#004d40](https://placehold.it/150x24/004d40/000000?text=+) |
| TEAL_ACCENT_1 | #a7ffeb | rgb(167,255,235) | ![#a7ffeb](https://placehold.it/150x24/a7ffeb/000000?text=+) |
| TEAL_ACCENT_2 | #64ffda | rgb(100,255,218) | ![#64ffda](https://placehold.it/150x24/64ffda/000000?text=+) |
| TEAL_ACCENT_3 | #1de9b6 | rgb(29,233,182) | ![#1de9b6](https://placehold.it/150x24/1de9b6/000000?text=+) |
| TEAL_ACCENT_4 | #00bfa5 | rgb(0,191,165) | ![#00bfa5](https://placehold.it/150x24/00bfa5/000000?text=+) |
| GREEN_LIGHTEN_5 | #e8f5e9 | rgb(232,245,233) | ![#e8f5e9](https://placehold.it/150x24/e8f5e9/000000?text=+) |
| GREEN_LIGHTEN_4 | #c8e6c9 | rgb(200,230,201) | ![#c8e6c9](https://placehold.it/150x24/c8e6c9/000000?text=+) |
| GREEN_LIGHTEN_3 | #a5d6a7 | rgb(165,214,167) | ![#a5d6a7](https://placehold.it/150x24/a5d6a7/000000?text=+) |
| GREEN_LIGHTEN_2 | #81c784 | rgb(129,199,132) | ![#81c784](https://placehold.it/150x24/81c784/000000?text=+) |
| GREEN_LIGHTEN_1 | #66bb6a | rgb(102,187,106) | ![#66bb6a](https://placehold.it/150x24/66bb6a/000000?text=+) |
| GREEN | #4caf50 | rgb(76,175,80) | ![#4caf50](https://placehold.it/150x24/4caf50/000000?text=+) |
| GREEN_DARKEN_1 | #43a047 | rgb(67,160,71) | ![#43a047](https://placehold.it/150x24/43a047/000000?text=+) |
| GREEN_DARKEN_2 | #388e3c | rgb(56,142,60) | ![#388e3c](https://placehold.it/150x24/388e3c/000000?text=+) |
| GREEN_DARKEN_3 | #2e7d32 | rgb(46,125,50) | ![#2e7d32](https://placehold.it/150x24/2e7d32/000000?text=+) |
| GREEN_DARKEN_4 | #1b5e20 | rgb(27,94,32) | ![#1b5e20](https://placehold.it/150x24/1b5e20/000000?text=+) |
| GREEN_ACCENT_1 | #b9f6ca | rgb(185,246,202) | ![#b9f6ca](https://placehold.it/150x24/b9f6ca/000000?text=+) |
| GREEN_ACCENT_2 | #69f0ae | rgb(105,240,174) | ![#69f0ae](https://placehold.it/150x24/69f0ae/000000?text=+) |
| GREEN_ACCENT_3 | #00e676 | rgb(0,230,118) | ![#00e676](https://placehold.it/150x24/00e676/000000?text=+) |
| GREEN_ACCENT_4 | #00c853 | rgb(0,200,83) | ![#00c853](https://placehold.it/150x24/00c853/000000?text=+) |
| LIGHT_GREEN_LIGHTEN_5 | #f1f8e9 | rgb(241,248,233) | ![#f1f8e9](https://placehold.it/150x24/f1f8e9/000000?text=+) |
| LIGHT_GREEN_LIGHTEN_4 | #dcedc8 | rgb(220,237,200) | ![#dcedc8](https://placehold.it/150x24/dcedc8/000000?text=+) |
| LIGHT_GREEN_LIGHTEN_3 | #c5e1a5 | rgb(197,225,165) | ![#c5e1a5](https://placehold.it/150x24/c5e1a5/000000?text=+) |
| LIGHT_GREEN_LIGHTEN_2 | #aed581 | rgb(174,213,129) | ![#aed581](https://placehold.it/150x24/aed581/000000?text=+) |
| LIGHT_GREEN_LIGHTEN_1 | #9ccc65 | rgb(156,204,101) | ![#9ccc65](https://placehold.it/150x24/9ccc65/000000?text=+) |
| LIGHT_GREEN | #8bc34a | rgb(139,195,74) | ![#8bc34a](https://placehold.it/150x24/8bc34a/000000?text=+) |
| LIGHT_GREEN_DARKEN_1 | #7cb342 | rgb(124,179,66) | ![#7cb342](https://placehold.it/150x24/7cb342/000000?text=+) |
| LIGHT_GREEN_DARKEN_2 | #689f38 | rgb(104,159,56) | ![#689f38](https://placehold.it/150x24/689f38/000000?text=+) |
| LIGHT_GREEN_DARKEN_3 | #558b2f | rgb(85,139,47) | ![#558b2f](https://placehold.it/150x24/558b2f/000000?text=+) |
| LIGHT_GREEN_DARKEN_4 | #33691e | rgb(51,105,30) | ![#33691e](https://placehold.it/150x24/33691e/000000?text=+) |
| LIGHT_GREEN_ACCENT_1 | #ccff90 | rgb(204,255,144) | ![#ccff90](https://placehold.it/150x24/ccff90/000000?text=+) |
| LIGHT_GREEN_ACCENT_2 | #b2ff59 | rgb(178,255,89) | ![#b2ff59](https://placehold.it/150x24/b2ff59/000000?text=+) |
| LIGHT_GREEN_ACCENT_3 | #76ff03 | rgb(118,255,3) | ![#76ff03](https://placehold.it/150x24/76ff03/000000?text=+) |
| LIGHT_GREEN_ACCENT_4 | #64dd17 | rgb(100,221,23) | ![#64dd17](https://placehold.it/150x24/64dd17/000000?text=+) |
| LIME_LIGHTEN_5 | #f9fbe7 | rgb(249,251,231) | ![#f9fbe7](https://placehold.it/150x24/f9fbe7/000000?text=+) |
| LIME_LIGHTEN_4 | #f0f4c3 | rgb(240,244,195) | ![#f0f4c3](https://placehold.it/150x24/f0f4c3/000000?text=+) |
| LIME_LIGHTEN_3 | #e6ee9c | rgb(230,238,156) | ![#e6ee9c](https://placehold.it/150x24/e6ee9c/000000?text=+) |
| LIME_LIGHTEN_2 | #dce775 | rgb(220,231,117) | ![#dce775](https://placehold.it/150x24/dce775/000000?text=+) |
| LIME_LIGHTEN_1 | #d4e157 | rgb(212,225,87) | ![#d4e157](https://placehold.it/150x24/d4e157/000000?text=+) |
| LIME | #cddc39 | rgb(205,220,57) | ![#cddc39](https://placehold.it/150x24/cddc39/000000?text=+) |
| LIME_DARKEN_1 | #c0ca33 | rgb(192,202,51) | ![#c0ca33](https://placehold.it/150x24/c0ca33/000000?text=+) |
| LIME_DARKEN_2 | #afb42b | rgb(175,180,43) | ![#afb42b](https://placehold.it/150x24/afb42b/000000?text=+) |
| LIME_DARKEN_3 | #9e9d24 | rgb(158,157,36) | ![#9e9d24](https://placehold.it/150x24/9e9d24/000000?text=+) |
| LIME_DARKEN_4 | #827717 | rgb(130,119,23) | ![#827717](https://placehold.it/150x24/827717/000000?text=+) |
| LIME_ACCENT_1 | #f4ff81 | rgb(244,255,129) | ![#f4ff81](https://placehold.it/150x24/f4ff81/000000?text=+) |
| LIME_ACCENT_2 | #eeff41 | rgb(238,255,65) | ![#eeff41](https://placehold.it/150x24/eeff41/000000?text=+) |
| LIME_ACCENT_3 | #c6ff00 | rgb(198,255,0) | ![#c6ff00](https://placehold.it/150x24/c6ff00/000000?text=+) |
| LIME_ACCENT_4 | #aeea00 | rgb(174,234,0) | ![#aeea00](https://placehold.it/150x24/aeea00/000000?text=+) |
| YELLOW_LIGHTEN_5 | #fffde7 | rgb(255,253,231) | ![#fffde7](https://placehold.it/150x24/fffde7/000000?text=+) |
| YELLOW_LIGHTEN_4 | #fff9c4 | rgb(255,249,196) | ![#fff9c4](https://placehold.it/150x24/fff9c4/000000?text=+) |
| YELLOW_LIGHTEN_3 | #fff59d | rgb(255,245,157) | ![#fff59d](https://placehold.it/150x24/fff59d/000000?text=+) |
| YELLOW_LIGHTEN_2 | #fff176 | rgb(255,241,118) | ![#fff176](https://placehold.it/150x24/fff176/000000?text=+) |
| YELLOW_LIGHTEN_1 | #ffee58 | rgb(255,238,88) | ![#ffee58](https://placehold.it/150x24/ffee58/000000?text=+) |
| YELLOW | #ffeb3b | rgb(255,235,59) | ![#ffeb3b](https://placehold.it/150x24/ffeb3b/000000?text=+) |
| YELLOW_DARKEN_1 | #fdd835 | rgb(253,216,53) | ![#fdd835](https://placehold.it/150x24/fdd835/000000?text=+) |
| YELLOW_DARKEN_2 | #fbc02d | rgb(251,192,45) | ![#fbc02d](https://placehold.it/150x24/fbc02d/000000?text=+) |
| YELLOW_DARKEN_3 | #f9a825 | rgb(249,168,37) | ![#f9a825](https://placehold.it/150x24/f9a825/000000?text=+) |
| YELLOW_DARKEN_4 | #f57f17 | rgb(245,127,23) | ![#f57f17](https://placehold.it/150x24/f57f17/000000?text=+) |
| YELLOW_ACCENT_1 | #ffff8d | rgb(255,255,141) | ![#ffff8d](https://placehold.it/150x24/ffff8d/000000?text=+) |
| YELLOW_ACCENT_2 | #ffff00 | rgb(255,255,0) | ![#ffff00](https://placehold.it/150x24/ffff00/000000?text=+) |
| YELLOW_ACCENT_3 | #ffea00 | rgb(255,234,0) | ![#ffea00](https://placehold.it/150x24/ffea00/000000?text=+) |
| YELLOW_ACCENT_4 | #ffd600 | rgb(255,214,0) | ![#ffd600](https://placehold.it/150x24/ffd600/000000?text=+) |
| AMBER_LIGHTEN_5 | #fff8e1 | rgb(255,248,225) | ![#fff8e1](https://placehold.it/150x24/fff8e1/000000?text=+) |
| AMBER_LIGHTEN_4 | #ffecb3 | rgb(255,236,179) | ![#ffecb3](https://placehold.it/150x24/ffecb3/000000?text=+) |
| AMBER_LIGHTEN_3 | #ffe082 | rgb(255,224,130) | ![#ffe082](https://placehold.it/150x24/ffe082/000000?text=+) |
| AMBER_LIGHTEN_2 | #ffd54f | rgb(255,213,79) | ![#ffd54f](https://placehold.it/150x24/ffd54f/000000?text=+) |
| AMBER_LIGHTEN_1 | #ffca28 | rgb(255,202,40) | ![#ffca28](https://placehold.it/150x24/ffca28/000000?text=+) |
| AMBER | #ffc107 | rgb(255,193,7) | ![#ffc107](https://placehold.it/150x24/ffc107/000000?text=+) |
| AMBER_DARKEN_1 | #ffb300 | rgb(255,179,0) | ![#ffb300](https://placehold.it/150x24/ffb300/000000?text=+) |
| AMBER_DARKEN_2 | #ffa000 | rgb(255,160,0) | ![#ffa000](https://placehold.it/150x24/ffa000/000000?text=+) |
| AMBER_DARKEN_3 | #ff8f00 | rgb(255,143,0) | ![#ff8f00](https://placehold.it/150x24/ff8f00/000000?text=+) |
| AMBER_DARKEN_4 | #ff6f00 | rgb(255,111,0) | ![#ff6f00](https://placehold.it/150x24/ff6f00/000000?text=+) |
| AMBER_ACCENT_1 | #ffe57f | rgb(255,229,127) | ![#ffe57f](https://placehold.it/150x24/ffe57f/000000?text=+) |
| AMBER_ACCENT_2 | #ffd740 | rgb(255,215,64) | ![#ffd740](https://placehold.it/150x24/ffd740/000000?text=+) |
| AMBER_ACCENT_3 | #ffc400 | rgb(255,196,0) | ![#ffc400](https://placehold.it/150x24/ffc400/000000?text=+) |
| AMBER_ACCENT_4 | #ffab00 | rgb(255,171,0) | ![#ffab00](https://placehold.it/150x24/ffab00/000000?text=+) |
| ORANGE_LIGHTEN_5 | #fff3e0 | rgb(255,243,224) | ![#fff3e0](https://placehold.it/150x24/fff3e0/000000?text=+) |
| ORANGE_LIGHTEN_4 | #ffe0b2 | rgb(255,224,178) | ![#ffe0b2](https://placehold.it/150x24/ffe0b2/000000?text=+) |
| ORANGE_LIGHTEN_3 | #ffcc80 | rgb(255,204,128) | ![#ffcc80](https://placehold.it/150x24/ffcc80/000000?text=+) |
| ORANGE_LIGHTEN_2 | #ffb74d | rgb(255,183,77) | ![#ffb74d](https://placehold.it/150x24/ffb74d/000000?text=+) |
| ORANGE_LIGHTEN_1 | #ffa726 | rgb(255,167,38) | ![#ffa726](https://placehold.it/150x24/ffa726/000000?text=+) |
| ORANGE | #ff9800 | rgb(255,152,0) | ![#ff9800](https://placehold.it/150x24/ff9800/000000?text=+) |
| ORANGE_DARKEN_1 | #fb8c00 | rgb(251,140,0) | ![#fb8c00](https://placehold.it/150x24/fb8c00/000000?text=+) |
| ORANGE_DARKEN_2 | #f57c00 | rgb(245,124,0) | ![#f57c00](https://placehold.it/150x24/f57c00/000000?text=+) |
| ORANGE_DARKEN_3 | #ef6c00 | rgb(239,108,0) | ![#ef6c00](https://placehold.it/150x24/ef6c00/000000?text=+) |
| ORANGE_DARKEN_4 | #e65100 | rgb(230,81,0) | ![#e65100](https://placehold.it/150x24/e65100/000000?text=+) |
| ORANGE_ACCENT_1 | #ffd180 | rgb(255,209,128) | ![#ffd180](https://placehold.it/150x24/ffd180/000000?text=+) |
| ORANGE_ACCENT_2 | #ffab40 | rgb(255,171,64) | ![#ffab40](https://placehold.it/150x24/ffab40/000000?text=+) |
| ORANGE_ACCENT_3 | #ff9100 | rgb(255,145,0) | ![#ff9100](https://placehold.it/150x24/ff9100/000000?text=+) |
| ORANGE_ACCENT_4 | #ff6d00 | rgb(255,109,0) | ![#ff6d00](https://placehold.it/150x24/ff6d00/000000?text=+) |
| DEEP_ORANGE_LIGHTEN_5 | #fbe9e7 | rgb(251,233,231) | ![#fbe9e7](https://placehold.it/150x24/fbe9e7/000000?text=+) |
| DEEP_ORANGE_LIGHTEN_4 | #ffccbc | rgb(255,204,188) | ![#ffccbc](https://placehold.it/150x24/ffccbc/000000?text=+) |
| DEEP_ORANGE_LIGHTEN_3 | #ffab91 | rgb(255,171,145) | ![#ffab91](https://placehold.it/150x24/ffab91/000000?text=+) |
| DEEP_ORANGE_LIGHTEN_2 | #ff8a65 | rgb(255,138,101) | ![#ff8a65](https://placehold.it/150x24/ff8a65/000000?text=+) |
| DEEP_ORANGE_LIGHTEN_1 | #ff7043 | rgb(255,112,67) | ![#ff7043](https://placehold.it/150x24/ff7043/000000?text=+) |
| DEEP_ORANGE | #ff5722 | rgb(255,87,34) | ![#ff5722](https://placehold.it/150x24/ff5722/000000?text=+) |
| DEEP_ORANGE_DARKEN_1 | #f4511e | rgb(244,81,30) | ![#f4511e](https://placehold.it/150x24/f4511e/000000?text=+) |
| DEEP_ORANGE_DARKEN_2 | #e64a19 | rgb(230,74,25) | ![#e64a19](https://placehold.it/150x24/e64a19/000000?text=+) |
| DEEP_ORANGE_DARKEN_3 | #d84315 | rgb(216,67,21) | ![#d84315](https://placehold.it/150x24/d84315/000000?text=+) |
| DEEP_ORANGE_DARKEN_4 | #bf360c | rgb(191,54,12) | ![#bf360c](https://placehold.it/150x24/bf360c/000000?text=+) |
| DEEP_ORANGE_ACCENT_1 | #ff9e80 | rgb(255,158,128) | ![#ff9e80](https://placehold.it/150x24/ff9e80/000000?text=+) |
| DEEP_ORANGE_ACCENT_2 | #ff6e40 | rgb(255,110,64) | ![#ff6e40](https://placehold.it/150x24/ff6e40/000000?text=+) |
| DEEP_ORANGE_ACCENT_3 | #ff3d00 | rgb(255,61,0) | ![#ff3d00](https://placehold.it/150x24/ff3d00/000000?text=+) |
| DEEP_ORANGE_ACCENT_4 | #dd2c00 | rgb(221,44,0) | ![#dd2c00](https://placehold.it/150x24/dd2c00/000000?text=+) |
| BROWN_LIGHTEN_5 | #efebe9 | rgb(239,235,233) | ![#efebe9](https://placehold.it/150x24/efebe9/000000?text=+) |
| BROWN_LIGHTEN_4 | #d7ccc8 | rgb(215,204,200) | ![#d7ccc8](https://placehold.it/150x24/d7ccc8/000000?text=+) |
| BROWN_LIGHTEN_3 | #bcaaa4 | rgb(188,170,164) | ![#bcaaa4](https://placehold.it/150x24/bcaaa4/000000?text=+) |
| BROWN_LIGHTEN_2 | #a1887f | rgb(161,136,127) | ![#a1887f](https://placehold.it/150x24/a1887f/000000?text=+) |
| BROWN_LIGHTEN_1 | #8d6e63 | rgb(141,110,99) | ![#8d6e63](https://placehold.it/150x24/8d6e63/000000?text=+) |
| BROWN | #795548 | rgb(121,85,72) | ![#795548](https://placehold.it/150x24/795548/000000?text=+) |
| BROWN_DARKEN_1 | #6d4c41 | rgb(109,76,65) | ![#6d4c41](https://placehold.it/150x24/6d4c41/000000?text=+) |
| BROWN_DARKEN_2 | #5d4037 | rgb(93,64,55) | ![#5d4037](https://placehold.it/150x24/5d4037/000000?text=+) |
| BROWN_DARKEN_3 | #4e342e | rgb(78,52,46) | ![#4e342e](https://placehold.it/150x24/4e342e/000000?text=+) |
| BROWN_DARKEN_4 | #3e2723 | rgb(62,39,35) | ![#3e2723](https://placehold.it/150x24/3e2723/000000?text=+) |
| GREY_LIGHTEN_5 | #fafafa | rgb(250,250,250) | ![#fafafa](https://placehold.it/150x24/fafafa/000000?text=+) |
| GREY_LIGHTEN_4 | #f5f5f5 | rgb(245,245,245) | ![#f5f5f5](https://placehold.it/150x24/f5f5f5/000000?text=+) |
| GREY_LIGHTEN_3 | #eeeeee | rgb(238,238,238) | ![#eeeeee](https://placehold.it/150x24/eeeeee/000000?text=+) |
| GREY_LIGHTEN_2 | #e0e0e0 | rgb(224,224,224) | ![#e0e0e0](https://placehold.it/150x24/e0e0e0/000000?text=+) |
| GREY_LIGHTEN_1 | #bdbdbd | rgb(189,189,189) | ![#bdbdbd](https://placehold.it/150x24/bdbdbd/000000?text=+) |
| GREY | #9e9e9e | rgb(158,158,158) | ![#9e9e9e](https://placehold.it/150x24/9e9e9e/000000?text=+) |
| GREY_DARKEN_1 | #757575 | rgb(117,117,117) | ![#757575](https://placehold.it/150x24/757575/000000?text=+) |
| GREY_DARKEN_2 | #616161 | rgb(97,97,97) | ![#616161](https://placehold.it/150x24/616161/000000?text=+) |
| GREY_DARKEN_3 | #424242 | rgb(66,66,66) | ![#424242](https://placehold.it/150x24/424242/000000?text=+) |
| GREY_DARKEN_4 | #212121 | rgb(33,33,33) | ![#212121](https://placehold.it/150x24/212121/000000?text=+) |
| BLUE_GREY_LIGHTEN_5 | #eceff1 | rgb(236,239,241) | ![#eceff1](https://placehold.it/150x24/eceff1/000000?text=+) |
| BLUE_GREY_LIGHTEN_4 | #cfd8dc | rgb(207,216,220) | ![#cfd8dc](https://placehold.it/150x24/cfd8dc/000000?text=+) |
| BLUE_GREY_LIGHTEN_3 | #b0bec5 | rgb(176,190,197) | ![#b0bec5](https://placehold.it/150x24/b0bec5/000000?text=+) |
| BLUE_GREY_LIGHTEN_2 | #90a4ae | rgb(144,164,174) | ![#90a4ae](https://placehold.it/150x24/90a4ae/000000?text=+) |
| BLUE_GREY_LIGHTEN_1 | #78909c | rgb(120,144,156) | ![#78909c](https://placehold.it/150x24/78909c/000000?text=+) |
| BLUE_GREY | #607d8b | rgb(96,125,139) | ![#607d8b](https://placehold.it/150x24/607d8b/000000?text=+) |
| BLUE_GREY_DARKEN_1 | #546e7a | rgb(84,110,122) | ![#546e7a](https://placehold.it/150x24/546e7a/000000?text=+) |
| BLUE_GREY_DARKEN_2 | #455a64 | rgb(69,90,100) | ![#455a64](https://placehold.it/150x24/455a64/000000?text=+) |
| BLUE_GREY_DARKEN_3 | #37474f | rgb(55,71,79) | ![#37474f](https://placehold.it/150x24/37474f/000000?text=+) |
| BLUE_GREY_DARKEN_4 | #263238 | rgb(38,50,56) | ![#263238](https://placehold.it/150x24/263238/000000?text=+) |
| BLACK | #000000 | rgb(0,0,0) | ![#000000](https://placehold.it/150x24/000000/000000?text=+) |
| WHITE | #ffffff | rgb(255,255,255) | ![#ffffff](https://placehold.it/150x24/ffffff/000000?text=+) |

