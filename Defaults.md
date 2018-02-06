The options are used to change how the chart behaves. There are properties to control styling, fonts, the legend, etc.

This concept is allowing for changing options globally across chart types, using chart type defaults and scales defaults appropriately, avoiding the need to specify options for each instance, or the default for a particular chart type.

**Charba** doesn't merges the options object but delegates  [Chart.JS](http://www.chartjs.org/) to do it which merges the option object passed to the chart with the global configuration.

This way you can be as specific as you would like in your individual chart configuration, while still changing the defaults for all chart types where applicable. The defaults for each chart type are discussed in the documentation for that chart type.

**Charba** is providing a singleton [org.pepstock.charba.client.Defaults](https://github.com/pepstock-org/Charba/blob/master/src/org/pepstock/charba/client/Defaults.java) which allows the developer to set the global options for all charts.

# Options

To change the global options, **Charba** is providing the method ```getGlobal``` in the [org.pepstock.charba.client.Defaults](https://github.com/pepstock-org/Charba/blob/master/src/org/pepstock/charba/client/Defaults.java).

With this method you can get all global configuration of [Chart.JS](http://www.chartjs.org/) and you have got all ```set``` and ```get``` methods to change or retrieve the global configuration items.

```java

	Defaults.getGlobal().setResponsive(false);
	Defaults.getGlobal().getElements().getPoint().setPointStyle(PointStyle.rect);

```

The following are the attributes that you can set:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| `responsiveAnimationDuration` | `int` | `0` | Duration in milliseconds it takes to animate to new size after a resize event.
| `maintainAspectRatio` | `boolean` | `true` | Maintain the original canvas aspect ratio `(width / height)` when resizing. 
| `defaultFontColor` | `java.lang.String` | `'#666'` | Default font color for all text.
| `defaultFontSize` | `int` | `12` | Default font size (in px) for text. Does not apply to radialLinear scale point labels.
| `defaultFontStyle` | `org.pepstock.charba.client.enums.FontStyle` | `FontStyle.normal` | Default font style. Does not apply to tooltip title or footer. Does not apply to chart title.
| `defaultFontFamily` | `java.lang.String` | `"'Helvetica Neue', 'Helvetica', 'Arial', sans-serif"` | Default font family for all text.
| `cutoutPercentage` | `double` | `default` | 
| `events` | `org.pepstock.charba.client.enums.Event[]` | `[Event.mousemove, Event.mouseout, Event.click, Event.touchstart, Event.touchmove, Event.touchend]` | The `events` option defines the browser events that the chart should listen to for tooltips and hovering
| `responsive` | `boolean` |  `true` | Resizes the chart canvas when its container does.
| `defaultColor` | `java.lang.String` | `default` | a
| `showLines` | `boolean` | `default` | a
| `spanGaps` | `boolean` | `default` | a
| `rotation` | `double` | `default` | a
| `circumference` | `double` | `default` | a
| `startAngle` | `double` | `default` |  a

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