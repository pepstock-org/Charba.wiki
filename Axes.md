# Axes

Axes are an integral part of a chart. They are used to determine how data maps to a pixel value on the chart. In a cartesian chart, there is 1 or more X axis and 1 or more Y axis to map points onto the 2 dimensional chart. These axes are know as ['cartesian axes'](CartesianAxes).

In a radial chart, such as a radar chart or a polar area chart, there is a single axis that maps points in the angular and radial directions. These are known as ['radial axes'](RadialAxes).


## Common Configuration

The following properties are common to all axes provided by Chart.js

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| display | boolean | true | If set to `false` the axis is hidden from view. Overrides *gridLines.display*, *scaleLabel.display*, and *ticks.display*.
| weight | int | 0 | The weight used to sort the axis. Higher weights are further away from the chart area.
| type | AxisType | AxisType.linear | Type of scale being employed.

## Callbacks

There are a number of config callbacks that can be used to change parameters in the scale at different points in the update process.

To add a callback, see the following example:

```java
axis.setUpdateCallback(new AxisUpdateCallback() {

	// methods implementation

});
```

### BuildTicks callback

This callback can be used to change parameters in the scale during ticks building. To implement this callback, you must implement [this interface](https://github.com/pepstock-org/Charba/blob/1.2/src/org/pepstock/charba/client/callbacks/AxisBuildTicksCallback.java). 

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

This callback can be used to change parameters in the scale during tick rotation. To implement this callback, you must implement [this interface](https://github.com/pepstock-org/Charba/blob/1.2/src/org/pepstock/charba/client/callbacks/AxisCalculateTickRotationCallback.java). 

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

This callback can be used to change parameters in the scale during data limits determination. To implement this callback, you must implement [this interface](https://github.com/pepstock-org/Charba/blob/1.2/src/org/pepstock/charba/client/callbacks/AxisDataLimitsCallback.java). 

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

This callback can be used to change parameters in the scale during setting dimensions. To implement this callback, you must implement [this interface](https://github.com/pepstock-org/Charba/blob/1.2/src/org/pepstock/charba/client/callbacks/AxisDimensionsCallback.java). 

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

This callback can be used to change parameters in the scale during fitting phase. To implement this callback, you must implement [this interface](https://github.com/pepstock-org/Charba/blob/1.2/src/org/pepstock/charba/client/callbacks/AxisFitCallback.java). 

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

This callback can be used to change parameters in the scale during ticks label conversion. To implement this callback, you must implement [this interface](https://github.com/pepstock-org/Charba/blob/1.2/src/org/pepstock/charba/client/callbacks/AxisTickToLabelConversionCallback.java). 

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

This callback can be used to change parameters in the scale during updating. To implement this callback, you must implement [this interface](https://github.com/pepstock-org/Charba/blob/1.2/src/org/pepstock/charba/client/callbacks/AxisUpdateCallback.java). 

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
