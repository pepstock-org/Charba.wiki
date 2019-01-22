The options are used to change how the chart behaves. There are properties to control styling, fonts, the legend, etc.

This concept is allowing for changing options globally across chart types, using chart type defaults and scales defaults appropriately, avoiding the need to specify options for each instance, or the default for a particular chart type.

**Charba** doesn't merge the options object but delegates [Chart.JS](http://www.chartjs.org/) to do it which merges the option object passed to the chart with the global configuration.

In this way you can be as specific as you would like in your individual chart configuration, while still changing the defaults for all chart types where applicable. 

There are 3 main defaults entities that you can manage to configure your charts, at global level:
  
  1. [Options](#options): global options contains the configuration items which can be applied to all charts, whatever type of chart. Scale configuration is excluded.
  1. [Scale](#scales): global options related to scale configuration items which can be applied to all charts (with scales), whatever type of chart.
  1. [Chart option](#charts): global options related to a specific type of chart, which contains both options and scales configuration.

**Charba** is providing a singleton [org.pepstock.charba.client.Defaults](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/Defaults.java) which allows you to manage all defaults entities above mentioned.

At global level, there is a restriction that it's not possible to set any callbacks or any events handler at global level, but only on a chart instance.

# Options

To change the global options, **Charba** is providing the method `getGlobal` in the [org.pepstock.charba.client.Defaults](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/Defaults.java). These options will be applied to all charts, whatever type of chart.

With above methods you can get all global configuration of [Chart.JS](http://www.chartjs.org/) and you have got all `set` and `get` methods to change or retrieve the global configuration items.

```java
// --------------------------------------
// GLOBAL, for all charts (whatever type)
// --------------------------------------
Defaults.get().getGlobal().setResponsive(false);
Defaults.get().getGlobal().setMaintainAspectRatio(true);

double circumference = Defaults.get().getGlobal().getCircumference();
```

The following are the attributes that you can set:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| circumference | double | 2 * Math.PI | The sweep to allow arcs to cover.
| cutoutPercentage | double | 0 | The percentage of the chart that is cut out of the middle.
| defaultColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | rgba(0,0,0,0.1) | The default color to use in the chart, on all objects.
| defaultFontColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | '#666' | Default font color for all text.
| defaultFontFamily | String | "'Helvetica Neue', 'Helvetica', 'Arial', sans-serif" | Default font family for all text.
| defaultFontSize | int | 12 | Default font size (in px) for text. Does not apply to radialLinear scale point labels.
| defaultFontStyle | [org.pepstock.charba.client.enums.FontStyle](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/FontStyle.java) | FontStyle.normal | Default font style. Does not apply to tooltip title or footer. Does not apply to chart title.
| devicePixelRatio | double | window.devicePixelRatio | Default device pixel ratio. By default the chart's canvas will use a 1:1 pixel ratio, unless the physical display has a higher pixel ratio.
| events | [org.pepstock.charba.client.enums.Event](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/Event.java)[] | [Event.mousemove, Event.mouseout, Event.click, Event.touchstart, Event.touchmove, Event.touchend] | The events option defines the browser events that the chart should listen to for tooltips and hovering.
| maintainAspectRatio | boolean | true | Maintain the original canvas aspect ratio (width / height) when resizing.
| aspectRatio | double | 2 | Canvas aspect ratio (i.e. width / height, a value of 1 representing a square canvas).
| responsive | boolean |  true | Resizes the chart canvas when its container does.
| responsiveAnimationDuration | int | 0 | Duration in milliseconds it takes to animate to new size after a resize event.
| rotation | double | -0.5 * Math.PI | The starting angle to draw arcs from.
| showLines | boolean | true | If false, the lines between points are not drawn.
| spanGaps | boolean | false | If false, NaN data causes a break in the line.
| startAngle | double | -0.5 * Math.PI | The starting angle to draw arcs for the first item in a dataset.

The `options` element is the root node of several other elements you can set to configure the charts as you need.

## Hover

The hover configuration is passed using the [Hover](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/options/Hover.java) object into defaults one:

```java

// --------------------------------------
// GLOBAL, for all charts (whatever type)
// --------------------------------------
Defaults.get().getGlobal().getHover();

```

The following are the attributes that you can set:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| animationDuration | int | 400 | Duration in milliseconds it takes to animate hover style changes.
| axis | [org.pepstock.charba.client.enums.InteractionAxis](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/InteractionAxis.java) | InteractionAxis.x | Define which directions are used in calculating distances.
| intersect | boolean | true | if true, the hover mode only applies when the mouse position intersects an item on the chart.
| mode | [org.pepstock.charba.client.enums.InteractionMode](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/InteractionMode.java) | InteractionMode.nearest | Sets which elements appear in the tooltip.

## Animation

**Charba** (leveraging on [Chart.JS](http://www.chartjs.org/)) animates charts out of the box. A number of options are provided to configure how the animation looks and how long it takes

The animation configuration is passed using the [Animation](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/options/Animation.java) object into defaults one:

```java

// --------------------------------------
// GLOBAL, for all charts (whatever type)
// --------------------------------------
Defaults.get().getGlobal().getAnimation();

```

The following are the attributes that you can set:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| animateRotate | boolean | true | If true, the chart will animate in with a rotation animation.  
| animateScale | boolean | false | If true, will animate scaling the chart from the center outwards.
| duration | int | 1000 | The number of milliseconds an animation takes.
| easing | [org.pepstock.charba.client.enums.Easing](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/Easing.java) | Easing.easeOutQuart | Easing function to use.

See [Robert Penner's easing equations](http://robertpenner.com/easing/).

## Tooltips

The tooltips configuration is passed using the [Tooltips](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/options/Tooltips.java) object into defaults one:

```java

// --------------------------------------
// GLOBAL, for all charts (whatever type)
// --------------------------------------
Defaults.get().getGlobal().getTooltips();

```

The following are the attributes that you can set:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| backgroundColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | rgba(0,0,0,0.8) | Background color of the tooltips.
| bodyAlign | [org.pepstock.charba.client.enums.TextAlign](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/TextAlign.java) | TextAlign.left | Alignment of body element of the tooltips.
| bodyFontColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | '#fff' | Body font color.
| bodyFontFamily | String | "'Helvetica Neue', 'Helvetica', 'Arial', sans-serif" | Body line font.
| bodyFontSize | int | 12 | Body font size. 
| bodyFontStyle | [org.pepstock.charba.client.enums.FontStyle](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/FontStyle.java) | FontSytle.normal | Body font style 
| bodySpacing | int | 2 | Spacing to add to top and bottom of each tooltip item. 
| borderColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | rgba(0,0,0,0)' | Color of the border.
| borderWidth | int | 0 | Size of the border. 
| caretPadding | int | 2 | Extra distance to move the end of the tooltip arrow away from the tooltip point. 
| caretSize | int | 5 | Size, in px, of the tooltip arrow.
| cornerRadius | int | 6 | Radius of tooltip corner curves. 
| displayColors | boolean | true | if true, color boxes are shown in the tooltip.
| enabled | boolean | true | Are on-canvas tooltips enabled.
| footerAlign | [org.pepstock.charba.client.enums.TextAlign](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/TextAlign.java) | TextAlign.left | Alignment of footer element of the tooltips. 
| footerFontColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | '#fff' | Footer font color.
| footerFontFamily | String | "'Helvetica Neue', 'Helvetica', 'Arial', sans-serif" | Footer font.
| footerFontSize | int | 12 | Footer font size.
| footerFontStyle | [org.pepstock.charba.client.enums.FontStyle](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/FontStyle.java) | FontStyle.bold | Footer font style.
| footerMarginTop | int | 6 | Margin to add before drawing the footer.
| footerSpacing | int | 2 | Spacing to add to top and bottom of each footer line.
| intersect | boolean | true | if true, the tooltip mode applies only when the mouse position intersects with an element. If false, the mode will be applied at all times.
| mode | [org.pepstock.charba.client.enums.InteractionMode](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/InteractionMode.java) | InteractionMode.nearest | Sets which elements appear in the tooltip.  
| multiKeyBackground | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | '#fff' | Color to draw behind the colored boxes when multiple items are in the tooltip.
| position | [org.pepstock.charba.client.enums.TooltipPosition](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/TooltipPosition.java) | TooltipPosition.average | The mode for positioning the tooltip.
| titleAlign | [org.pepstock.charba.client.enums.TextAlign](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/TextAlign.java) | TextAlign.left | Alignment of title element of the tooltips.
| titleFontColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | '#fff' | Title font color 
| titleFontFamily | String | "'Helvetica Neue', 'Helvetica', 'Arial', sans-serif" | Title font 
| titleFontSize | int | 12 | Title font size 
| titleFontStyle | [org.pepstock.charba.client.enums.FontStyle](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/FontStyle.java) | FontStyle.bold | Title font style
| titleMarginBottom | int | 6 | Margin to add on bottom of title section.
| titleSpacing | int | 2 | Spacing to add to top and bottom of each title line. 
| xPadding | int | 6 | Padding to add on left and right of tooltip.
| yPadding | int | 6 | Padding to add on top and bottom of tooltip.

## Title

The chart title defines text to draw at the top of the chart.

The title configuration is passed using the [Title](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/options/Title.java) object into defaults one:

```java

Defaults.get().getGlobal().getTitle();

```

The following are the attributes that you can set:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| display | boolean | false | is the title shown.
| fontColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | '#666' | Font color.
| fontFamily | String | "'Helvetica Neue', 'Helvetica', 'Arial', sans-serif" | Font family for the title text.
| fontSize | int | 12 | Font size. 
| fontStyle | [org.pepstock.charba.client.enums.FontStyle](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/FontStyle.java) | FontStyle.bold | Font style.
| fullWidth | boolean | true |  Marks that this box should take the full width of the canvas (pushing down other boxes). 
| lineHeight | double | 1.2 | Height of an individual line of text. 
| padding | int | 10 | Number of pixels to add above and below the title text.
| position | [org.pepstock.charba.client.enums.Position](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/Position.java) | Poistion.top | Position of title.

## Legend

The chart legend displays data about the datasets that area appearing on the chart.

The legend configuration is passed using the [Legend](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/options/Legend.java) object into defaults one:

```java

Defaults.get().getGlobal().getLegend();

```

The following are the attributes that you can set:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| display | boolean | true | is the legend shown.
| fullWidth | boolean | true | Marks that this box should take the full width of the canvas (pushing down other boxes).
| position | [org.pepstock.charba.client.enums.Position](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/Position.java) | Position.top | Position of the legend.
| reverse | boolean | false | Legend will show datasets in reverse order.

### Legend Labels

The [Legend Labels](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/options/LegendLabels.java) configuration is nested below the legend configuration using 

```java

Defaults.get().getGlobal().getLegend().getLegendLabels();

```

The following are the attributes that you can set:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| boxWidth | int | 40 | Width of colored box.
| fontColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | '#666' | Color of text.
| fontFamily | String | "'Helvetica Neue', 'Helvetica', 'Arial', sans-serif" | Font family of legend text.
| fontSize | int | 12 | Font size of text. 
| fontStyle | [org.pepstock.charba.client.enums.FontStyle](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/FontStyle.java) | FontStyle.normal | Font style of text.
| padding | int | 10 | Padding between rows of colored boxes.
| usePointStyle | boolean | false | Label style will match corresponding point style (size is based on fontSize, boxWidth is not used in this case). 

## Elements

Options can be configured for four different types of elements: **[arc](#arc)**, **[lines](#line)**, **[points](#point)**, and **[rectangles](#rectangle)**.

The [Element](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/options/Elements.java) configuration is nested below the global configuration using 

```java

Defaults.get().getGlobal().getElements();

```

### Point

Point elements are used to represent the points in a line chart or a bubble chart.

The [Point](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/options/Point.java) configuration is nested below the elements configuration using 

```java

Defaults.get().getGlobal().getElements().getPoint();

```

The following are the attributes that you can set:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| backgroundColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | rgba(0,0,0,0.1) | Point fill color.
| borderColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | rgba(0,0,0,0.1) | Point stroke color.
| borderWidth | int | 1 | Point stroke width. 
| hitRadius | int | 1 | Extra radius added to point radius for hit detection. 
| hoverBorderWidth | int | 1 | Stroke width when hovered. 
| hoverRadius | int | 4 | Point radius when hovered. 
| pointStyle | [org.pepstock.charba.client.enums.PointStyle](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/PointStyle.java) | PointStyle.circle | Point style.
| radius | int | 3 | Point radius.
| rotation | double | 0 | the point rotation (in degrees).

### Line

Line elements are used to represent the line in a line chart.

The [Line](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/options/Line.java) configuration is nested below the elements configuration using 

```java

Defaults.get().getGlobal().getElements().getLine();

```

The following are the attributes that you can set:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| backgroundColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | rgba(0,0,0,0.1) | Line fill color.
| borderCapStyle | [org.pepstock.charba.client.enums.CapStyle](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/CapStyle.java) | CapStyle.butt | Line cap style (see [MDN](https://developer.mozilla.org/en/docs/Web/API/CanvasRenderingContext2D/lineCap)).
| borderColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | rgba(0,0,0,0.1) | Line stroke color. 
| borderDash | int[] | [] | Line dash (see [MDN](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/setLineDash)).
| borderDashOffset | int | 0 | Line dash offset (see [MDN](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/lineDashOffset)).
| borderJoinStyle | [org.pepstock.charba.client.enums.JoinStyle](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/JoinStyle.java) | JoinStyle.miter | Line join style (see [MDN](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/lineJoin)).
| borderWidth | int | 3 | Line stroke width.
| capBezierPoints | boolean | true | `true` to keep Bezier control inside the chart, `false` for no restriction.
| fill | [org.pepstock.charba.client.enums.Fill](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/Fill.java) | Fill.nofill | Fill location.
| stepped | boolean | false | `true` to show the line as a stepped line (`tension` will be ignored).
| tension | double | 0.4 | Bezier curve tension (`0` for no Bezier curves).

### Arc

Arcs are used in the polar area, doughnut and pie charts.

The [Arc](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/options/Arc.java) configuration is nested below the elements configuration using 

```java

Defaults..get().getGlobal().getElements().getArc();

```

The following are the attributes that you can set:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| backgroundColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | rgba(0,0,0,0.1) | Arc fill color.
| borderColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | '#fff' | Arc stroke color.
| borderWidth | int | 2 | Arc stroke width.

### Rectangle

Rectangle elements are used to represent the bars in a bar chart.

The [Rectangle](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/options/Rectangle.java) configuration is nested below the elements configuration using 

```java

Defaults.get().getGlobal().getElements().getRectangle();

```

The following are the attributes that you can set:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| backgroundColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | rgba(0,0,0,0.1) | Bar fill color.
| borderColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | rgba(0,0,0,0.1) | Bar stroke color.
| borderSkipped | [org.pepstock.charba.client.enums.Position](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/Position.java) | Position.bottom | Skipped (excluded) border.
| borderWidth | int | 0 | Bar stroke width.

## Layout

Options can be configured for **[padding](#padding)** element.

The [Layout](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/options/Layout.java) configuration is nested below the global configuration using 

```java

Defaults.get().getGlobal().getLayout();

```

### Padding

The padding to add inside the chart.

The [Padding](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/options/Padding.java) configuration is nested below the layout configuration using 

```java

Defaults.get().getGlobal().getLayout().getPadding();

```

The following are the attributes that you can set:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| bottom | int | 0 | the padding bottom in pixel.
| left | int | 0 | the padding left in pixel.
| right | int | 0 | the padding right in pixel.
| top | int | 0 | the padding top in pixel.

# Scales

To change the global scale, **Charba** is providing the method `getScale` in the [org.pepstock.charba.client.Defaults](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/Defaults.java).

With this method you can get all global configuration of [Chart.JS](http://www.chartjs.org/) for scale (common one, not related to chart type) and you have got all `set` and `get` methods to change or retrieve the global configuration items.


```java

Defaults.get().getScale().setStacked(true);

```

The following are the attributes that you can set:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| barPercentage | double | 0.9 | The percent (0-1) of the available width each bar should be within the category width. 1.0 will take the whole category width and put the bars right next to each other.
| barThickness | int | 0 | The width of each bar in pixels.
| categoryPercentage | double | 0.8 | The percent (0-1) of the available width each category should be within the sample width.
| display | boolean | true | If true, shows the axis.
| id | String | null | The ID is used to link datasets and scale axes together. 
| maxBarThickness | int | 0 | The maximum bar thickness, to ensure that bars are not sized thicker than this.
| offset | boolean | false | If true, extra space is added to the both edges and the axis is scaled to fit into the chart area. 
| position | [org.pepstock.charba.client.enums.Position](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/Position.java) | Position.top |  Position of the axis in the chart. 
| stacked | boolean | false | if the axis are stacked.
| type | [org.pepstock.charba.client.enums.AxisType](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/AxisType.java) | AxisType.linear | Type of scale being employed. 
| weight | int | 0 | The weight used to sort the axis. Higher weights are further away from the chart area. 
| distribution | [org.pepstock.charba.client.enums.ScaleDistribution](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/ScaleDistribution.java) | ScaleDistribution.linear | How data is plotted on time axis. 
| bounds | [org.pepstock.charba.client.enums.ScaleBounds](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/ScaleBounds.java) | ScaleBounds.data | Determines the scale bounds on time axis. 


## GridLines

The grid line configuration defines options for the grid lines that run perpendicular to the axis.

The [GridLines](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/options/GridLines.java) configuration is nested below the scale configuration using 

```java

Defaults.get().getScale().getGridLines();

```

The following are the attributes that you can set:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| borderDash | int[] | [] | Length and spacing of dashes on grid lines. See [MDN](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/setLineDash)
| borderDashOffset | int | 0 | Offset for line dashes. See [MDN](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/lineDashOffset)
| color | String[] - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java)[] | rgba(0, 0, 0, 0.1) | The color of the grid lines. If specified as an array, the first color applies to the first grid line, the second to the second grid line and so on.
| display | boolean | true | If false, do not display grid lines for this axis.
| drawBorder | boolean | true | If true, draw border at the edge between the axis and the chart area.
| drawOnChartArea | boolean | true | If true, draw lines on the chart area inside the axis lines. This is useful when there are multiple axes and you need to control which grid lines are drawn. 
| drawTicks | boolean | true | If true, draw lines beside the ticks in the axis area beside the chart.
| lineWidth | int[] | int[]{1} | Stroke width of grid lines.
| offsetGridLines | boolean | false | If true, grid lines will be shifted to be between labels. This is set to `true` in the bar chart by default.
| tickMarkLength | int | 10 | Length in pixels that the grid lines will draw into the axis area. 
| zeroLineBorderDash | int[] | [] | Length and spacing of dashes of the grid line for the first index (index 0). See [MDN](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/setLineDash)
| zeroLineBorderDashOffset | int | 0 | Offset for line dashes of the grid line for the first index (index 0). See [MDN](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/lineDashOffset)
| zeroLineColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | rgba(0, 0, 0, 0.25) | Stroke color of the grid line for the first index (index 0).
| zeroLineWidth | int | 1 | Stroke width of the grid line for the first index (index 0). 
| circular | boolean | false | If `true`, grid lines are circular (on radar chart only).


## Ticks

The tick configuration defines options for the tick marks that are generated by the axis.

The [Ticks](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/options/Ticks.java) configuration is nested below the scale configuration using 

```java

Defaults.get().getScale().getTicks();

```

The following are the attributes that you can set:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| autoSkip | boolean | true | If true, automatically calculates how many labels that can be shown and hides labels accordingly.
| autoSkipPadding | int | 0 | The padding between the ticks on the horizontal axis when autoSkip is enabled.
| backdropColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | rgba(255, 255, 255, 0.75) | Color of label backdrops. 
| backdropPaddingX | int | 2 | Horizontal padding of label backdrop.
| backdropPaddingY | int | 2 | Vertical padding of label backdrop. 
| beginAtZero | boolean | false | if true, scale will include 0 if it is not already included.
| display | boolean | true | If true, show tick marks 
| fontColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | '#666' | Font color for tick labels.
| fontFamily | String | "'Helvetica Neue', 'Helvetica', 'Arial', sans-serif" | Font family for the tick labels, follows CSS font-family options.
| fontSize | int | 12 | Font size for the tick labels.
| fontStyle | [org.pepstock.charba.client.enums.FontStyle](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/FontStyle.java) | FontStyle.normal | Font style for the tick labels, follows CSS font-style options.
| labelOffset | int | 0 | The distance in pixels to offset the label from the centre point of the tick
| max | double | Double.MAX_VALUE | User defined maximum number for the scale, overrides maximum value from data. 
| maxRotation | int | 50 | The maximum rotation for tick labels when rotating to condense labels.
| maxTicksLimit | int | 11 | Maximum number of ticks and gridlines to show.
| min | double | Double.MIN_VALUE | User defined minimum number for the scale, overrides minimum value from data.
| minRotation | int | 0 | The minimum rotation for tick labels.
| mirror | boolean | false | The flips tick labels around axis, displaying the labels inside the chart instead of outside.
| padding | int | 0 | The padding between the tick label and the axis.
| reverse | boolean | false | Reverses order of tick labels.
| showLabelBackdrop | boolean | true | If true, draw a background behind the tick labels
| stepSize | double | Double.MIN_VALUE | User defined fixed step size for the scale.
| suggestedMax | double | Double.MAX_VALUE | Adjustment used when calculating the maximum data value.
| suggestedMin | double | Double.MIN_VALUE | Adjustment used when calculating the minimum data value.
| precision | int | 0 | If defined and `stepSize` is not specified, the step size will be rounded to this many decimal places.
| source | [org.pepstock.charba.client.enums.TickSource](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/TickSource.java) | TickSource.auto | How ticks are generated on axis time

### Minor Tick

The minorTick configuration defines options for the minor tick marks that are generated by the axis. Omitted options are inherited from `ticks` configuration.

The minor ticks configuration is nested below the ticks configuration using 

```java

Defaults.get().getScale().getTicks().getMinor();

```

The following are the attributes that you can set:

| Name | Type | Default | Description
| -----| ---- | --------| -----------
| fontColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | '#666' | Font color for tick labels.
| fontFamily | String | "'Helvetica Neue', 'Helvetica', 'Arial', sans-serif" | Font family for the tick labels, follows CSS font-family options.
| fontSize | int | 12 | Font size for the tick labels.
| fontStyle | [org.pepstock.charba.client.enums.FontStyle](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/FontStyle.java) | FontStyle.normal | Font style for the tick labels, follows CSS font-style options

### Major Tick

The majorTick configuration defines options for the major tick marks that are generated by the axis. Omitted options are inherited from `ticks` configuration.

The major ticks configuration is nested below the ticks configuration using 

```java

Defaults.get().getScale().getTicks().getMajor();

```

The following are the attributes that you can set:

| Name | Type | Default | Description
| -----| ---- | --------| -----------
| fontColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | '#666' | Font color for tick labels.
| fontFamily | String | "'Helvetica Neue', 'Helvetica', 'Arial', sans-serif" | Font family for the tick labels, follows CSS font-family options.
| fontSize | int | 12 | Font size for the tick labels.
| fontStyle | [org.pepstock.charba.client.enums.FontStyle](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/FontStyle.java) | FontStyle.normal | Font style for the tick labels, follows CSS font-style options

## ScaleLabel

The scale label configuration defines options for the scale title. Note that this only applies to cartesian axes.

The [ScaleLabel](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/options/ScaleLabel.java) configuration is nested below the scale configuration using 

```java

Defaults.get().getScale().getScaleLabel();

```

The following are the attributes that you can set:

| Name | Type | Default | Description
| -----| ---- | --------| -----------
| display | boolean | false | If true, display the axis title.
| fontColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | '#666' | Font color for scale title.
| fontFamily | String | "'Helvetica Neue', 'Helvetica', 'Arial', sans-serif" | Font family for the scale title, follows CSS font-family options.
| fontSize | int | 12 | Font size for scale title.
| fontStyle | [org.pepstock.charba.client.enums.FontStyle](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/FontStyle.java) | FontStyle.normal | Font style for the scale title, follows CSS font-style options 
| labelString | String | '' | The text for the title.
| lineHeight | double | 1.2 | Height of an individual line of text (see [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/line-height))

### Padding

Padding to apply around scale labels. Only `top` and `bottom` are implemented.

The [Padding](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/options/ScaleLabelPadding.java) configuration is nested below the scale configuration using 

```java

Defaults.get().getScale().getScaleLabel().getPadding();

```

The following are the attributes that you can set:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| bottom | int | 4 | the padding bottom in pixel.
| left | int | 4 | the padding left in pixel.
| right | int | 4 | the padding right in pixel.
| top | int | 4 | the padding top in pixel.	
	
## AngleLines

The angle lines options are used to configure angled lines that radiate from the center of the chart to the point labels.

The [AngleLines](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/options/AngleLines.java) configuration is nested below the scale configuration using 

```java

Defaults.get().getScale().getAngleLines();

```

The following are the attributes that you can set:

| Name | Type | Default | Description
| -----| ---- | --------| -----------
| color | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | rgba(0, 0, 0, 0.1)` | Color of angled lines. 
| display | boolean | true | if true, angle lines are shown.
| lineWidth | int | 1 | Width of angled lines.

## PointLabels

The point labels options are used to configure the point labels that are shown on the perimeter of the scale.

The [PointLabels](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/options/PointLabels.java) configuration is nested below the scale configuration using 

```java

Defaults.get().getScale().getPointLabels();

```

The following are the attributes that you can set:

| Name | Type | Default | Description
| -----| ---- | --------| -----------
| display | boolean | true | if true, point labels are shown.
| fontColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | '#666' | Font color for point labels.
| fontFamily | String | "'Helvetica Neue', 'Helvetica', 'Arial', sans-serif" | Font family to use when rendering labels.
| fontSize | int | 10 | font size in pixels
| fontStyle | [org.pepstock.charba.client.enums.FontStyle](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/FontStyle.java) | FontStyle.normal | Font style to use when rendering point labels.

## Time

The time options are used to configure the time axis.

The [Time](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/options/Time.java) configuration is nested below the scale configuration using 

```java

Defaults.get().getScale().getTime();

```

The following are the attributes that you can set:

| Name | Type | Default | Description
| -----| ---- | --------| -----------
| isoWeekday | boolean | false | If true and the unit is set to 'week', then the first day of the week will be Monday. Otherwise, it will be Sunday.
| max | java.util.Date | null | If defined, this will override the data maximum
| min | java.util.Date | null | If defined, this will override the data minimum
| parser | String | null | interpreted as a custom format to be used to parse the date.
| round | [org.pepstock.charba.client.enums.TimeUnit](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/TimeUnit.java) | null | If defined, dates will be rounded to the start of this unit.
| tooltipFormat | String | null | Format string to use for the tooltip.
| unit | [org.pepstock.charba.client.enums.TimeUnit](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/TimeUnit.java) | null | If defined, will force the unit to be a certain type.
| stepSize | int | 1 | The number of units between grid lines.
| minUnit | [org.pepstock.charba.client.enums.TimeUnit](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/TimeUnit.java) | TimeUnit.millisecond | The minimum display format to be used for a time unit.

For more details, have a look how to configure a [cartesian time axis](CartesianTimeAxes).

# Charts

To change the global scale for a specific chart type, **Charba** is providing the method `getOptions` in the [org.pepstock.charba.client.Defaults](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/Defaults.java).

With this method you can get all global configuration for a specific chart of [Chart.JS](http://www.chartjs.org/) and you have got all `set` and `get` methods to change or retrieve the global configuration items.

The chart type are defined into a enumeration, [org.pepstock.charba.client.ChartType](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/ChartType.java) but, by controllers, you can create your chart type, therefore the method will accept a [Type](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/Type.java) object.

```java

// --------------------------------------
// GLOBAL options for specific chart type
// --------------------------------------
Defaults.get().getOptions(ChartType.line).setResponsive(false);
Defaults.get().getOptions(ChartType.line).setMaintainAspectRatio(true);

double circumference = Defaults.get().getOptions(ChartType.line).getCircumference();

Defaults.get().getOptions(ChartType.line).getElements().getPoint().setPointStyle(PointStyle.rect);

``` 
