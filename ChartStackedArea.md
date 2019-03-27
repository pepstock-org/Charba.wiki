# Stacked Area chart

A stacked area chart is a way of plotting data points on a line. Often, it is used to show trend data, or the comparison of two data sets.

[[images/area.png|align=center]]

## Dataset

The stacked area chart allows a number of properties to be specified for each [stacked area dataset](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/data/StackedAreaDataset.html). These are used to set display properties for a specific dataset. For example, the color of a line is generally set this way.

The following are the attributes that you can set:

| Name | Type | Callback | Description
| ---- | ---- | -------- | -----------
| backgroundColor | String - [IsColor](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/IsColor.html) - [Pattern](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/Pattern.html) - [Gradient](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/Gradient.html) | - | The fill color/pattern under the line.
| borderCapStyle | [CapStyle](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/enums/CapStyle.html) | - | Cap style of the line. See [MDN](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/lineCap)
| borderColor | String - [IsColor](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/IsColor.html) - [Gradient](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/Gradient.html) | - | The color of the line.
| borderDash | int[] | - | Length and spacing of dashes. See [MDN](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/setLineDash)
| borderDashOffset | int | - | Offset for line dashes. See [MDN](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/lineDashOffset)
| borderJoinStyle | [JoinStyle](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/enums/JoinStyle.html) | - | Line joint style. See [MDN](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/lineJoin) 
| borderWidth | int | - | The width of the line in pixels.
| cubicInterpolationMode | [CubicInterpolationMode](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/enums/CubicInterpolationMode.html) | - | Algorithm used to interpolate a smooth curve from the discrete data points.
| fill |  String - int - boolean - [IsFill](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/enums/IsFill.html) | - | How to fill the area under the line. See [Filling modes](Colors#filling-modes)
| hidden | boolean | - | if the dataset will appear or not.
| label | String | - | The label for the dataset which appears in the legend and tooltips. 
| lineTension | double | - | Bezier curve tension of the line. Set to 0 to draw straightlines. This option is ignored if monotone cubic interpolation is used.
| pointBackgroundColor | String[] - [IsColor](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/IsColor.html)[] - [Gradient](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/Gradient.html)[] | Yes | The fill color for points.
| pointBorderColor | String[] - [IsColor](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/IsColor.html)[] - [Gradient](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/Gradient.html)[] | Yes | The border color for points.
| pointBorderWidth | int[] | Yes | The width of the point border in pixels.
| pointHitRadius | double[] | Yes | The pixel size of the non-displayed point that reacts to mouse events.
| pointHoverBackgroundColor | String[] - [IsColor](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/IsColor.html)[] - [Gradient](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/Gradient.html)[] | Yes | Point background color when hovered.
| pointHoverBorderColor | String[] - [IsColor](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/IsColor.html)[] - [Gradient](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/Gradient.html)[] | Yes | Point border color when hovered.
| pointHoverBorderWidth | int[] | Yes | Border width of point when hovered. 
| pointHoverRadius | double[] | Yes | The radius of the point when hovered.
| pointRadius | double[] | Yes | The radius of the point shape. If set to 0, the point is not rendered.
| pointStyle | [PointStyle](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/enums/PointStyle.html)[] | Yes | Style of the point.  
| pointRotation | double[] | Yes | the rotation of the point in degrees.
| showLine | boolean | - | If `false`, the line is not drawn for this dataset. 
| spanGaps | boolean | - | If `true`, lines will be drawn between points with no or null data. If `false`, points with `NaN` data will create a break in the line
| steppedLine | [SteppedLine](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/enums/SteppedLine.html) | - | If the line is shown as a stepped line.
| type | [Type](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/enums/Type.html) | - | The type of dataset based on type of chart.
| xAxisID | String | - | The ID of the x axis to plot this dataset on. If not specified, this defaults to the ID of the first found x axis. See [Scales](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/options/Scales.html#DEFAULT_X_AXIS_ID) object.
| yAxisID | String | - | The ID of the y axis to plot this dataset on. If not specified, this defaults to the ID of the first found y axis. See [Scales](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/options/Scales.html#DEFAULT_Y_AXIS_ID) object.

Every chart has got a method to create a typed dataset accordingly with the chart type. The dataset can be also created instantiating the constructor.

```java
StackedAreaChart chart = new StackedAreaChart();
StackedAreaDataset dataset = chart.newDataset();
...
...
StackedAreaDataset datasetNew = new StackedAreaDataset();
...
chart.getData().setDatasets(dataset, datasetNew);
```


## Data structure

The data of a dataset for a stacked area chart can be passed in two formats.

```java
...
dataset.setData(1,2,3,4,6);
...
List<Double> list = new LinkedList<>();
list.add(1);
list.add(2);
list.add(3);
....
dataset.setData(list);
```

When the data is an array or list of doubles, the x axis is generally a category. The points are placed onto the axis using their position in the array. When a stacked area chart is created with a category axis, the labels property of the data object must be specified.

```java
...
DataPoint dp1 = new DataPoint();
dp1.setX(10);
dp1.setY(20);
   
DataPoint dp2 = new DataPoint();
dp2.setX(30);
dp2.setY(40);
   
dataset.setDataPoint(dp1, dp2);
...
```

## Options

The stacked area chart defines the following configuration options. These options are merged with the global chart configuration options to form the options passed to the chart.

To set the options at chart level, you can get a typed object accordingly with the chart type.

```java
StackedAreaChart chart = new StackedAreaChart();
StackedAreaOptions options = chart.getOptions();
```

The following are the attributes that you can set, on top of [common options](General) and [common elements](Configuration) for all charts:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| showLines | boolean | `true` | If `false`, the lines between points are not drawn. 
| spanGaps | boolean | `false` | If `false`, NaN data causes a break in the line.

## Scriptable options for dataset

Scriptable options at dataset level also accept a callback which is called for each of the underlying data values. See more details in [charts definition](Charts#callbacks-on-datasets-options) session. 

```java
StackedAreaChart chart = new StackedAreaChart();
StackedAreaDataset dataset = chart.newDataset();

dataset.setPointBackgroundColor(new BackgroundColorCallback<IsColor>() {

   @Override
   public IsColor invoke(AbstractChart<?, ?> chart, ScriptableContext context) {
      // logic
      return color;
   }
});
dataset.setPointBorderColor(new BorderColorCallback<IsColor>() {

   @Override
   public IsColor invoke(AbstractChart<?, ?> chart, ScriptableContext context) {
      // logic
      return color;
   }
});

dataset.setPointBorderWidth(new BorderWidthCallback() {
			
	@Override
	public Integer invoke(AbstractChart<?, ?> chart, ScriptableContext context) {
		// logic
		return borderWidth;
	}
});

// -------------
// HOVER
// -------------
dataset.setPointHoverBackgroundColor(new BackgroundColorCallback<IsColor>() {

   @Override
   public IsColor invoke(AbstractChart<?, ?> chart, ScriptableContext context) {
      // logic
      return color;
   }
});
dataset.setPointHoverBorderColor(new BorderColorCallback<IsColor>() {

   @Override
   public IsColor invoke(AbstractChart<?, ?> chart, ScriptableContext context) {
      // logic
      return color;
   }
});

dataset.setPointHoverBorderWidth(new BorderWidthCallback() {
			
	@Override
	public Integer invoke(AbstractChart<?, ?> chart, ScriptableContext context) {
		// logic
		return borderWidth;
	}
});

// -------------
// RADIUS
// -------------
dataset.setPointRadius(new RadiusCallback() {

	@Override
	public Double invoke(AbstractChart<?, ?> chart, ScriptableContext context) {
		// logic
		return radius;
	}
});
dataset.setPointHoverRadius(new RadiusCallback() {

	@Override
	public Double invoke(AbstractChart<?, ?> chart, ScriptableContext context) {
		// logic
		return radius;
	}
});
dataset.setPointHitRadius(new RadiusCallback() {

	@Override
	public Double invoke(AbstractChart<?, ?> chart, ScriptableContext context) {
		// logic
		return radius;
	}
});
// -------------
// Others
// -------------
dataset.setPointRotation(new RotationCallback() {

	@Override
	public Double invoke(AbstractChart<?, ?> chart, ScriptableContext context) {
		// logic
		return rotation;
	}
});
dataset.setPointStyle(new PointStyleCallback<PointStyle>() {

	@Override
	public PointStyle invoke(AbstractChart<?, ?> chart, ScriptableContext context) {
		// logic
		return pointStyle;
	}
});
```

The backgroundColor properties can be set (by callbacks) also to a [pattern](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/Pattern.html), [gradient](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/Gradient.html), [CanvasPattern](http://www.gwtproject.org/javadoc/latest/com/google/gwt/canvas/dom/client/CanvasPattern.html) or [CanvasGradient](http://www.gwtproject.org/javadoc/latest/com/google/gwt/canvas/dom/client/CanvasGradient.html).

The borderColor properties can be set (by callbacks) also to a [gradient](http://www.pepstock.org/Charba/2.3/org/pepstock/charba/client/colors/Gradient.html) or [CanvasGradient](http://www.gwtproject.org/javadoc/latest/com/google/gwt/canvas/dom/client/CanvasGradient.html).
