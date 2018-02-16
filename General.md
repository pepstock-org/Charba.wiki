
These sections describe general configuration options that can apply elsewhere in the documentation.

* **Responsive** defines responsive chart options that apply to all charts.
* **Interactions** defines options that reflect how hovering chart elements works.
* **Events** defines options that reflect how chart events works.
* **Modes** defines options that reflect how to interact with chart via hover or tooltips.
* **Options** scriptable and indexable options syntax.
* **Colors** defines acceptable color values.
* **Font** defines various font options.

# Responsive

When it comes to change the chart size based on the window size, a major limitation is that the chart canvas *render* size can **not** be expressed with relative values, contrary to the *display* size. 
Furthermore, these sizes are independent from each other and thus the canvas *render* size does not adjust automatically based on the *display* size, making the rendering inaccurate.

The following examples **do not work**:

```java

	// invalid values, the canvas of chart doesn't resize
	chart.setWidth("80vh");
	chart.setHeight("80vh");

```

Leveraging on [Chart.JS](http://www.chartjs.org/) capabilities, **Charba** provides a [few options](#configuration-options) to enable responsiveness and control the resize behavior of charts by detecting when the canvas *display* size changes and update the *render* size accordingly.

## Configuration Options

To set the options, you can the **set** methods of options, both at chart and global level, as following:

```java

	// chart
	chart.getOptions().setResponsive(true);
	// global
	Defaults.getGlobal().setResponsive(false);

``` 

Table with options:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| maintainAspectRatio | boolean | true | Maintain the original canvas aspect ratio (width / height) when resizing.
| responsive | boolean |  true | Resizes the chart canvas when its container does.
| responsiveAnimationDuration | int | 0 | Duration in milliseconds it takes to animate to new size after a resize event.

## OnResize event

The resize event is throw when the chart has been resized. To catch the event and mange it, you can add a [ChartResizeEventHandler]() instance to the chart options, as following:

```java

	chart.addHandler(new ChartResizeEventHandler() {

			/**
			 * Invoked when the chart has been resized.
			 * 
			 * @param event chart resize event
			 */
			@Overrise 
			public void onResize(ChartResizeEvent event){
				// logic
			}
			
		}, ChartResizeEvent.TYPE);

``` 

# Interactions

# Events

# Modes

# Options

# Colors

# Fonts
