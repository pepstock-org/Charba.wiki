# Axes

Axes are an integral part of a chart. They are used to determine how data maps to a pixel value on the chart. In a cartesian chart, there is 1 or more X axis and 1 or more Y axis to map points onto the 2 dimensional chart. These axes are know as ['cartesian axes'](CartesianAxes).

In a radial chart, such as a radar chart or a polar area chart, there is a single axis that maps points in the angular and radial directions. These are known as ['radial axes'](RadialAxes).

There are a number of options to allow styling an axis. There are settings to control [grid lines](#gridlines) and [ticks](#ticks).

## Common Configuration

The following properties are common to all axes provided by Chart.js

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| display | boolean | true | If set to `false` the axis is hidden from view. Overrides *gridLines.display*, *scaleLabel.display*, and *ticks.display*.
| weight | int | 0 | The weight used to sort the axis. Higher weights are further away from the chart area.
| type | AxisType | AxisType.linear | Type of scale being employed. See available [axis types](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/AxisType.java).

## Callbacks

There are a number of config callbacks that can be used to change parameters in the scale at different points in the update process.

To add a callback, see the following example:

```java
axis.setUpdateCallback(new AxisUpdateCallback() {

	// methods implementation

});
```

### BuildTicks callback

This callback can be used to change parameters in the scale during ticks building. To implement this callback, you must implement [this interface](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/callbacks/AxisBuildTicksCallback.java). 

```java
public interface AxisBuildTicksCallback {

	/**
	 * Callback that runs before ticks are created.
	 * 
	 * @param chart chart instance
	 * @param item axis item instance
	 * @see org.pepstock.charba.client.AbstractChart
	 * @see org.pepstock.charba.client.items.AxisItem
	 */
	void onBeforeBuildTicks(AbstractChart<?, ?> chart, AxisItem item);

	/**
	 * Callback that runs after ticks are created. Useful for filtering ticks.
	 * 
	 * @param chart chart instance
	 * @param item axis item instance
	 * @see org.pepstock.charba.client.AbstractChart
	 * @see org.pepstock.charba.client.items.AxisItem
	 */
	void onAfterBuildTicks(AbstractChart<?, ?> chart, AxisItem item);

}
```

### Calculate tick rotation callback

This callback can be used to change parameters in the scale during tick rotation. To implement this callback, you must implement [this interface](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/callbacks/AxisCalculateTickRotationCallback.java). 

```java
public interface AxisCalculateTickRotationCallback {

	/**
	 * Callback that runs before tick rotation is determined.
	 * 
	 * @param chart chart instance
	 * @param item axis item instance
	 * @see org.pepstock.charba.client.AbstractChart
	 * @see org.pepstock.charba.client.items.AxisItem
	 */
	void onBeforeCalculateTickRotation(AbstractChart<?, ?> chart, AxisItem item);

	/**
	 * Callback that runs after tick rotation is determined.
	 * 
	 * @param chart chart instance
	 * @param item axis item instance
	 * @see org.pepstock.charba.client.AbstractChart
	 * @see org.pepstock.charba.client.items.AxisItem
	 */
	void onAfterCalculateTickRotation(AbstractChart<?, ?> chart, AxisItem item);

}
```

### Data limit callback

This callback can be used to change parameters in the scale during data limits determination. To implement this callback, you must implement [this interface](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/callbacks/AxisDataLimitsCallback.java). 

```java
public interface AxisDataLimitsCallback {

	/**
	 * Callback that runs before data limits are determined.
	 * 
	 * @param chart chart instance
	 * @param item axis item instance
	 * @see org.pepstock.charba.client.AbstractChart
	 * @see org.pepstock.charba.client.items.AxisItem
	 */
	void onBeforeDataLimits(AbstractChart<?, ?> chart, AxisItem item);

	/**
	 * Callback that runs after data limits are determined.
	 * 
	 * @param chart chart instance
	 * @param item axis item instance
	 * @see org.pepstock.charba.client.AbstractChart
	 * @see org.pepstock.charba.client.items.AxisItem
	 */
	void onAfterDataLimits(AbstractChart<?, ?> chart, AxisItem item);

}
```

### Dimensions callback

This callback can be used to change parameters in the scale during setting dimensions. To implement this callback, you must implement [this interface](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/callbacks/AxisDimensionsCallback.java). 

```java
public interface AxisDimensionsCallback {

	/**
	 * Callback that runs before dimensions are set.
	 * 
	 * @param chart chart instance
	 * @param item axis item instance instance
	 * @see org.pepstock.charba.client.AbstractChart
	 * @see org.pepstock.charba.client.items.AxisItem
	 */
	void onBeforeSetDimensions(AbstractChart<?, ?> chart, AxisItem item);

	/**
	 * Callback that runs after dimensions are set.
	 * 
	 * @param chart chart instance
	 * @param item axis item instance instance
	 * @see org.pepstock.charba.client.AbstractChart
	 * @see org.pepstock.charba.client.items.AxisItem
	 */
	void onAfterSetDimensions(AbstractChart<?, ?> chart, AxisItem item);

}
```

### Fit callback

This callback can be used to change parameters in the scale during fitting phase. To implement this callback, you must implement [this interface](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/callbacks/AxisFitCallback.java). 

```java
public interface AxisFitCallback {

	/**
	 * Callback that runs before the scale fits to the canvas.
	 * 
	 * @param chart chart instance
	 * @param item axis item instance instance
	 * @see org.pepstock.charba.client.AbstractChart
	 * @see org.pepstock.charba.client.items.AxisItem
	 */
	void onBeforeFit(AbstractChart<?, ?> chart, AxisItem item);

	/**
	 * Callback that runs after the scale fits to the canvas.
	 * 
	 * @param chart chart instance
	 * @param item axis item instance instance
	 * @see org.pepstock.charba.client.AbstractChart
	 * @see org.pepstock.charba.client.items.AxisItem
	 */
	void onAfterFit(AbstractChart<?, ?> chart, AxisItem item);

}
```

### Tick to label conversion callback

This callback can be used to change parameters in the scale during ticks label conversion. To implement this callback, you must implement [this interface](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/callbacks/AxisTickToLabelConversionCallback.java). 

```java
public interface AxisTickToLabelConversionCallback {

	/**
	 * Callback that runs before ticks are converted into strings.
	 * 
	 * @param chart chart instance
	 * @param item axis item instance
	 * @see org.pepstock.charba.client.AbstractChart
	 * @see org.pepstock.charba.client.items.AxisItem
	 */
	void onBeforeTickToLabelConversion(AbstractChart<?, ?> chart, AxisItem item);

	/**
	 * Callback that runs after ticks are converted into strings.
	 * 
	 * @param chart chart instance
	 * @param item axis item instance
	 * @see org.pepstock.charba.client.AbstractChart
	 * @see org.pepstock.charba.client.items.AxisItem
	 */
	void onAfterTickToLabelConversion(AbstractChart<?, ?> chart, AxisItem item);

}
```

### Update callback

This callback can be used to change parameters in the scale during updating. To implement this callback, you must implement [this interface](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/callbacks/AxisUpdateCallback.java). 

```java
public interface AxisUpdateCallback {

	/**
	 * Callback called before the update process starts.
	 * 
	 * @param chart chart instance
	 * @param item axis item instance
	 * @see org.pepstock.charba.client.AbstractChart
	 * @see org.pepstock.charba.client.items.AxisItem
	 */
	void onBeforeUpdate(AbstractChart<?, ?> chart, AxisItem item);

	/**
	 * Callback that runs at the end of the update process.
	 * 
	 * @param chart chart instance
	 * @param item axis item instance
	 * @see org.pepstock.charba.client.AbstractChart
	 * @see org.pepstock.charba.client.items.AxisItem
	 */
	void onAfterUpdate(AbstractChart<?, ?> chart, AxisItem item);

}
```

## GridLines

It defines options for the grid lines that run perpendicular to the axis. All axes are providing the capability to set and get the options, by the **set** and **get** methods of options, both at chart and global level, as following:

```java

// chart
CartesianLinearAxis axis = new CartesianLinearAxis(chart);
axis.getGridLines().setLineWidth(5);
axis.getGridLines().getLineWidth();
// global
Defaults.getScale().getGridLines().setLineWidth(5);
Defaults.getScale().getGridLines().getLineWidth();

```

Table with options:

| Name | Type | Default | Description
| -----| ---- | --------| -----------
| display | Boolean | true | If false, do not display grid lines for this axis.
| color | String[] | rgba(0,0,0,0.1) | The color of the grid lines. If specified as an array, the first color applies to the first grid line, the second to the second grid line and so on.
| borderDash | int[] | [] | Length and spacing of dashes on grid lines.
| borderDashOffset | int | 0 | Offset for line dashes.
| lineWidth | int[] | 1 | Stroke width of grid lines.
| drawBorder | boolean | true | If true, draw border at the edge between the axis and the chart area.
| drawOnChartArea | boolean | true | If true, draw lines on the chart area inside the axis lines. This is useful when there are multiple axes and you need to control which grid lines are drawn.
| drawTicks | boolean | true | If true, draw lines beside the ticks in the axis area beside the chart.
| tickMarkLength | int | 10 | Length in pixels that the grid lines will draw into the axis area.
| zeroLineWidth | int | 1 | Stroke width of the grid line for the first index (index 0).
| zeroLineColor | String | rgba(0,0,0,0.25) | Stroke color of the grid line for the first index (index 0).
| zeroLineBorderDash | int[] | [] | Length and spacing of dashes of the grid line for the first index (index 0).
| zeroLineBorderDashOffset | int | 0 | Offset for line dashes of the grid line for the first index (index 0).
| offsetGridLines | boolean | false | If true, grid lines will be shifted to be between labels. This is set to true in the bar chart by default.
| circular | boolean | false |If true, grid lines are circular (on radar chart only)


## Ticks

All ticks generated by axes can be configured. All axes are providing the capability to set and get the options, by the **set** and **get** methods of options, both at chart and global level, as following:

```java

// chart
CartesianLinearAxis axis = new CartesianLinearAxis(chart);
axis.getTicks().setReverse(true);
axis.getTicks().isReverse();
// global
Defaults.getScale().getTicks().setReverse(true);
Defaults.getScale().getTicks().isReverse();

```

Table with options:

| Name | Type | Default | Description
| -----| ---- | --------| -----------
| display | boolean | true | If true, show tick marks
| fontColor | String | #666 | Font color for tick labels.
| fontFamily | String | 'Helvetica Neue', 'Helvetica', 'Arial', sans-serif | Font family for the tick labels, follows CSS font-family options.
| fontSize | int | 12 | Font size for the tick labels.
| fontStyle | FontStyle | FontStyle.normal | Font style for the tick labels, follows CSS font-style options (i.e. normal, italic, oblique, initial, inherit).
| reverse | boolean | false | Reverses order of tick labels.

The further customization of ticks, a callback and other 2 ticks objects are provided.

### Callback

It is also common to want to change the tick marks to include information about the data type. For example, adding a dollar sign ('$'). To do this, you need to implement a ticks callback in the axis configuration.

To set a custom callback, you can set a [TickCallback](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/callbacks/TickCallback.java) instance to the axis options, as following:

```java

axis.getTicks().setCallback(new TickCallback() {

	/**
	 * Changes the tick marks to include information about the data type.
	 * 
	 * @param chart chart instance
	 * @param item tick item to be changed
	 * @return the tick to apply or if the callback returns <code>null</code> the associated grid line will be hidden.
	 * @see org.pepstock.charba.client.AbstractChart
	 * @see org.pepstock.charba.client.items.TickItem
	 */
	public String onCallback(AbstractChart<?, ?> chart, TickItem item){
		// add $
		return "$" + item.getValue();
	}
			
});

```

The callback receives an instance of [TickItem](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/items/TickItem.java) with basic information about the tick to shown.

#### NoSelectedDatasetTicksCallback implementation

Charba is provising common implementation for tick callback to format the number of ticks in case of all datasets are hidden, to avoid the annoying standard format of double.

The class is named [NoSelectedDatasetTicksCallback](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/callbacks/impl/NoSelectedDatasetTicksCallback.java) into package `org.pepstock.charba.client.callbacks.impl`.

To set the callback, you can set an instance to the axis options, as following:

```java

axis.getTicks().setCallback(new NoSelectedDatasetTicksCallback());

```

### Minor tick

It defines options for the minor tick marks that are generated by the axis. Omitted options are inherited from ticks configuration.

To configure the minor tick, you can set values to the instance in the axis options, as following:

```java

axis.getTicks().getMinor().setFontSize(16);

```

Table with options:

| Name | Type | Default | Description
| -----| ---- | --------| -----------
| fontColor | IsColor | #666 | Font color for tick labels.
| fontFamily | String | 'Helvetica Neue', 'Helvetica', 'Arial', sans-serif | Font family for the tick labels, follows CSS font-family options.
| fontSize | int | 12 | Font size for the tick labels.
| fontStyle | FontStyle | FontStyle.normal | Font style for the tick labels, follows CSS font-style options (i.e. normal, italic, oblique, initial, inherit).

The minor tick can contain a specific callback for customization, see [here](#callback).

### Major tick

It defines options for the major tick marks that are generated by the axis. Omitted options are inherited from ticks configuration.

To configure the major tick, you can set values to the instance in the axis options, as following:

```java

axis.getTicks().getMajor().setFontSize(16);

```

Table with options:

| Name | Type | Default | Description
| -----| ---- | --------| -----------
| fontColor | IsColor | #666 | Font color for tick labels.
| fontFamily | String | 'Helvetica Neue', 'Helvetica', 'Arial', sans-serif | Font family for the tick labels, follows CSS font-family options.
| fontSize | int | 12 | Font size for the tick labels.
| fontStyle | FontStyle | FontStyle.normal | Font style for the tick labels, follows CSS font-style options (i.e. normal, italic, oblique, initial, inherit).

The major tick can contain a specific callback for customization, see [here](#callback).

