**Charba** provides out of the box the feature to enable [Zoom](https://github.com/chartjs/chartjs-plugin-zoom) which is a light weight plugin to zoom and pan a chart.

**Charba** is injecting the `chartjs-plugin-zoom.min.js`, the released version [0.7.5](https://github.com/chartjs/chartjs-plugin-zoom/releases/tag/v0.7.5).

The plugin is providing 2 main actions to apply on a chart:

  * **panning**, which refers to the horizontal or vertical scrolling of a chart wider than the display, can be done via the mouse or with a finger
  * **zooming**, which maintains focus when the chart size changes, is done via the mouse wheel or via a pinch gesture
  
[Hammer.JS](https://github.com/hammerjs/hammer.js) javaScript library is used for gesture recognition.

[[images/labels.png|align=center]]

## Activation

The zoom plugin is injected directly into document.

The plugin ID is a constant everywhere available, `ZoomPlugin.ID`, in [ZoomPlugin](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/zoom/ZoomPlugin.html) entry point.

This plugin registers itself globally, meaning that once injected, all charts will display labels. In case you want it enabled only for a few charts, you can enable it as following:

```java
// --------------------------------------
// enabling the plugin without any parameter
// the plugin is NOT registered to all charts
// --------------------------------------
ZoomPlugin.enable();

// --------------------------------------
// enabling the plugin with `true` parameter
// the plugin is registered to all charts
// --------------------------------------
ZoomPlugin.enable(true)
```

To activate the plugin in a specific chart, it's enough to provide the configuration options (see [below](Zoom#configuration)) or enabling it by:

```java
// --------------------------------------
// enabling the plugin to a chart instance 
// by an options
// --------------------------------------
chart.getOptions().getPlugins().setOptions(ZoomPlugin.ID, options);

// --------------------------------------
// Another way to store the plugin options
// enabling the plugin to a chart instance 
// --------------------------------------
chart.getOptions().getPlugins().setOptions(options);

// --------------------------------------
// enabling the plugin to a chart instance 
// by a boolean using default
// --------------------------------------
chart.getOptions().getPlugins().setEnabled(ZoomPlugin.ID, true);
```

If you need to read the plugin options, there is the specific factory, [ZoomOptionsFactory](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/zoom/ZoomOptionsFactory.html) as static reference inside the [ZoomPlugin](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/zoom/ZoomPlugin.html) entry point which can be used to retrieve the options from chart as following:

```java
// --------------------------------------
// reads the options from chart
// --------------------------------------
ZoomOptions options;

if (chart.getOptions().getPlugins().hasOptions(ZoomPlugin.ID)){
   // --------------------------------------
   // retrieve the plugin options by plugin ID
   // --------------------------------------
   options = chart.getOptions().getPlugins().getOptions(ZoomPlugin.ID, ZoomPlugin.FACTORY);
   // --------------------------------------
   // or retrieve the plugin options without plugin ID
   // --------------------------------------
   options = chart.getOptions().getPlugins().getOptions(ZoomPlugin.FACTORY);
}
```

## Configuration

The plugin options can be changed at 2 different levels and are evaluated with the following priority:

  * per chart by `chart.getOptions().getPlugins().setOptions` method
  * per chart type by `Defaults.get().getOptions([chartType]).getPlugins().setOptions` method
  * or globally by `Defaults.get().getGlobal().getPlugins().setOptions` method
  
The configuration class [ZoomOptions](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/zoom/ZoomOptions.html) contains all properties needed to configure the plugin.

```java
// --------------------------------------
// creating object and setting some properties
// --------------------------------------
ZoomOptions options = new ZoomOptions();
options.getPan().setEnabled(true);
options.getPan().setMode(InteractionAxis.XY);
options.getZoom().setEnabled(true);
options.getZoom().setMode(InteractionAxis.XY);
```

## PAN element

The panning refers to the horizontal or vertical scrolling of a chart wider than the display.

Every options has got a inner element to set **Pan** options. 

```java
options.getPan().setEnabled(true);
options.getPan().setMode(InteractionAxis.XY);
```

The complete options are described by following table:

| Name | Type |  Default
| ---- | ---- | ----
| enabled | boolean | `false`
| mode | [InteractionAxis](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/enums/InteractionAxis.html) | InteractionAxis.XY
| rangeMin | [Range](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/zoom/Range.html) | `null`
| rangeMax | [Range](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/zoom/Range.html) | `null`
| speed | double | 20
| threshold | double | 10

### onProgress Pan callback

The pan element can catch events during panning which can be consume by [callback](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/zoom/callbacks/ProgressCallback.html), as following:

```java
ZoomOptions options = new ZoomOptions();
options.getPan().setProgressCallback(new ProgressCallback() {
			
	@Override
	public void onProgress(IsChart chart, AbstractConfigurationItem item) {
		// my logic 
	}
});
```

The callback is receiving the chart instance and [Pan](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/zoom/Pan.html) instance.

### onComplete Pan callback

The pan element can catch event when panning is completed which can be consume by [callback](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/zoom/callbacks/CompleteCallback.html), as following:

```java
ZoomOptions options = new ZoomOptions();
options.getPan().setCompleteCallback(new CompleteCallback() {
			
	@Override
	public void onComplete(IsChart chart, AbstractConfigurationItem item) {
		// my logic 
	}
});
```

The callback is receiving the chart instance and [Pan](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/zoom/Pan.html) instance.

## ZOOM element

The zooming refers to a way to maintain focus when the chart size changes.

Every options has got a inner element to set **Zoom** options. 

```java
options.getZoom().setEnabled(true);
options.getZoom().setMode(InteractionAxis.XY);
```

The complete options are described by following table:

| Name | Type |  Default
| ---- | ---- | ----
| enabled | boolean | `false`
| drag | boolean - [Drag](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/zoom/Drag.html) | `false`
| mode | [InteractionAxis](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/enums/InteractionAxis.html) | InteractionAxis.XY
| rangeMin | [Range](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/zoom/Range.html) | `null`
| rangeMax | [Range](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/zoom/Range.html) | `null`
| speed | double | 0.1
| sensitivity | double | 3

### Dragging

The Drag-to-zoom effect can be customized.

The [Drag](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/zoom/Drag.html) object provides the methods to customized the area to zoom.

A drag object must be created by the [ZoomPlugin](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/zoom/ZoomPlugin.html), as following:

```java
// --------------------------------------
// creates a drag object with global options as default
// --------------------------------------
Drag dragWithGlobalDef = ZoomPlugin.createDrag();
dragWithGlobalDef.setAnimationDuration(1000);

// --------------------------------------
// creates a drag object with chart options as default
// --------------------------------------
Drag drag = ZoomPlugin.createDrag(chart);
drag.setAnimationDuration(1000);
```

The complete options are described by following table:

| Name | Type |  Default
| ---- | ---- | ----
| backgroundColor | String - [IsColor](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/colors/IsColor.html) | `rgba(225,225,225,0.3)` 
| borderColor | String - [IsColor](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/colors/IsColor.html) | `rgb(225,225,225)`
| borderWidth | int | 0
| animation | int | 0

### onProgress Zoom callback

The zoom element can catch events during zooming which can be consume by [callback](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/zoom/callbacks/ProgressCallback.html), as following:

```java
ZoomOptions options = new ZoomOptions();
options.getZoom().setProgressCallback(new ProgressCallback() {
			
	@Override
	public void onProgress(IsChart chart, AbstractConfigurationItem item) {
		// my logic 
	}
});
```

The callback is receiving the chart instance and [Zoom](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/zoom/Zoom.html) instance.

### onComplete Zoom callback

The zoom element can catch event when zooming is completed which can be consume by [callback](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/zoom/callbacks/CompleteCallback.html), as following:

```java
ZoomOptions options = new ZoomOptions();
options.getZoom().setCompleteCallback(new CompleteCallback() {
			
	@Override
	public void onComplete(IsChart chart, AbstractConfigurationItem item) {
		// my logic 
	}
});
```

The callback is receiving the chart instance and [Zoom](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/zoom/Zoom.html) instance.

## Range

Both for pan and zoom element, you can set the minimum and maximum range of values to limit the action.

The [Range](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/zoom/Range.html) object provides the methods to set `X` and `Y`.

The types of values depends on scale type used by chart, therefore there are teh methods to set:

```java
ZoomOptions options = new ZoomOptions();
// --------------------------------------
// as double for linear and logarithmic cartesian and radial linear scales
// --------------------------------------
options.getZoom().getRange().setX(10D);

// --------------------------------------
// as String for category cartesian scale
// --------------------------------------
options.getZoom().getRange().setX("Myvalue");

// --------------------------------------
// as Date for time cartesian scale
// --------------------------------------
options.getZoom().getRange().setX(new Date());
```

## Resetting zooming

You can programmatically reset the zoom to the default state by [ZoomPlugin](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/zoom/ZoomPlugin.html), as following:

```java
// --------------------------------------
// resets zoom on chart instance
// --------------------------------------
ZoomPlugin.resetZoom(chart);
```
