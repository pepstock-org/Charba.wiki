The colors on charts is very important because can make the difference to have an understandable result or not.

Usually the colors are managed as string, following the syntax defined for CSS, but sometimes this is annoying because its' easier to have the name of the color.

**Charba** provides a package [org.pepstock.charba.client.colors](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/colors/package-summary.html) with:

  * [IsColor](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/colors/IsColor.html) interface to manage colors
  * [Color](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/colors/Color.html) entity to create and manage colors
  * 2 enumerations with
     * all [color names](https://www.w3schools.com/colors/colors_names.asp) defined for HTML, by enumeration [HtmlColor](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/colors/HtmlColor.html)
     * all [color names](http://gwtmaterialdesign.github.io/gwt-material-demo/#colors) defined for GWT Material, by enumeration [GwtMaterialColor](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/colors/GwtMaterialColor.html)

**Charba**is using [IsColor](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/colors/IsColor.html) and colors as string in the methods where you must define a color.

## Building colors

Even if the usual method is to use strings with are representing colors. Leveraging on colors structure of Charba, you can use color as objects, defined your base colors and play with transparency without creating for a specific string every time.

The [IsColor](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/colors/IsColor.html) interface (and then all colors defined out of the box) has got a method which returns a another color instance, based from source one, as following:

```java
// it can be a static reference
Color myColor = new Color(255,0,0);
// new color based on previous one, which is immutable.
IsColor myColorWithAlpha = myColor.alpha(0.2D);
```
 
Another interesting utility the [ColorBuilder](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/colors/ColorBuilder.html) which can create IsColor instances by a string.

```java
// parses color and creates new color.
// by HEX representation
IsColor myColorHex = ColorBuilder.parse("#FF0000");
// by RGB representation
IsColor myColorRGB = ColorBuilder.parse("rgb(255, 0, 0)");
// by RGBA representation
IsColor myColorRGBA = ColorBuilder.parse("rgba(255, 0, 0, 0.5)");
// by color names representation
IsColor myColorName = ColorBuilder.parse("red");
```

The parser of [ColorBuilder](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/colors/ColorBuilder.html) is able to parse color string representation by HEX, RGB, RGBA.

The parser can also use HTML color names, the only one defined inside of enumeration [HtmlColor](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/colors/HtmlColor.html). 

## Patterns

A pattern represents an opaque object, based on an image, that it can be used to fill or stroke proeprties of a dataset chart.

Apart of the image, to create a pattern you could decide how to repeat the pattern's image. Possible values are:

  * ["repeat"](http://www.gwtproject.org/javadoc/latest/com/google/gwt/canvas/dom/client/Context2d.Repetition.html#REPEAT) (both directions)
  * ["repeat-x"](http://www.gwtproject.org/javadoc/latest/com/google/gwt/canvas/dom/client/Context2d.Repetition.html#REPEAT_X) (horizontal only)
  * ["repeat-y"](http://www.gwtproject.org/javadoc/latest/com/google/gwt/canvas/dom/client/Context2d.Repetition.html#REPEAT_Y) (vertical only)
  * ["no-repeat"](http://www.gwtproject.org/javadoc/latest/com/google/gwt/canvas/dom/client/Context2d.Repetition.html#NO_REPEAT) (neither direction)

If repetition is not specified creating a pattern, a value of ["repeat"](http://www.gwtproject.org/javadoc/latest/com/google/gwt/canvas/dom/client/Context2d.Repetition.html#REPEAT) will be used.

A pattern is an alternative option is to configure a dataset by [Pattern](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/colors/Pattern.html) object, instead of using a color.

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

## Gradients

A gradient is a special type of image that consists of a progressive transition between two or more colors.

The gradient data type is defined with one of the types listed below.

 * **Linear** where transitions colors progressively along an imaginary line. 
 * **Radial** where transitions colors progressively from a center point (origin).
 
As with any interpolation involving colors, gradients are calculated in the alpha-premultiplied color space. This prevents unexpected shades of gray from appearing when both the color and the opacity are changing.

**Charba** enables the usage of gradient providing some helpful configuration in order to the user to do not use any dimensions or calculate them.

The gradient is mapped into [Gradient](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/colors/Gradient.html), which can configure both Linear and Radial gradients.

**Pay attention** that gradients are available ONLY at dataset level.

### Gradient types

Every gradient must be created setting which type represents. The [gradient type](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/colors/GradientType.html) must be passed to constructor of new gradient. If omitted, the default is [linear](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/colors/GradientType.html#linear).

### Gradient orientation

The **Charba** gradient implementation doesn't provide you to define the imaginary line or the direction from center but provides you a predefined sets of value, which can be used to create the canvas gradient.

The orientation values of the imaginary line or the direction from/to center are defined into an enumeration, [gradient orientation](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/colors/GradientOrientation.html).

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

The dimension of the area to use to calculate the gradient are defined into an enumeration, [gradient scope](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/colors/GradientScope.html).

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

**Charba** is providing an enumeration for fixed [filling modes](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/enum/Fill.html). On top of these, you can set other kind of filling mode, as following:

| Mode | Type | Values |
| :--- | :--- | :--- |
| Absolute dataset index | int | `1`, `2`, `3`, ... |
| Relative dataset index | String | `"-1"`, `"-2"`, `"+1"`, ... |

To get absolute dataset index, you can get it by `Fill.getFill(int)` and you get a IsFill mode that you can set to **Charba** configuration.

To get relative dataset index, you can get it by `Fill.getFill(String)` and you get a IsFill mode that you can set to **Charba** configuration.

Furthermore **Charba** configuration enables the possibility to set directly absolute or relative filling mode, by `setFill(int)` or `setFill(String)` methods. 

## GWT Material color table

<table style="border-width: 1px;">
  <tr>
    <th>Name</th>
    <th>Hex</th>
    <th>RGB</th>
    <th>Color</th>
  </tr>
  <tr>
    <td>RED_LIGHTEN_5</td>
    <td>#ffebee</td>
    <td>rgb(255,235,238)</td>
    <td style="background-color:"#ffebee"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>RED_LIGHTEN_4</td>
    <td>#ffcdd2</td>
    <td>rgb(255,205,210)</td>
    <td style="background-color:"#ffcdd2"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>RED_LIGHTEN_3</td>
    <td>#ef9a9a</td>
    <td>rgb(239,154,154)</td>
    <td style="background-color:"#ef9a9a"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>RED_LIGHTEN_2</td>
    <td>#e57373</td>
    <td>rgb(229,115,115)</td>
    <td style="background-color:"#e57373"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>RED_LIGHTEN_1</td>
    <td>#ef5350</td>
    <td>rgb(239,83,80)</td>
    <td style="background-color:"#ef5350"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>RED</td>
    <td>#f44336</td>
    <td>rgb(244,67,54)</td>
    <td style="background-color:"#f44336"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>RED_DARKEN_1</td>
    <td>#e53935</td>
    <td>rgb(229,57,53)</td>
    <td style="background-color:"#e53935"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>RED_DARKEN_2</td>
    <td>#d32f2f</td>
    <td>rgb(211,47,47)</td>
    <td style="background-color:"#d32f2f"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>RED_DARKEN_3</td>
    <td>#c62828</td>
    <td>rgb(198,40,40)</td>
    <td style="background-color:"#c62828"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>RED_DARKEN_4</td>
    <td>#b71c1c</td>
    <td>rgb(183,28,28)</td>
    <td style="background-color:"#b71c1c"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>RED_ACCENT_1</td>
    <td>#ff8a80</td>
    <td>rgb(255,138,128)</td>
    <td style="background-color:"#ff8a80"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>RED_ACCENT_2</td>
    <td>#ff5252</td>
    <td>rgb(255,82,82)</td>
    <td style="background-color:"#ff5252"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>RED_ACCENT_3</td>
    <td>#ff1744</td>
    <td>rgb(255,23,68)</td>
    <td style="background-color:"#ff1744"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>RED_ACCENT_4</td>
    <td>#d50000</td>
    <td>rgb(213,0,0)</td>
    <td style="background-color:"#d50000"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PINK_LIGHTEN_5</td>
    <td>#fce4ec</td>
    <td>rgb(252,228,236)</td>
    <td style="background-color:"#fce4ec"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PINK_LIGHTEN_4</td>
    <td>#f8bbd0</td>
    <td>rgb(248,187,208)</td>
    <td style="background-color:"#f8bbd0"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PINK_LIGHTEN_3</td>
    <td>#f48fb1</td>
    <td>rgb(244,143,177)</td>
    <td style="background-color:"#f48fb1"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PINK_LIGHTEN_2</td>
    <td>#f06292</td>
    <td>rgb(240,98,146)</td>
    <td style="background-color:"#f06292"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PINK_LIGHTEN_1</td>
    <td>#ec407a</td>
    <td>rgb(236,64,122)</td>
    <td style="background-color:"#ec407a"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PINK</td>
    <td>#e91e63</td>
    <td>rgb(233,30,99)</td>
    <td style="background-color:"#e91e63"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PINK_DARKEN_1</td>
    <td>#d81b60</td>
    <td>rgb(216,27,96)</td>
    <td style="background-color:"#d81b60"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PINK_DARKEN_2</td>
    <td>#c2185b</td>
    <td>rgb(194,24,91)</td>
    <td style="background-color:"#c2185b"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PINK_DARKEN_3</td>
    <td>#ad1457</td>
    <td>rgb(173,20,87)</td>
    <td style="background-color:"#ad1457"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PINK_DARKEN_4</td>
    <td>#880e4f</td>
    <td>rgb(136,14,79)</td>
    <td style="background-color:"#880e4f"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PINK_ACCENT_1</td>
    <td>#ff80ab</td>
    <td>rgb(255,128,171)</td>
    <td style="background-color:"#ff80ab"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PINK_ACCENT_2</td>
    <td>#ff4081</td>
    <td>rgb(255,64,129)</td>
    <td style="background-color:"#ff4081"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PINK_ACCENT_3</td>
    <td>#f50057</td>
    <td>rgb(245,0,87)</td>
    <td style="background-color:"#f50057"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PINK_ACCENT_4</td>
    <td>#c51162</td>
    <td>rgb(197,17,98)</td>
    <td style="background-color:"#c51162"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PURPLE_LIGHTEN_5</td>
    <td>#f3e5f5</td>
    <td>rgb(243,229,245)</td>
    <td style="background-color:"#f3e5f5"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PURPLE_LIGHTEN_4</td>
    <td>#e1bee7</td>
    <td>rgb(225,190,231)</td>
    <td style="background-color:"#e1bee7"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PURPLE_LIGHTEN_3</td>
    <td>#ce93d8</td>
    <td>rgb(206,147,216)</td>
    <td style="background-color:"#ce93d8"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PURPLE_LIGHTEN_2</td>
    <td>#ba68c8</td>
    <td>rgb(186,104,200)</td>
    <td style="background-color:"#ba68c8"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PURPLE_LIGHTEN_1</td>
    <td>#ab47bc</td>
    <td>rgb(171,71,188)</td>
    <td style="background-color:"#ab47bc"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PURPLE</td>
    <td>#9c27b0</td>
    <td>rgb(156,39,176)</td>
    <td style="background-color:"#9c27b0"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PURPLE_DARKEN_1</td>
    <td>#8e24aa</td>
    <td>rgb(142,36,170)</td>
    <td style="background-color:"#8e24aa"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PURPLE_DARKEN_2</td>
    <td>#7b1fa2</td>
    <td>rgb(123,31,162)</td>
    <td style="background-color:"#7b1fa2"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PURPLE_DARKEN_3</td>
    <td>#6a1b9a</td>
    <td>rgb(106,27,154)</td>
    <td style="background-color:"#6a1b9a"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PURPLE_DARKEN_4</td>
    <td>#4a148c</td>
    <td>rgb(74,20,140)</td>
    <td style="background-color:"#4a148c"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PURPLE_ACCENT_1</td>
    <td>#ea80fc</td>
    <td>rgb(234,128,252)</td>
    <td style="background-color:"#ea80fc"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PURPLE_ACCENT_2</td>
    <td>#e040fb</td>
    <td>rgb(224,64,251)</td>
    <td style="background-color:"#e040fb"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PURPLE_ACCENT_3</td>
    <td>#d500f9</td>
    <td>rgb(213,0,249)</td>
    <td style="background-color:"#d500f9"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>PURPLE_ACCENT_4</td>
    <td>#aa00ff</td>
    <td>rgb(170,0,255)</td>
    <td style="background-color:"#aa00ff"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_PURPLE_LIGHTEN_5</td>
    <td>#ede7f6</td>
    <td>rgb(237,231,246)</td>
    <td style="background-color:"#ede7f6"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_PURPLE_LIGHTEN_4</td>
    <td>#d1c4e9</td>
    <td>rgb(209,196,233)</td>
    <td style="background-color:"#d1c4e9"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_PURPLE_LIGHTEN_3</td>
    <td>#b39ddb</td>
    <td>rgb(179,157,219)</td>
    <td style="background-color:"#b39ddb"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_PURPLE_LIGHTEN_2</td>
    <td>#9575cd</td>
    <td>rgb(149,117,205)</td>
    <td style="background-color:"#9575cd"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_PURPLE_LIGHTEN_1</td>
    <td>#7e57c2</td>
    <td>rgb(126,87,194)</td>
    <td style="background-color:"#7e57c2"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_PURPLE</td>
    <td>#673ab7</td>
    <td>rgb(103,58,183)</td>
    <td style="background-color:"#673ab7"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_PURPLE_DARKEN_1</td>
    <td>#5e35b1</td>
    <td>rgb(94,53,177)</td>
    <td style="background-color:"#5e35b1"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_PURPLE_DARKEN_2</td>
    <td>#512da8</td>
    <td>rgb(81,45,168)</td>
    <td style="background-color:"#512da8"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_PURPLE_DARKEN_3</td>
    <td>#4527a0</td>
    <td>rgb(69,39,160)</td>
    <td style="background-color:"#4527a0"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_PURPLE_DARKEN_4</td>
    <td>#311b92</td>
    <td>rgb(49,27,146)</td>
    <td style="background-color:"#311b92"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_PURPLE_ACCENT_1</td>
    <td>#b388ff</td>
    <td>rgb(179,136,255)</td>
    <td style="background-color:"#b388ff"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_PURPLE_ACCENT_2</td>
    <td>#7c4dff</td>
    <td>rgb(124,77,255)</td>
    <td style="background-color:"#7c4dff"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_PURPLE_ACCENT_3</td>
    <td>#651fff</td>
    <td>rgb(101,31,255)</td>
    <td style="background-color:"#651fff"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_PURPLE_ACCENT_4</td>
    <td>#6200ea</td>
    <td>rgb(98,0,234)</td>
    <td style="background-color:"#6200ea"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>INDIGO_LIGHTEN_5</td>
    <td>#e8eaf6</td>
    <td>rgb(232,234,246)</td>
    <td style="background-color:"#e8eaf6"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>INDIGO_LIGHTEN_4</td>
    <td>#c5cae9</td>
    <td>rgb(197,202,233)</td>
    <td style="background-color:"#c5cae9"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>INDIGO_LIGHTEN_3</td>
    <td>#9fa8da</td>
    <td>rgb(159,168,218)</td>
    <td style="background-color:"#9fa8da"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>INDIGO_LIGHTEN_2</td>
    <td>#7986cb</td>
    <td>rgb(121,134,203)</td>
    <td style="background-color:"#7986cb"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>INDIGO_LIGHTEN_1</td>
    <td>#5c6bc0</td>
    <td>rgb(92,107,192)</td>
    <td style="background-color:"#5c6bc0"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>INDIGO</td>
    <td>#3f51b5</td>
    <td>rgb(63,81,181)</td>
    <td style="background-color:"#3f51b5"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>INDIGO_DARKEN_1</td>
    <td>#3949ab</td>
    <td>rgb(57,73,171)</td>
    <td style="background-color:"#3949ab"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>INDIGO_DARKEN_2</td>
    <td>#303f9f</td>
    <td>rgb(48,63,159)</td>
    <td style="background-color:"#303f9f"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>INDIGO_DARKEN_3</td>
    <td>#283593</td>
    <td>rgb(40,53,147)</td>
    <td style="background-color:"#283593"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>INDIGO_DARKEN_4</td>
    <td>#1a237e</td>
    <td>rgb(26,35,126)</td>
    <td style="background-color:"#1a237e"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>INDIGO_ACCENT_1</td>
    <td>#8c9eff</td>
    <td>rgb(140,158,255)</td>
    <td style="background-color:"#8c9eff"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>INDIGO_ACCENT_2</td>
    <td>#536dfe</td>
    <td>rgb(83,109,254)</td>
    <td style="background-color:"#536dfe"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>INDIGO_ACCENT_3</td>
    <td>#3d5afe</td>
    <td>rgb(61,90,254)</td>
    <td style="background-color:"#3d5afe"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>INDIGO_ACCENT_4</td>
    <td>#304ffe</td>
    <td>rgb(48,79,254)</td>
    <td style="background-color:"#304ffe"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLUE_LIGHTEN_5</td>
    <td>#e3f2fd</td>
    <td>rgb(227,242,253)</td>
    <td style="background-color:"#e3f2fd"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLUE_LIGHTEN_4</td>
    <td>#bbdefb</td>
    <td>rgb(187,222,251)</td>
    <td style="background-color:"#bbdefb"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLUE_LIGHTEN_3</td>
    <td>#90caf9</td>
    <td>rgb(144,202,249)</td>
    <td style="background-color:"#90caf9"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLUE_LIGHTEN_2</td>
    <td>#64b5f6</td>
    <td>rgb(100,181,246)</td>
    <td style="background-color:"#64b5f6"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLUE_LIGHTEN_1</td>
    <td>#42a5f5</td>
    <td>rgb(66,165,245)</td>
    <td style="background-color:"#42a5f5"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLUE</td>
    <td>#2196f3</td>
    <td>rgb(33,150,243)</td>
    <td style="background-color:"#2196f3"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLUE_DARKEN_1</td>
    <td>#1e88e5</td>
    <td>rgb(30,136,229)</td>
    <td style="background-color:"#1e88e5"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLUE_DARKEN_2</td>
    <td>#1976d2</td>
    <td>rgb(25,118,210)</td>
    <td style="background-color:"#1976d2"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLUE_DARKEN_3</td>
    <td>#1565c0</td>
    <td>rgb(21,101,192)</td>
    <td style="background-color:"#1565c0"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLUE_DARKEN_4</td>
    <td>#0d47a1</td>
    <td>rgb(13,71,161)</td>
    <td style="background-color:"#0d47a1"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLUE_ACCENT_1</td>
    <td>#82b1ff</td>
    <td>rgb(130,177,255)</td>
    <td style="background-color:"#82b1ff"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLUE_ACCENT_2</td>
    <td>#448aff</td>
    <td>rgb(68,138,255)</td>
    <td style="background-color:"#448aff"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLUE_ACCENT_3</td>
    <td>#2979ff</td>
    <td>rgb(41,121,255)</td>
    <td style="background-color:"#2979ff"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLUE_ACCENT_4</td>
    <td>#2962ff</td>
    <td>rgb(41,98,255)</td>
    <td style="background-color:"#2962ff"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_BLUE_LIGHTEN_5</td>
    <td>#e1f5fe</td>
    <td>rgb(225,245,254)</td>
    <td style="background-color:"#e1f5fe"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_BLUE_LIGHTEN_4</td>
    <td>#b3e5fc</td>
    <td>rgb(179,229,252)</td>
    <td style="background-color:"#b3e5fc"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_BLUE_LIGHTEN_3</td>
    <td>#81d4fa</td>
    <td>rgb(129,212,250)</td>
    <td style="background-color:"#81d4fa"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_BLUE_LIGHTEN_2</td>
    <td>#4fc3f7</td>
    <td>rgb(79,195,247)</td>
    <td style="background-color:"#4fc3f7"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_BLUE_LIGHTEN_1</td>
    <td>#29b6f6</td>
    <td>rgb(41,182,246)</td>
    <td style="background-color:"#29b6f6"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_BLUE</td>
    <td>#03a9f4</td>
    <td>rgb(3,169,244)</td>
    <td style="background-color:"#03a9f4"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_BLUE_DARKEN_1</td>
    <td>#039be5</td>
    <td>rgb(3,155,229)</td>
    <td style="background-color:"#039be5"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_BLUE_DARKEN_2</td>
    <td>#0288d1</td>
    <td>rgb(2,136,209)</td>
    <td style="background-color:"#0288d1"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_BLUE_DARKEN_3</td>
    <td>#0277bd</td>
    <td>rgb(2,119,189)</td>
    <td style="background-color:"#0277bd"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_BLUE_DARKEN_4</td>
    <td>#01579b</td>
    <td>rgb(1,87,155)</td>
    <td style="background-color:"#01579b"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_BLUE_ACCENT_1</td>
    <td>#80d8ff</td>
    <td>rgb(128,216,255)</td>
    <td style="background-color:"#80d8ff"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_BLUE_ACCENT_2</td>
    <td>#40c4ff</td>
    <td>rgb(64,196,255)</td>
    <td style="background-color:"#40c4ff"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_BLUE_ACCENT_3</td>
    <td>#00b0ff</td>
    <td>rgb(0,176,255)</td>
    <td style="background-color:"#00b0ff"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_BLUE_ACCENT_4</td>
    <td>#0091ea</td>
    <td>rgb(0,145,234)</td>
    <td style="background-color:"#0091ea"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>CYAN_LIGHTEN_5</td>
    <td>#e0f7fa</td>
    <td>rgb(224,247,250)</td>
    <td style="background-color:"#e0f7fa"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>CYAN_LIGHTEN_4</td>
    <td>#b2ebf2</td>
    <td>rgb(178,235,242)</td>
    <td style="background-color:"#b2ebf2"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>CYAN_LIGHTEN_3</td>
    <td>#80deea</td>
    <td>rgb(128,222,234)</td>
    <td style="background-color:"#80deea"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>CYAN_LIGHTEN_2</td>
    <td>#4dd0e1</td>
    <td>rgb(77,208,225)</td>
    <td style="background-color:"#4dd0e1"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>CYAN_LIGHTEN_1</td>
    <td>#26c6da</td>
    <td>rgb(38,198,218)</td>
    <td style="background-color:"#26c6da"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>CYAN</td>
    <td>#00bcd4</td>
    <td>rgb(0,188,212)</td>
    <td style="background-color:"#00bcd4"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>CYAN_DARKEN_1</td>
    <td>#00acc1</td>
    <td>rgb(0,172,193)</td>
    <td style="background-color:"#00acc1"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>CYAN_DARKEN_2</td>
    <td>#0097a7</td>
    <td>rgb(0,151,167)</td>
    <td style="background-color:"#0097a7"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>CYAN_DARKEN_3</td>
    <td>#00838f</td>
    <td>rgb(0,131,143)</td>
    <td style="background-color:"#00838f"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>CYAN_DARKEN_4</td>
    <td>#006064</td>
    <td>rgb(0,96,100)</td>
    <td style="background-color:"#006064"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>CYAN_ACCENT_1</td>
    <td>#84ffff</td>
    <td>rgb(132,255,255)</td>
    <td style="background-color:"#84ffff"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>CYAN_ACCENT_2</td>
    <td>#18ffff</td>
    <td>rgb(24,255,255)</td>
    <td style="background-color:"#18ffff"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>CYAN_ACCENT_3</td>
    <td>#00e5ff</td>
    <td>rgb(0,229,255)</td>
    <td style="background-color:"#00e5ff"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>CYAN_ACCENT_4</td>
    <td>#00b8d4</td>
    <td>rgb(0,184,212)</td>
    <td style="background-color:"#00b8d4"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>TEAL_LIGHTEN_5</td>
    <td>#e0f2f1</td>
    <td>rgb(224,242,241)</td>
    <td style="background-color:"#e0f2f1"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>TEAL_LIGHTEN_4</td>
    <td>#b2dfdb</td>
    <td>rgb(178,223,219)</td>
    <td style="background-color:"#b2dfdb"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>TEAL_LIGHTEN_3</td>
    <td>#80cbc4</td>
    <td>rgb(128,203,196)</td>
    <td style="background-color:"#80cbc4"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>TEAL_LIGHTEN_2</td>
    <td>#4db6ac</td>
    <td>rgb(77,182,172)</td>
    <td style="background-color:"#4db6ac"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>TEAL_LIGHTEN_1</td>
    <td>#26a69a</td>
    <td>rgb(38,166,154)</td>
    <td style="background-color:"#26a69a"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>TEAL</td>
    <td>#009688</td>
    <td>rgb(0,150,136)</td>
    <td style="background-color:"#009688"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>TEAL_DARKEN_1</td>
    <td>#00897b</td>
    <td>rgb(0,137,123)</td>
    <td style="background-color:"#00897b"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>TEAL_DARKEN_2</td>
    <td>#00796b</td>
    <td>rgb(0,121,107)</td>
    <td style="background-color:"#00796b"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>TEAL_DARKEN_3</td>
    <td>#00695c</td>
    <td>rgb(0,105,92)</td>
    <td style="background-color:"#00695c"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>TEAL_DARKEN_4</td>
    <td>#004d40</td>
    <td>rgb(0,77,64)</td>
    <td style="background-color:"#004d40"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>TEAL_ACCENT_1</td>
    <td>#a7ffeb</td>
    <td>rgb(167,255,235)</td>
    <td style="background-color:"#a7ffeb"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>TEAL_ACCENT_2</td>
    <td>#64ffda</td>
    <td>rgb(100,255,218)</td>
    <td style="background-color:"#64ffda"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>TEAL_ACCENT_3</td>
    <td>#1de9b6</td>
    <td>rgb(29,233,182)</td>
    <td style="background-color:"#1de9b6"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>TEAL_ACCENT_4</td>
    <td>#00bfa5</td>
    <td>rgb(0,191,165)</td>
    <td style="background-color:"#00bfa5"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>GREEN_LIGHTEN_5</td>
    <td>#e8f5e9</td>
    <td>rgb(232,245,233)</td>
    <td style="background-color:"#e8f5e9"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>GREEN_LIGHTEN_4</td>
    <td>#c8e6c9</td>
    <td>rgb(200,230,201)</td>
    <td style="background-color:"#c8e6c9"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>GREEN_LIGHTEN_3</td>
    <td>#a5d6a7</td>
    <td>rgb(165,214,167)</td>
    <td style="background-color:"#a5d6a7"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>GREEN_LIGHTEN_2</td>
    <td>#81c784</td>
    <td>rgb(129,199,132)</td>
    <td style="background-color:"#81c784"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>GREEN_LIGHTEN_1</td>
    <td>#66bb6a</td>
    <td>rgb(102,187,106)</td>
    <td style="background-color:"#66bb6a"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>GREEN</td>
    <td>#4caf50</td>
    <td>rgb(76,175,80)</td>
    <td style="background-color:"#4caf50"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>GREEN_DARKEN_1</td>
    <td>#43a047</td>
    <td>rgb(67,160,71)</td>
    <td style="background-color:"#43a047"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>GREEN_DARKEN_2</td>
    <td>#388e3c</td>
    <td>rgb(56,142,60)</td>
    <td style="background-color:"#388e3c"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>GREEN_DARKEN_3</td>
    <td>#2e7d32</td>
    <td>rgb(46,125,50)</td>
    <td style="background-color:"#2e7d32"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>GREEN_DARKEN_4</td>
    <td>#1b5e20</td>
    <td>rgb(27,94,32)</td>
    <td style="background-color:"#1b5e20"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>GREEN_ACCENT_1</td>
    <td>#b9f6ca</td>
    <td>rgb(185,246,202)</td>
    <td style="background-color:"#b9f6ca"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>GREEN_ACCENT_2</td>
    <td>#69f0ae</td>
    <td>rgb(105,240,174)</td>
    <td style="background-color:"#69f0ae"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>GREEN_ACCENT_3</td>
    <td>#00e676</td>
    <td>rgb(0,230,118)</td>
    <td style="background-color:"#00e676"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>GREEN_ACCENT_4</td>
    <td>#00c853</td>
    <td>rgb(0,200,83)</td>
    <td style="background-color:"#00c853"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_GREEN_LIGHTEN_5</td>
    <td>#f1f8e9</td>
    <td>rgb(241,248,233)</td>
    <td style="background-color:"#f1f8e9"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_GREEN_LIGHTEN_4</td>
    <td>#dcedc8</td>
    <td>rgb(220,237,200)</td>
    <td style="background-color:"#dcedc8"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_GREEN_LIGHTEN_3</td>
    <td>#c5e1a5</td>
    <td>rgb(197,225,165)</td>
    <td style="background-color:"#c5e1a5"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_GREEN_LIGHTEN_2</td>
    <td>#aed581</td>
    <td>rgb(174,213,129)</td>
    <td style="background-color:"#aed581"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_GREEN_LIGHTEN_1</td>
    <td>#9ccc65</td>
    <td>rgb(156,204,101)</td>
    <td style="background-color:"#9ccc65"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_GREEN</td>
    <td>#8bc34a</td>
    <td>rgb(139,195,74)</td>
    <td style="background-color:"#8bc34a"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_GREEN_DARKEN_1</td>
    <td>#7cb342</td>
    <td>rgb(124,179,66)</td>
    <td style="background-color:"#7cb342"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_GREEN_DARKEN_2</td>
    <td>#689f38</td>
    <td>rgb(104,159,56)</td>
    <td style="background-color:"#689f38"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_GREEN_DARKEN_3</td>
    <td>#558b2f</td>
    <td>rgb(85,139,47)</td>
    <td style="background-color:"#558b2f"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_GREEN_DARKEN_4</td>
    <td>#33691e</td>
    <td>rgb(51,105,30)</td>
    <td style="background-color:"#33691e"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_GREEN_ACCENT_1</td>
    <td>#ccff90</td>
    <td>rgb(204,255,144)</td>
    <td style="background-color:"#ccff90"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_GREEN_ACCENT_2</td>
    <td>#b2ff59</td>
    <td>rgb(178,255,89)</td>
    <td style="background-color:"#b2ff59"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_GREEN_ACCENT_3</td>
    <td>#76ff03</td>
    <td>rgb(118,255,3)</td>
    <td style="background-color:"#76ff03"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIGHT_GREEN_ACCENT_4</td>
    <td>#64dd17</td>
    <td>rgb(100,221,23)</td>
    <td style="background-color:"#64dd17"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIME_LIGHTEN_5</td>
    <td>#f9fbe7</td>
    <td>rgb(249,251,231)</td>
    <td style="background-color:"#f9fbe7"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIME_LIGHTEN_4</td>
    <td>#f0f4c3</td>
    <td>rgb(240,244,195)</td>
    <td style="background-color:"#f0f4c3"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIME_LIGHTEN_3</td>
    <td>#e6ee9c</td>
    <td>rgb(230,238,156)</td>
    <td style="background-color:"#e6ee9c"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIME_LIGHTEN_2</td>
    <td>#dce775</td>
    <td>rgb(220,231,117)</td>
    <td style="background-color:"#dce775"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIME_LIGHTEN_1</td>
    <td>#d4e157</td>
    <td>rgb(212,225,87)</td>
    <td style="background-color:"#d4e157"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIME</td>
    <td>#cddc39</td>
    <td>rgb(205,220,57)</td>
    <td style="background-color:"#cddc39"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIME_DARKEN_1</td>
    <td>#c0ca33</td>
    <td>rgb(192,202,51)</td>
    <td style="background-color:"#c0ca33"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIME_DARKEN_2</td>
    <td>#afb42b</td>
    <td>rgb(175,180,43)</td>
    <td style="background-color:"#afb42b"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIME_DARKEN_3</td>
    <td>#9e9d24</td>
    <td>rgb(158,157,36)</td>
    <td style="background-color:"#9e9d24"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIME_DARKEN_4</td>
    <td>#827717</td>
    <td>rgb(130,119,23)</td>
    <td style="background-color:"#827717"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIME_ACCENT_1</td>
    <td>#f4ff81</td>
    <td>rgb(244,255,129)</td>
    <td style="background-color:"#f4ff81"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIME_ACCENT_2</td>
    <td>#eeff41</td>
    <td>rgb(238,255,65)</td>
    <td style="background-color:"#eeff41"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIME_ACCENT_3</td>
    <td>#c6ff00</td>
    <td>rgb(198,255,0)</td>
    <td style="background-color:"#c6ff00"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>LIME_ACCENT_4</td>
    <td>#aeea00</td>
    <td>rgb(174,234,0)</td>
    <td style="background-color:"#aeea00"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>YELLOW_LIGHTEN_5</td>
    <td>#fffde7</td>
    <td>rgb(255,253,231)</td>
    <td style="background-color:"#fffde7"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>YELLOW_LIGHTEN_4</td>
    <td>#fff9c4</td>
    <td>rgb(255,249,196)</td>
    <td style="background-color:"#fff9c4"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>YELLOW_LIGHTEN_3</td>
    <td>#fff59d</td>
    <td>rgb(255,245,157)</td>
    <td style="background-color:"#fff59d"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>YELLOW_LIGHTEN_2</td>
    <td>#fff176</td>
    <td>rgb(255,241,118)</td>
    <td style="background-color:"#fff176"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>YELLOW_LIGHTEN_1</td>
    <td>#ffee58</td>
    <td>rgb(255,238,88)</td>
    <td style="background-color:"#ffee58"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>YELLOW</td>
    <td>#ffeb3b</td>
    <td>rgb(255,235,59)</td>
    <td style="background-color:"#ffeb3b"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>YELLOW_DARKEN_1</td>
    <td>#fdd835</td>
    <td>rgb(253,216,53)</td>
    <td style="background-color:"#fdd835"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>YELLOW_DARKEN_2</td>
    <td>#fbc02d</td>
    <td>rgb(251,192,45)</td>
    <td style="background-color:"#fbc02d"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>YELLOW_DARKEN_3</td>
    <td>#f9a825</td>
    <td>rgb(249,168,37)</td>
    <td style="background-color:"#f9a825"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>YELLOW_DARKEN_4</td>
    <td>#f57f17</td>
    <td>rgb(245,127,23)</td>
    <td style="background-color:"#f57f17"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>YELLOW_ACCENT_1</td>
    <td>#ffff8d</td>
    <td>rgb(255,255,141)</td>
    <td style="background-color:"#ffff8d"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>YELLOW_ACCENT_2</td>
    <td>#ffff00</td>
    <td>rgb(255,255,0)</td>
    <td style="background-color:"#ffff00"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>YELLOW_ACCENT_3</td>
    <td>#ffea00</td>
    <td>rgb(255,234,0)</td>
    <td style="background-color:"#ffea00"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>YELLOW_ACCENT_4</td>
    <td>#ffd600</td>
    <td>rgb(255,214,0)</td>
    <td style="background-color:"#ffd600"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>AMBER_LIGHTEN_5</td>
    <td>#fff8e1</td>
    <td>rgb(255,248,225)</td>
    <td style="background-color:"#fff8e1"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>AMBER_LIGHTEN_4</td>
    <td>#ffecb3</td>
    <td>rgb(255,236,179)</td>
    <td style="background-color:"#ffecb3"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>AMBER_LIGHTEN_3</td>
    <td>#ffe082</td>
    <td>rgb(255,224,130)</td>
    <td style="background-color:"#ffe082"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>AMBER_LIGHTEN_2</td>
    <td>#ffd54f</td>
    <td>rgb(255,213,79)</td>
    <td style="background-color:"#ffd54f"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>AMBER_LIGHTEN_1</td>
    <td>#ffca28</td>
    <td>rgb(255,202,40)</td>
    <td style="background-color:"#ffca28"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>AMBER</td>
    <td>#ffc107</td>
    <td>rgb(255,193,7)</td>
    <td style="background-color:"#ffc107"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>AMBER_DARKEN_1</td>
    <td>#ffb300</td>
    <td>rgb(255,179,0)</td>
    <td style="background-color:"#ffb300"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>AMBER_DARKEN_2</td>
    <td>#ffa000</td>
    <td>rgb(255,160,0)</td>
    <td style="background-color:"#ffa000"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>AMBER_DARKEN_3</td>
    <td>#ff8f00</td>
    <td>rgb(255,143,0)</td>
    <td style="background-color:"#ff8f00"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>AMBER_DARKEN_4</td>
    <td>#ff6f00</td>
    <td>rgb(255,111,0)</td>
    <td style="background-color:"#ff6f00"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>AMBER_ACCENT_1</td>
    <td>#ffe57f</td>
    <td>rgb(255,229,127)</td>
    <td style="background-color:"#ffe57f"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>AMBER_ACCENT_2</td>
    <td>#ffd740</td>
    <td>rgb(255,215,64)</td>
    <td style="background-color:"#ffd740"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>AMBER_ACCENT_3</td>
    <td>#ffc400</td>
    <td>rgb(255,196,0)</td>
    <td style="background-color:"#ffc400"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>AMBER_ACCENT_4</td>
    <td>#ffab00</td>
    <td>rgb(255,171,0)</td>
    <td style="background-color:"#ffab00"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>ORANGE_LIGHTEN_5</td>
    <td>#fff3e0</td>
    <td>rgb(255,243,224)</td>
    <td style="background-color:"#fff3e0"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>ORANGE_LIGHTEN_4</td>
    <td>#ffe0b2</td>
    <td>rgb(255,224,178)</td>
    <td style="background-color:"#ffe0b2"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>ORANGE_LIGHTEN_3</td>
    <td>#ffcc80</td>
    <td>rgb(255,204,128)</td>
    <td style="background-color:"#ffcc80"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>ORANGE_LIGHTEN_2</td>
    <td>#ffb74d</td>
    <td>rgb(255,183,77)</td>
    <td style="background-color:"#ffb74d"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>ORANGE_LIGHTEN_1</td>
    <td>#ffa726</td>
    <td>rgb(255,167,38)</td>
    <td style="background-color:"#ffa726"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>ORANGE</td>
    <td>#ff9800</td>
    <td>rgb(255,152,0)</td>
    <td style="background-color:"#ff9800"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>ORANGE_DARKEN_1</td>
    <td>#fb8c00</td>
    <td>rgb(251,140,0)</td>
    <td style="background-color:"#fb8c00"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>ORANGE_DARKEN_2</td>
    <td>#f57c00</td>
    <td>rgb(245,124,0)</td>
    <td style="background-color:"#f57c00"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>ORANGE_DARKEN_3</td>
    <td>#ef6c00</td>
    <td>rgb(239,108,0)</td>
    <td style="background-color:"#ef6c00"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>ORANGE_DARKEN_4</td>
    <td>#e65100</td>
    <td>rgb(230,81,0)</td>
    <td style="background-color:"#e65100"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>ORANGE_ACCENT_1</td>
    <td>#ffd180</td>
    <td>rgb(255,209,128)</td>
    <td style="background-color:"#ffd180"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>ORANGE_ACCENT_2</td>
    <td>#ffab40</td>
    <td>rgb(255,171,64)</td>
    <td style="background-color:"#ffab40"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>ORANGE_ACCENT_3</td>
    <td>#ff9100</td>
    <td>rgb(255,145,0)</td>
    <td style="background-color:"#ff9100"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>ORANGE_ACCENT_4</td>
    <td>#ff6d00</td>
    <td>rgb(255,109,0)</td>
    <td style="background-color:"#ff6d00"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_ORANGE_LIGHTEN_5</td>
    <td>#fbe9e7</td>
    <td>rgb(251,233,231)</td>
    <td style="background-color:"#fbe9e7"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_ORANGE_LIGHTEN_4</td>
    <td>#ffccbc</td>
    <td>rgb(255,204,188)</td>
    <td style="background-color:"#ffccbc"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_ORANGE_LIGHTEN_3</td>
    <td>#ffab91</td>
    <td>rgb(255,171,145)</td>
    <td style="background-color:"#ffab91"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_ORANGE_LIGHTEN_2</td>
    <td>#ff8a65</td>
    <td>rgb(255,138,101)</td>
    <td style="background-color:"#ff8a65"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_ORANGE_LIGHTEN_1</td>
    <td>#ff7043</td>
    <td>rgb(255,112,67)</td>
    <td style="background-color:"#ff7043"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_ORANGE</td>
    <td>#ff5722</td>
    <td>rgb(255,87,34)</td>
    <td style="background-color:"#ff5722"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_ORANGE_DARKEN_1</td>
    <td>#f4511e</td>
    <td>rgb(244,81,30)</td>
    <td style="background-color:"#f4511e"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_ORANGE_DARKEN_2</td>
    <td>#e64a19</td>
    <td>rgb(230,74,25)</td>
    <td style="background-color:"#e64a19"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_ORANGE_DARKEN_3</td>
    <td>#d84315</td>
    <td>rgb(216,67,21)</td>
    <td style="background-color:"#d84315"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_ORANGE_DARKEN_4</td>
    <td>#bf360c</td>
    <td>rgb(191,54,12)</td>
    <td style="background-color:"#bf360c"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_ORANGE_ACCENT_1</td>
    <td>#ff9e80</td>
    <td>rgb(255,158,128)</td>
    <td style="background-color:"#ff9e80"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_ORANGE_ACCENT_2</td>
    <td>#ff6e40</td>
    <td>rgb(255,110,64)</td>
    <td style="background-color:"#ff6e40"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_ORANGE_ACCENT_3</td>
    <td>#ff3d00</td>
    <td>rgb(255,61,0)</td>
    <td style="background-color:"#ff3d00"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>DEEP_ORANGE_ACCENT_4</td>
    <td>#dd2c00</td>
    <td>rgb(221,44,0)</td>
    <td style="background-color:"#dd2c00"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BROWN_LIGHTEN_5</td>
    <td>#efebe9</td>
    <td>rgb(239,235,233)</td>
    <td style="background-color:"#efebe9"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BROWN_LIGHTEN_4</td>
    <td>#d7ccc8</td>
    <td>rgb(215,204,200)</td>
    <td style="background-color:"#d7ccc8"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BROWN_LIGHTEN_3</td>
    <td>#bcaaa4</td>
    <td>rgb(188,170,164)</td>
    <td style="background-color:"#bcaaa4"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BROWN_LIGHTEN_2</td>
    <td>#a1887f</td>
    <td>rgb(161,136,127)</td>
    <td style="background-color:"#a1887f"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BROWN_LIGHTEN_1</td>
    <td>#8d6e63</td>
    <td>rgb(141,110,99)</td>
    <td style="background-color:"#8d6e63"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BROWN</td>
    <td>#795548</td>
    <td>rgb(121,85,72)</td>
    <td style="background-color:"#795548"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BROWN_DARKEN_1</td>
    <td>#6d4c41</td>
    <td>rgb(109,76,65)</td>
    <td style="background-color:"#6d4c41"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BROWN_DARKEN_2</td>
    <td>#5d4037</td>
    <td>rgb(93,64,55)</td>
    <td style="background-color:"#5d4037"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BROWN_DARKEN_3</td>
    <td>#4e342e</td>
    <td>rgb(78,52,46)</td>
    <td style="background-color:"#4e342e"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BROWN_DARKEN_4</td>
    <td>#3e2723</td>
    <td>rgb(62,39,35)</td>
    <td style="background-color:"#3e2723"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>GREY_LIGHTEN_5</td>
    <td>#fafafa</td>
    <td>rgb(250,250,250)</td>
    <td style="background-color:"#fafafa"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>GREY_LIGHTEN_4</td>
    <td>#f5f5f5</td>
    <td>rgb(245,245,245)</td>
    <td style="background-color:"#f5f5f5"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>GREY_LIGHTEN_3</td>
    <td>#eeeeee</td>
    <td>rgb(238,238,238)</td>
    <td style="background-color:"#eeeeee"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>GREY_LIGHTEN_2</td>
    <td>#e0e0e0</td>
    <td>rgb(224,224,224)</td>
    <td style="background-color:"#e0e0e0"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>GREY_LIGHTEN_1</td>
    <td>#bdbdbd</td>
    <td>rgb(189,189,189)</td>
    <td style="background-color:"#bdbdbd"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>GREY</td>
    <td>#9e9e9e</td>
    <td>rgb(158,158,158)</td>
    <td style="background-color:"#9e9e9e"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>GREY_DARKEN_1</td>
    <td>#757575</td>
    <td>rgb(117,117,117)</td>
    <td style="background-color:"#757575"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>GREY_DARKEN_2</td>
    <td>#616161</td>
    <td>rgb(97,97,97)</td>
    <td style="background-color:"#616161"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>GREY_DARKEN_3</td>
    <td>#424242</td>
    <td>rgb(66,66,66)</td>
    <td style="background-color:"#424242"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>GREY_DARKEN_4</td>
    <td>#212121</td>
    <td>rgb(33,33,33)</td>
    <td style="background-color:"#212121"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLUE_GREY_LIGHTEN_5</td>
    <td>#eceff1</td>
    <td>rgb(236,239,241)</td>
    <td style="background-color:"#eceff1"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLUE_GREY_LIGHTEN_4</td>
    <td>#cfd8dc</td>
    <td>rgb(207,216,220)</td>
    <td style="background-color:"#cfd8dc"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLUE_GREY_LIGHTEN_3</td>
    <td>#b0bec5</td>
    <td>rgb(176,190,197)</td>
    <td style="background-color:"#b0bec5"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLUE_GREY_LIGHTEN_2</td>
    <td>#90a4ae</td>
    <td>rgb(144,164,174)</td>
    <td style="background-color:"#90a4ae"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLUE_GREY_LIGHTEN_1</td>
    <td>#78909c</td>
    <td>rgb(120,144,156)</td>
    <td style="background-color:"#78909c"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLUE_GREY</td>
    <td>#607d8b</td>
    <td>rgb(96,125,139)</td>
    <td style="background-color:"#607d8b"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLUE_GREY_DARKEN_1</td>
    <td>#546e7a</td>
    <td>rgb(84,110,122)</td>
    <td style="background-color:"#546e7a"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLUE_GREY_DARKEN_2</td>
    <td>#455a64</td>
    <td>rgb(69,90,100)</td>
    <td style="background-color:"#455a64"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLUE_GREY_DARKEN_3</td>
    <td>#37474f</td>
    <td>rgb(55,71,79)</td>
    <td style="background-color:"#37474f"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLUE_GREY_DARKEN_4</td>
    <td>#263238</td>
    <td>rgb(38,50,56)</td>
    <td style="background-color:"#263238"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>BLACK</td>
    <td>#000000</td>
    <td>rgb(0,0,0)</td>
    <td style="background-color:"#000000"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
  <tr>
    <td>WHITE</td>
    <td>#ffffff</td>
    <td>rgb(255,255,255)</td>
    <td style="background-color:"#ffffff"; border-style: solid; border-width: 1px;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
</table>

  