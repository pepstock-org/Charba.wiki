The options are used to change how the chart behaves. There are properties to control styling, fonts, the legend, etc.

This concept is allowing for changing options globally across chart types, using chart type defaults and scales defaults appropriately, avoiding the need to specify options for each instance, or the default for a particular chart type.

**Charba** doesn't merges the options object but delegates [Chart.JS](http://www.chartjs.org/) to do it which merges the option object passed to the chart with the global configuration.

This way you can be as specific as you would like in your individual chart configuration, while still changing the defaults for all chart types where applicable. The defaults for each chart type are discussed in the documentation for that chart type.

**Charba** is providing a singleton [org.pepstock.charba.client.Defaults](https://github.com/pepstock-org/Charba/blob/master/src/org/pepstock/charba/client/Defaults.java) which allows the developer to set the global options for all charts.

It's not currently possible to set any callbacks or any events handler at defaults level, but only at chart instance level.

# Options

To change the global options, **Charba** is providing the method ```getGlobal``` in the [org.pepstock.charba.client.Defaults](https://github.com/pepstock-org/Charba/blob/master/src/org/pepstock/charba/client/Defaults.java).

With this method you can get all global configuration of [Chart.JS](http://www.chartjs.org/) and you have got all ```set``` and ```get``` methods to change or retrieve the global configuration items.

```java

	Defaults.getGlobal().setResponsive(false);
	Defaults.getGlobal().setMaintainAspectRatio(true);

	double circumference = Defaults.getGlobal().getCircumference();

```

The following are the attributes that you can set:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| circumference | double | 2 * Math.PI | The sweep to allow arcs to cover.
| cutoutPercentage | double | 0 | The percentage of the chart that is cut out of the middle.
| defaultColor | String | rgba(0,0,0,0.1) | The default color to use in the chart, on all objects.
| defaultFontColor | String | '#666' | Default font color for all text.
| defaultFontFamily | String | "'Helvetica Neue', 'Helvetica', 'Arial', sans-serif" | Default font family for all text.
| defaultFontSize | int | 12 | Default font size (in px) for text. Does not apply to radialLinear scale point labels.
| defaultFontStyle | FontStyle | FontStyle.normal | Default font style. Does not apply to tooltip title or footer. Does not apply to chart title.
| events | Event[] | [Event.mousemove, Event.mouseout, Event.click, Event.touchstart, Event.touchmove, Event.touchend] | The events option defines the browser events that the chart should listen to for tooltips and hovering.
| maintainAspectRatio | boolean | true | Maintain the original canvas aspect ratio (width / height) when resizing.
| responsive | boolean |  true | Resizes the chart canvas when its container does.
| responsiveAnimationDuration | int | 0 | Duration in milliseconds it takes to animate to new size after a resize event.
| rotation | double | -0.5 * Math.PI | The starting angle to draw arcs from.
| showLines | boolean | true | If false, the lines between points are not drawn.
| spanGaps | boolean | false | If false, NaN data causes a break in the line.
| startAngle | double | -0.5 * Math.PI | The starting angle to draw arcs for the first item in a dataset.

## Hover

The hover configuration is passed using the [Hover](https://github.com/pepstock-org/Charba/blob/master/src/org/pepstock/charba/client/defaults/global/Hover.java) object into defaults one:

```java

	Defaults.getGlobal().getHover();

```

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| animationDuration | int | 400 | Duration in milliseconds it takes to animate hover style changes.
| axis |InteractionAxis | InteractionAxis.x | Define which directions are used in calculating distances.
| intersect | boolean | true | if true, the hover mode only applies when the mouse position intersects an item on the chart.
| mode | InteractionMode | InteractionMode.nearest | Sets which elements appear in the tooltip.

## Animation

**Charba** (leveraging on [Chart.JS](http://www.chartjs.org/)) animates charts out of the box. A number of options are provided to configure how the animation looks and how long it takes

The animation configuration is passed using the [Animation](https://github.com/pepstock-org/Charba/blob/master/src/org/pepstock/charba/client/defaults/global/Animation.java) object into defaults one:

```java

	Defaults.getGlobal().getAnimation();

```

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| animateRotate | boolean | default | 
| animateScale | boolean | default | 
| duration | int | 1000 | The number of milliseconds an animation takes.
| easing | Easing | Easing.easeOutQuart | Easing function to use.

See [Robert Penner's easing equations](http://robertpenner.com/easing/).

## Tooltips

The tooltips configuration is passed using the [Tooltips](https://github.com/pepstock-org/Charba/blob/master/src/org/pepstock/charba/client/defaults/global/Tooltips.java) object into defaults one:

```java

	Defaults.getGlobal().getTooltips();

```

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| backgroundColor | String | rgba(0,0,0,0.8) | Background color of the tooltips.
| bodyAlign | TextAlign | TextAlign.left | Alignment of body element of the tooltips.
| bodyFontColor | String | '#fff' | Body font color.
| bodyFontFamily | String | "'Helvetica Neue', 'Helvetica', 'Arial', sans-serif" | Body line font.
| bodyFontSize | int | 12 | Body font size. 
| bodyFontStyle | FontStyle | FontSytle.normal | Body font style 
| bodySpacing | int | 2 | Spacing to add to top and bottom of each tooltip item. 
| borderColor | String | rgba(0,0,0,0)' | Color of the border.
| borderWidth | int | 0 | Size of the border. 
| caretPadding | int | 2 | Extra distance to move the end of the tooltip arrow away from the tooltip point. 
| caretSize | int | 5 | Size, in px, of the tooltip arrow.
| cornerRadius | int | 6 | Radius of tooltip corner curves. 
| displayColors | boolean | true | if true, color boxes are shown in the tooltip.
| enabled | boolean | true | Are on-canvas tooltips enabled.
| footerAlign | TextAlign | TextAlign.left | Alignment of footer element of the tooltips. 
| footerFontColor | String | '#fff' | Footer font color.
| footerFontFamily | String | "'Helvetica Neue', 'Helvetica', 'Arial', sans-serif" | Footer font.
| footerFontSize | int | 12 | Footer font size.
| footerFontStyle | FontStyle | FontStyle.bold | Footer font style.
| footerMarginTop | int | 6 | Margin to add before drawing the footer.
| footerSpacing | int | 2 | Spacing to add to top and bottom of each footer line.
| intersect | boolean | true | if true, the tooltip mode applies only when the mouse position intersects with an element. If false, the mode will be applied at all times.
| mode | InteractionMode | InteractionMode.nearest | Sets which elements appear in the tooltip.  
| multiKeyBackground | String | '#fff' | Color to draw behind the colored boxes when multiple items are in the tooltip.
| position | TooltipPosition | TooltipPosition.average | The mode for positioning the tooltip.
| titleAlign | TextAlign | TextAlign.left | Alignment of title element of the tooltips.
| titleFontColor | String | '#fff' | Title font color 
| titleFontFamily | String | "'Helvetica Neue', 'Helvetica', 'Arial', sans-serif" | Title font 
| titleFontSize | int | 12 | Title font size 
| titleFontStyle | FontStyle | FontStyle.bold | Title font style
| titleMarginBottom | int | 6 | Margin to add on bottom of title section.
| titleSpacing | int | 2 | Spacing to add to top and bottom of each title line. 
| xPadding | int | 6 | Padding to add on left and right of tooltip.
| yPadding | int | 6 | Padding to add on top and bottom of tooltip.

## Title

The chart title defines text to draw at the top of the chart.

The title configuration is passed using the [Title](https://github.com/pepstock-org/Charba/blob/master/src/org/pepstock/charba/client/defaults/global/Title.java) object into defaults one:

```java

	Defaults.getGlobal().getTitle();

```

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| display | boolean | false | is the title shown.
| fontColor | String | '#666' | Font color.
| fontFamily | String | "'Helvetica Neue', 'Helvetica', 'Arial', sans-serif" | Font family for the title text.
| fontSize | int | 12 | Font size. 
| fontStyle | FontStyle | FontStyle.bold | Font style.
| fullWidth | boolean | true |  Marks that this box should take the full width of the canvas (pushing down other boxes). 
| lineHeight | double | 1.2 | Height of an individual line of text. 
| padding | int | 10 | Number of pixels to add above and below the title text.
| position | Position | Poistion.top | Position of title.

## Legend

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| display | boolean | default | 
| fullWidth | boolean | default | 
| position | Position | default | 
| reverse | boolean | default | 

## Elements

### Point

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| backgroundColor | String | rgba(0,0,0,0.1) | Point fill color.
| borderColor | String | rgba(0,0,0,0.1) | Point stroke color.
| borderWidth | int | 1 | Point stroke width. 
| hitRadius | int | 1 | Extra radius added to point radius for hit detection. 
| hoverBorderWidth | int | 1 | Stroke width when hovered. 
| hoverRadius | int | 4 | Point radius when hovered. 
| pointStyle | PointStyle | PointStyle.circle | Point style.
| radius | int | 3 | Point radius.

### Line

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| backgroundColor | String | default | 
| borderCapStyle | CapStyle | default | 
| borderColor | String | default | 
| borderDash | int[] | default | 
| borderDashOffset | int | default | 
| borderJoinStyle | JoinStyle | default | 
| borderWidth | int | default | 
| capBezierPoints | boolean | default | 
| fill | Fill | default | 
| fill | boolean | default | 
| stepped | boolean | default | 
| tension | double | default | 

### Arc

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| backgroundColor | String | default | 
| borderColor | String | default | 
| borderWidth | int | default | 

### Rectangle

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| backgroundColor | String | default | 
| borderColor | String | default | 
| borderSkipped | Position | default | 
| borderWidth | int | default | 

# Scales

To change the global scale, **Charba** is providing the method ```getScale``` in the [org.pepstock.charba.client.Defaults](https://github.com/pepstock-org/Charba/blob/master/src/org/pepstock/charba/client/Defaults.java).

With this method you can get all global configuration of [Chart.JS](http://www.chartjs.org/) for scale (common one, not related to chart type) and you have got all ```set``` and ```get``` methods to change or retrieve the global configuration items.


```java

	Defaults.getScale().setStacked(true);

```

# Charts

To change the global scale for a specific chart type, **Charba** is providing the method ```getChartGlobal``` in the [org.pepstock.charba.client.Defaults](https://github.com/pepstock-org/Charba/blob/master/src/org/pepstock/charba/client/Defaults.java).

With this method you can get all global configuration for a specific chart of [Chart.JS](http://www.chartjs.org/) and you have got all ```set``` and ```get``` methods to change or retrieve the global configuration items.

The chart type are defined into a enumeration, [org.pepstock.charba.client.Type](https://github.com/pepstock-org/Charba/blob/master/src/org/pepstock/charba/client/Type.java).

```java

	Defaults.getChartGlobal(Type.line).getElements().getPoint().setPointStyle(PointStyle.rect);

``` 