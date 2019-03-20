# Bar chart

(quoted from [Bar chart](https://en.wikipedia.org/wiki/Bar_chart) definition in Wikipedia)

A bar chart is a chart that presents categorical data with rectangular bars with heights or lengths proportional to the values that they represent. The bars can be plotted vertically or horizontally.

A bar chart shows comparisons among discrete categories. One axis of the chart shows the specific categories being compared, and the other axis represents a measured value. Some bar charts present bars clustered in groups of more than one, showing the values of more than one measured variable. 

[[images/bar.png|align=center]]

## Dataset

The bar chart allows a number of properties to be specified for each [bar dataset](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/data/BarDataset.html). These are used to set display properties for a specific dataset. For example, the color of the bars is generally set this way.

The following are the attributes that you can set:

| Name | Type | Callback | Description
| ---- | ---- | -------- | -----------
| backgroundColor | String[] - [IsColor](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/IsColor.html)[] - [Pattern](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/Pattern.html)[] - [Gradient](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/Gradient.html)[] | Yes |The fill color/pattern of the bar
| borderColor | String[] - [IsColor](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/IsColor.html)[] - [Gradient](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/Gradient.html)[] | Yes | The color of the bar border. 
| borderSkipped | [BorderSkipped](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/enums/BorderSkipped.html) | Yes | Which edge to skip drawing the border for.
| borderWidth | int[] - [BarBorderWidth](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/data/BarBorderWidth.html) | Yes | The stroke width of the bar in pixels.
| hidden | boolean | - |if the dataset will appear or not.
| hoverBackgroundColor | String[] - [IsColor](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/IsColor.html)[] - [Pattern](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/Pattern.html)[] - [Gradient](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/Gradient.html)[] | - | The fill color/pattern of the bars when hovered.
| hoverBorderColor | String[] - [IsColor](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/IsColor.html)[] - [Gradient](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/Gradient.html)[] | - | The stroke color of the bars when hovered.
| hoverBorderWidth | int[] | - | The stroke width of the bars when hovered.
| label | String | - | The label for the dataset which appears in the legend and tooltips. 
| type | [Type](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/enums/Type.html) | - | The type of dataset based on type of chart.
| xAxisID | String | - | The ID of the x axis to plot this dataset on. If not specified, this defaults to the ID of the first found x axis. See [Scales](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/options/Scales.html#DEFAULT_X_AXIS_ID) object.
| yAxisID | String | - | The ID of the y axis to plot this dataset on. If not specified, this defaults to the ID of the first found y axis. See [Scales](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/options/Scales.html#DEFAULT_Y_AXIS_ID) object.

Every chart has got a method to create a typed dataset accordingly with the chart type. The dataset can be also created instantiating the constructor.

```java
BarChart chart = new BarChart();
BarDataset dataset = chart.newDataset();
...
...
BarDataset datasetNew = new BarDataset();
...
chart.getData().setDatasets(dataset, datasetNew);
```


## Data structure

The data of a dataset for a bar chart can be passed in two formats.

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

When the data is an array or list of doubles, the x axis is generally a category. The points are placed onto the axis using their position in the array. When a bar chart is created with a category axis, the labels property of the data object must be specified.

```java
...
DataPoint dp1 = new DataPoint();
dp1.setY(10);
dp1.setT(new Date());

DataPoint dp2 = new DataPoint();
dp2.setY(30);
dp2.setT(new Date());

dataset.setDataPoint(dp1, dp2);
...
```

You can also specify the dataset as x/y coordinates when using the time series charts.

## Options

The bar chart defines the following configuration options. These options are merged with the global chart configuration options to form the options passed to the chart.

To set the options at chart level, you can get a typed object accordingly with the chart type.

```java
BarChart chart = new BarChart();
BarOptions options = chart.getOptions();
```

## Scriptable options for dataset

Scriptable options at dataset level also accept a callback which is called for each of the underlying data values. See more details in [charts definition](Charts#callbacks_on_datasets_options) session. 

```java
BarChart chart = new BarChart();
BarDataset dataset = chart.newDataset();

dataset.setBackgroundColor(new BackgroundColorCallback<IsColor>() {

   @Override
   public IsColor invoke(AbstractChart<?, ?> chart, ScriptableContext context) {
      // logic
      return color;
   }
});
dataset.setBorderColor(new BorderColorCallback<IsColor>() {

   @Override
   public IsColor invoke(AbstractChart<?, ?> chart, ScriptableContext context) {
      // logic
      return color;
   }
});

dataset.setBorderWidth(new BorderWidthCallback() {
			
	@Override
	public Integer invoke(AbstractChart<?, ?> chart, ScriptableContext context) {
		// logic
		return borderWidth;
	}
});
dataset.setBorderSkipped(new BorderSkippedCallback() {
			
	@Override
	public BorderSkipped invoke(AbstractChart<?, ?> chart, ScriptableContext context) {
		// logic
		return borderSkipped;
	}
});
```

The backgroundColor property can be set (by callbacks) also to a [pattern](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/Pattern.html), [gradient](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/Gradient.html), [CanvasPattern](http://www.gwtproject.org/javadoc/latest/com/google/gwt/canvas/dom/client/CanvasPattern.html) or [CanvasGradient](http://www.gwtproject.org/javadoc/latest/com/google/gwt/canvas/dom/client/CanvasGradient.html).

The borderColor property can be set (by callbacks) also to a [gradient](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/Gradient.html) or [CanvasGradient](http://www.gwtproject.org/javadoc/latest/com/google/gwt/canvas/dom/client/CanvasGradient.html).

