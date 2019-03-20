# Pie chart

(quoted from [Pie chart](https://en.wikipedia.org/wiki/Pie_chart) definition in Wikipedia)

A pie chart is a circular statistical graphic, which is divided into slices to illustrate numerical proportion. In a pie chart, the arc length of each slice (and consequently its central angle and area), is proportional to the quantity it represents.

A pie charts are divided into segments, the arc of each segment shows the proportional value of each piece of data.

They are excellent at showing the relational proportions between data.

[[images/pie.png|align=center]]

## Dataset

The pie chart allows a number of properties to be specified for each [pie dataset](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/data/PieDataset.html). These are used to set display properties for a specific dataset. For example, the color of a the dataset's arc are generally set this way.

The following are the attributes that you can set:

| Name | Type | Callback | Description
| ---- | ---- | -------- | -----------
| backgroundColor | String[] - [IsColor](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/IsColor.html)[] - [Pattern](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/Pattern.html)[] - [Gradient](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/Gradient.html)[] | Yes | The fill color/pattern of the arcs in the dataset.
| borderColor | String[] - [IsColor](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/IsColor.html)[] - [Gradient](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/Gradient.html)[] | Yes | The border color of the arcs in the dataset. 
| borderWidth | int[] | Yes | The border width of the arcs in the dataset.
| borderAlign | [BorderAlign](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/enums/BorderAlign.html) | Yes | The borders alignment of arcs.
| hidden | boolean | - | if the dataset will appear or not.
| hoverBackgroundColor | String[] - [IsColor](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/IsColor.html)[] - [Pattern](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/Pattern.html)[] - [Gradient](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/Gradient.html)[] | Yes | The fill color/pattern of the arcs when hovered. 
| hoverBorderColor | String[] - [IsColor](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/IsColor.html)[] - [Gradient](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/Gradient.html)[] | Yes | The stroke color of the arcs when hovered.
| hoverBorderWidth | int[] | Yes | The stroke width of the arcs when hovered.
| label | String | - | The label for the dataset which appears in the legend and tooltips. 
| weight | double | - | The relative thickness of the dataset. Providing a value for weight will cause the pie or doughnut dataset to be drawn with a thickness relative to the sum of all the dataset weight values.

Every chart has got a method to create a typed dataset accordingly with the chart type. The dataset can be also created instantiating the constructor.

```java
PieChart chart = new PieChart();
PieDataset dataset = chart.newDataset();
...
...
PieDataset datasetNew = new PieDataset();
...
chart.getData().setDatasets(dataset, datasetNew);
```


## Data structure

The data of a dataset for a pie chart is specified as a an array of numbers. Each point in the data array corresponds to the label at the same index on the x axis.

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

For a pie chart, to provide context of what each point means, we include an array of strings that show around each point in the chart.

```java
...
chart.getData().setLabels("label1", "label2");
...
```

## Options

The pie chart defines the following configuration options. These options are merged with the global chart configuration options to form the options passed to the chart.

To set the options at chart level, you can get a typed object accordingly with the chart type.

```java
PieChart chart = new PieChart();
PieOptions options = chart.getOptions();
```

The following are the attributes that you can set, on top of [common options](General) and [common elements](Configuration) for all charts:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| circumference | double | 2 * Math.PI | Sweep to allow arcs to cover
| cutoutPercentage | double | 0 | The percentage of the chart that is cut out of the middle. 
| rotation | double | -0.5 * Math.PI | Starting angle to draw arcs from.

## Scriptable options for dataset

Scriptable options at dataset level also accept a callback which is called for each of the underlying data values. See more details in [charts definition](Charts#callbacks_on_datasets_options) session. 

```java
PieChart chart = new PieChart();
PieDataset dataset = chart.newDataset();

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
dataset.setBorderAlign(new BorderAlignCallback() {
			
	@Override
	public BorderSkipped invoke(AbstractChart<?, ?> chart, ScriptableContext context) {
		// logic
		return borderAlign;
	}
});
// -------------
// HOVER
// -------------
dataset.setHoverBackgroundColor(new BackgroundColorCallback<IsColor>() {

   @Override
   public IsColor invoke(AbstractChart<?, ?> chart, ScriptableContext context) {
      // logic
      return color;
   }
});
dataset.setHoverBorderColor(new BorderColorCallback<IsColor>() {

   @Override
   public IsColor invoke(AbstractChart<?, ?> chart, ScriptableContext context) {
      // logic
      return color;
   }
});
dataset.setHoverBorderWidth(new BorderWidthCallback() {
			
	@Override
	public Integer invoke(AbstractChart<?, ?> chart, ScriptableContext context) {
		// logic
		return borderWidth;
	}
});
```

The backgroundColor properties can be set (by callbacks) also to a [pattern](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/Pattern.html), [gradient](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/Gradient.html), [CanvasPattern](http://www.gwtproject.org/javadoc/latest/com/google/gwt/canvas/dom/client/CanvasPattern.html) or [CanvasGradient](http://www.gwtproject.org/javadoc/latest/com/google/gwt/canvas/dom/client/CanvasGradient.html).

The borderColor properties can be set (by callbacks) also to a [gradient](http://www.pepstock.org/Charba/2.1/org/pepstock/charba/client/colors/Gradient.html) or [CanvasGradient](http://www.gwtproject.org/javadoc/latest/com/google/gwt/canvas/dom/client/CanvasGradient.html).

