The colors on charts is very important because can make the difference to have an understandable result or not.

Usually the colors are managed as string, following the syntax defined for CSS, but sometimes this is annoying because its' easier to have the name of the color.

**Charba** provides:

  * [IsColor](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/IsColor.html) interface to manage colors
  * [Color](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/Color.html) entity to create and manage colors
  * 3 enumerations with
     * all [color names](HTMLColorsNames) defined for HTML, by enumeration [HtmlColor](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/HtmlColor.html)
     * all [color names](GWTMaterialColors) defined for GWT Material, by enumeration [GwtMaterialColor](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/GwtMaterialColor.html)
     * first [31 color names](GoogleChartColors) defined for Google Charts, by enumeration [GoogleChartColor](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/GoogleChartColor.html) 
     * all gradients defined by [UiGradients.com](https://uigradients.com), by enumeration [UiGradient](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/UiGradient.html)

**Charba** is using [IsColor](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/IsColor.html) and colors as string in the methods where you must define a color.

## Building colors

Even if the usual method is to use strings which are representing colors, leveraging on colors structure of **Charba**, you can use color as objects, defining your base colors and play with transparency without creating a specific string every time.

The [IsColor](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/IsColor.html) interface (and then all colors defined out of the box) has got a method which returns a another color instance, based from source one, as following:

```java
// it can be a static reference
Color myColor = new Color(255,0,0);
// new color based on previous one, which is immutable.
IsColor myColorWithAlpha = myColor.alpha(0.2D);
// new Color darker from the previous one
IsColor myDarkerColor = myColor.darker();
```
 
Another interesting utility is the [ColorBuilder](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/ColorBuilder.html) which can create IsColor instances by a string.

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

The parser of [ColorBuilder](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/ColorBuilder.html) is able to parse color string representation by HEX, RGB, RGBA, HSL and HSLA.

The parser can also use HTML color names, the only one defined inside of enumeration [HtmlColor](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/HtmlColor.html). 

# Patterns

A pattern represents an opaque object, based on an image, that it can be used to fill or stroke properties of a dataset chart.

Apart of the image, to create a pattern you could decide how to repeat the pattern's image. Possible values are:

  * ["repeat"](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/dom/enums/Repetition.html#REPEAT) (both directions)
  * ["repeat-x"](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/dom/enums/Repetition.html#REPEAT_X) (horizontal only)
  * ["repeat-y"](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/dom/enums/Repetition.html#REPEAT_Y) (vertical only)
  * ["no-repeat"](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/dom/enums/Repetition.html#NO_REPEAT) (neither direction)

If repetition is not specified creating a pattern, a value of ["repeat"](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/dom/enums/Repetition.html#REPEAT) will be used.

A pattern is an alternative option is to configure a dataset by [Pattern](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/Pattern.html) object, instead of using a color.

[[images/pattern.png|align=center]]

For example, if you wanted to fill a dataset with a pattern from an image, you could do the following:

```java
LineDataset dataset = new LineDataset();
// convert a ImageResource into Img
Img img = ImagesHelper.toImg(Images.INSTANCE.pattern());      
Pattern pattern = new Pattern(img);
      
dataset.setBackgroundColor(pattern);
dataset.setBorderColor(HtmlColor.BLACK);
...
dataset.setFill(Fill.origin);
```

where `Images.INSTANCE.pattern()` is a method of a [ClientBundle](http://www.gwtproject.org/javadoc/latest/com/google/gwt/resources/client/ClientBundle.html), where the image is inside the project and using the [ImagesHelper](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/gwt/ImagesHelper.html) can be cast of a [Img](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/dom/elements/Img.html), as following:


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
 
To avoid to have patterns without loaded images, it's suggested to prefetch the images at starting of application, leveraging on GWT [Image](http://www.gwtproject.org/javadoc/latest/com/google/gwt/user/client/ui/Image.html#prefetch-com.google.gwt.safehtml.shared.SafeUri-) as following:

```java
// loads images
Image.prefetch(Images.INSTANCE.pattern().getSafeUri());
```

## Tiles factory

**Charba** provides a tile builders which can easily generate canvas or **Charba** patterns with a set of shapes in order to use them in datasets, instead of colors.

[[images/tiles.png|align=center]]

The main class to use this feature is [TilesFactory](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/tiles/TilesFactory.html) which provides a set of methods to get a tile as canvas pattern or as **Charba** pattern which can be used into datasets.

```java
DoughnutDataset dataset = chart.newDataset();

Pattern p1 = TilesFactory.createPattern(Shape.square, "#0000FF");
Pattern p2 = TilesFactory.createPattern(Shape.verticalZigzag, "#FFFFFF");
Pattern p3 = TilesFactory.createPattern(Shape.diagonal, "#FF0000");
Pattern p4 = TilesFactory.createPattern(Shape.ring, "#OOFFOO");

dataset.setBackgroundColor(p1, p2, p3, p4);
```

The tiles factory can also create canvas patterns to use wherever you want in your application:

```java
CanvasPatternItem canvasPattern = TilesFactory.createTile(Shape.square, "#0000FF");
```

This is the [list](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/tiles/Shape.html) of shapes out-of-the-box:

  * back slashed line
  * box
  * cross
  * cross dash
  * dash
  * diagonal
  * diamond
  * diamond box
  * disc
  * dot
  * dot dash
  * double diagonal
  * empty star
  * inverted diagonal
  * inverted double diagonal
  * inverted triangle
  * line
  * plus
  * ring
  * slashed line
  * solid
  * star
  * square
  * triangle
  * weave
  * zigzag
  * vertical line
  * vertical zigzag

There are other 2 additional shapes, available out of the box.

[ImageShape](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/tiles/ImageShape.html) enables to use an image and apply (scaling it) into tile. The vantage is that we can decide the background of the image if it has got a transparent background.

```java
ImageShape imageShape = new ImageShape(ImagesHelper.toImg(Images.INSTANCE.myImage()));
...		
Pattern pattern = TilesFactory.createPattern(imageShape, "#990099");
...
```

[CharacterShape](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/tiles/CharacterShape.html) enables to use a character (ONLY 1 otherwise you will have an exception) and apply into tile. 

```java
CharacterShape charShape = new CharacterShape("m");
...		
Pattern pattern = TilesFactory.createPattern(charShape, "#990099");
...
```

It is also possible to use [PointStyle](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/enums/PointStyle.html) as shape for a tile.

```java
Pattern pattern = TilesFactory.createPattern(PointStyle.CIRCLE, "#990099");
```

The tiles factory has got a default configuration which can be updated in order that new configuration can be used for all tiles.

The complete configuration items are described by following table:

| Name | Type | Default  | Description
| ---- | ---- | -------- | -----------
| shape | [Shape](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/tiles/Shape.html) | Shape.SQUARE | the shape to apply on tile
| backgroundColor | String - [IsColor](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/IsColor.html) | rgba(100, 100, 100, 0.7) | the background color of tile
| shapeColor | String - [IsColor](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/IsColor.html) | rgba(255, 255, 255, 0.8) | the shape color on tile
| size | int | 20 | the size of the tile (always a square). The minimum size for a tile is **10**.
| lineCap | [CapStyle](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/enums/CapStyle.html) | CapStyle.ROUND | determines the shape used to draw the end points of lines
| lineJoin | [JoinStyle](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/enums/JoinStyle.html) | JoinStyle.ROUND | determines the shape used to join two line segments where they meet

**Charba** provides a [TilesBuilder](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/tiles/TilesBuilder.html) to create tiles using the **set** methods in sequence and get a [pattern](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/Pattern.html) or [CanvasPatternItem](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/dom/elements/CanvasPatternItem.html) at the end of configuration.

```java
// creates a CHARBA pattern
Pattern pattern = TilesBuilder.create().setShape(Shape.EMPTY_STAR).setBackgroundColor("#990099").asPattern();
// creates a canvas pattern
CanvasPatternItem canvasPattern = TilesBuilder.create().setShape(Shape.EMPTY_STAR).setBackgroundColor("#990099").asTile();
```

# Gradients

A gradient is a special type of image that consists of a progressive transition between two or more colors.

[[images/radialGradient.png|align=center]]

The gradient data type is defined with one of the types listed below.

 * **Linear** where transitions colors progressively along an imaginary line. 
 * **Radial** where transitions colors progressively from a center point (origin).
 
As with any interpolation involving colors, gradients are calculated in the alpha-premultiplied color space. This prevents unexpected shades of gray from appearing when both the color and the opacity are changing.

**Charba** enables the usage of gradient providing some helpful configuration in order to enable you to do not use any dimensions or calculate them.

The gradient is mapped into [Gradient](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/Gradient.html), which can configure both linear and radial gradients.

## Gradient types

Every gradient must be created setting which type represents. The [gradient type](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/GradientType.html) must be passed to constructor of new gradient. If omitted, the default is [linear](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/GradientType.html#LINEAR).

## Gradient orientation

The **Charba** gradient implementation doesn't provide you to define the imaginary line or the direction from center but provides you a predefined sets of value, which can be used to create the canvas gradient.

The orientation values of the imaginary line or the direction from/to center are defined into an enumeration, [gradient orientation](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/GradientOrientation.html).

<table style="border-width: 1px;">
	<tr>
		<th>Name</th>
		<th>Gradient Type</th>
		<th>Description</th>
		<th></th>
	</tr>
	<tr>
		<td>TOP_DOWN</td>
		<td>LINEAR</td>
		<td>From top to bottom (vertical)</td>
		<td><img src="https://raw.githubusercontent.com/wiki/pepstock-org/Charba/images/topDown.png"/></td>
	</tr>
	<tr>
		<td>BOTTOM_UP</td>
		<td>LINEAR</td>
		<td>From bottom to to (vertical)</td>
		<td><img src="https://raw.githubusercontent.com/wiki/pepstock-org/Charba/images/bottomUp.png"/></td>
	</tr>
	<tr>
		<td>LEFT_RIGHT</td>
		<td>LINEAR</td>
		<td>From left to right (horizontal)</td>
		<td><img src="https://raw.githubusercontent.com/wiki/pepstock-org/Charba/images/leftRight.png"/></td>
	</tr>
	<tr>
		<td>RIGHT_LEFT</td>
		<td>LINEAR</td>
		<td>From right to left (horizontal)</td>
		<td><img src="https://raw.githubusercontent.com/wiki/pepstock-org/Charba/images/rightLeft.png"/></td>
	</tr>
	<tr>
		<td>TOP_RIGHT</td>
		<td>LINEAR</td>
		<td>From top(left) to right(bottom) (diagonal)</td>
		<td><img src="https://raw.githubusercontent.com/wiki/pepstock-org/Charba/images/topRight.png"/></td>
	</tr>
	<tr>
		<td>BOTTOM_LEFT</td>
		<td>LINEAR</td>
		<td>From bottom(right) to left(top) (diagonal)</td>
		<td><img src="https://raw.githubusercontent.com/wiki/pepstock-org/Charba/images/bottomLeft.png"/></td>
	</tr>
	<tr>
		<td>TOP_LEFT</td>
		<td>LINEAR</td>
		<td>From top(right) to left(bottom) (diagonal)</td>
		<td><img src="https://raw.githubusercontent.com/wiki/pepstock-org/Charba/images/topLeft.png"/></td>
	</tr>
	<tr>
		<td>BOTTOM_RIGHT</td>
		<td>LINEAR</td>
		<td>From bottom(left) to right(top) (diagonal)</td>
		<td><img src="https://raw.githubusercontent.com/wiki/pepstock-org/Charba/images/bottomRight.png"/></td>
	</tr>
	<tr>
		<td>IN_OUT</td>
		<td>RADIAL</td>
		<td>From center to the borders</td>
		<td><img src="https://raw.githubusercontent.com/wiki/pepstock-org/Charba/images/inOut.png"/></td>
	</tr>	
	<tr>
		<td>OUT_IN</td>
		<td>RADIAL</td>
		<td>From borders to the center</td>
		<td><img src="https://raw.githubusercontent.com/wiki/pepstock-org/Charba/images/outIn.png"/></td>
	</tr>	
</table>

## Gradient scope

The **Charba** gradient implementation doesn't provide you to define the imaginary line or the direction from center but provides you a predefined sets of value, which can be used to create the canvas gradient.

The dimension of the area to use to calculate the gradient are defined into an enumeration, [gradient scope](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/colors/GradientScope.html).

<table style="border-width: 1px;">
	<tr style="background-color:">
		<th>Name</th>
		<th>Description</th>
		<th></th>
	</tr>
	<tr>
		<td>CANVAS</td>
		<td>Uses the whole dimension of canvas</td>
		<td><img src="https://raw.githubusercontent.com/wiki/pepstock-org/Charba/images/canvas.png"/></td>
	</tr>
	<tr>
		<td>CHART</td>
		<td>Uses the whole dimension of chart</td>
		<td><img src="https://raw.githubusercontent.com/wiki/pepstock-org/Charba/images/chart.png"/></td>
	</tr>
</table>

## Adding colors to gradient

[[images/linearGradient.png|align=center]]

To complete a gradient configuration, you need to set a list of colors, adds a new color stop to the gradient, setting the offset, as value between 0 and 1 for where the color stop is located, and the color at the stop, as following:

```java
Gradient gradient  = new Gradient(GradientType.LINEAR, GradientOrientation.LEFT_RIGHT, GradientScope.CHART);
// setting the 2 colors and their offset
gradient.addColorStop(0, HtmlColor.ORANGE);
gradient.addColorStop(0.5, HtmlColor.YELLOW);
gradient.addColorStop(1, HtmlColor.PURPLE);

// or setting the 2 colors directly
// with offset 0 and 1
gradient.addColorsStartStop(HtmlColor.ORANGE, HtmlColor.PURPLE);
```

## Resizing and Gradients

**Charba** recalculates the gradients every time the dimension of chart or canvas occurs. In this way it maintains always the gradients even if the chart has got a different size comparing with it at creation time.

This is a difference comparing with [Chart.JS](http://www.chartjs.org/) behavior where you define the gradient at configuration but is not responsive out of the box.

# Filling modes

Both [line](ChartLine) and [radar](ChartRadar) charts support a `fill` option on the dataset object which can be used to create area between two datasets or a dataset and a boundary.

## Filling modes

**Charba** is providing an enumeration for fixed [filling modes](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/enum/Fill.html). 

On top of these, you can set other kind of filling mode, as following:

| Mode | Type | Values |
| :--- | :--- | :--- |
| Absolute dataset index | int | `1`, `2`, `3`, ... |
| Relative dataset index | String | `"-1"`, `"-2"`, `"+1"`, ... |

[[images/fillingMode.png|align=center]]

To get absolute dataset index, you can get it by `Fill.getFill(int)` and you get a IsFill mode that you can set to **Charba** configuration.

To get relative dataset index, you can get it by `Fill.getFill(String)` and you get a IsFill mode that you can set to **Charba** configuration.

Furthermore **Charba** configuration enables the possibility to set directly absolute or relative filling mode, by `setFill(int)` or `setFill(String)` methods. 
