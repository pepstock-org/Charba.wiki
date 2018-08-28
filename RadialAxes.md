# Radial Axes

Radial axes are used specifically for the radar and polar area chart types. These axes overlay the chart area, rather than being positioned on one of the edges. 

Radial axes could be only 

 * **linear**, is use to chart numerical data. As the name suggests, linear interpolation is used to determine where a value lies in relation the center of the axis.
 
The axis has configuration properties for ticks, angle lines (line that appear in a radar chart outward from the center), pointLabels (labels around the edge in a radar chart):

## Angle Line Options

The following options are used to configure angled lines that radiate from the center of the chart to the point labels. They can be found in the angleLines sub options object. Note that these options only apply if `display` is true.

The [RadialAngleLines](https://github.com/pepstock-org/Charba/blob/1.5/src/org/pepstock/charba/client/options/scales/RadialAngleLines.java) provides all **set** and **get** methods to manage the configuration, as following:

```java

RadialAxis axis = new RadialAxis(chart);
axis.getAngleLines().setLineWidth(2);
chart.getOptions().setAxis(axis);

```

Table with options:

| Name | Type | Default | Description
| -----| ---- | --------| -----------
| display | boolean | true | if true, angle lines are shown
| color | String | rgba(0,0,0,0.1) | Color of angled lines
| lineWidth | int | 1 | Width of angled lines

## Point Labels Options

The following options are used to configure the point labels that are shown on the perimeter of the scale. They can be found in the pointLabels sub options object. Note that these options only apply if `display` is true.

The [RadialPointLabels](https://github.com/pepstock-org/Charba/blob/1.5/src/org/pepstock/charba/client/options/scales/RadialPointLabels.java) provides all **set** and **get** methods to manage the configuration, as following:

```java

RadialAxis axis = new RadialAxis(chart);
axis.getPointLabels().setFontSize(16);
chart.getOptions().setAxis(axis);

```

Table with options:

| Name | Type | Default | Description
| -----| ---- | --------| -----------
| fontColor | String | #666 | Font color for point labels.
| fontFamily | String | 'Helvetica Neue', 'Helvetica', 'Arial', sans-serif | Font family to use when rendering labels.
| fontSize | int | 10 | font size in pixels
| fontStyle | FontStyle | FontStyle.normal | Font style to use when rendering point labels.

### Point Labels Callback

Callback implementation can transform data labels to point labels. The default implementation simply returns the current string.

To set a callback, you can set a [RadialPointLabelCallback](https://github.com/pepstock-org/Charba/blob/1.5/src/org/pepstock/charba/client/callbacks/RadialPointLabelCallback.java) instance to the axis options, as following:

```java

RadialAxis axis = new RadialAxis(chart);
axis.getPointLabels().setCallBack(new RadialPointLabelCallback() {

	/**
	 * Callback function to transform data labels to point labels. The default implementation simply returns the current string.
	 * 
	 * @param chart chart instance
	 * @param item label of current label
	 * @return new label to apply to point label
	 * @see org.pepstock.charba.client.AbstractChart
	 */
	 @Override
	public String onCallback(AbstractChart<?, ?> chart, String item){
		// logic
		return item;
	}
			
});

```
