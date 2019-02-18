# Line chart

(quoted from [Line chart](https://en.wikipedia.org/wiki/Line_chart) definition in Wikipedia)

A line chart is a type of chart which displays information as a series of data or data points connected by straight line segments. It is a basic type of chart common in many fields. The measurement points are ordered (typically by their x-axis value) and joined with straight line segments. A line chart is often used to visualize a trend in data over intervals of time – a time series – thus the line is often drawn chronologically.

[[images/line.png|align=center]]

## Dataset

The line chart allows a number of properties to be specified for each [line dataset](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/data/LineDataset.java). These are used to set display properties for a specific dataset. For example, the color of a line is generally set this way.

The following are the attributes that you can set:

| Name | Type | Description
| ---- | ---- | -----------
| backgroundColor | String - [IsColor](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/IsColor.java) - [Pattern](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Pattern.java) - [Gradient](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Gradient.java) | The fill color/pattern under the line.
| borderCapStyle | [CapStyle](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/enums/CapStyle.java) | Cap style of the line. See [MDN](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/lineCap)
| borderColor | String - [IsColor](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/IsColor.java) - [Gradient](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Gradient.java) | The color of the line.
| borderDash | int[] | Length and spacing of dashes. See [MDN](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/setLineDash)
| borderDashOffset | int | Offset for line dashes. See [MDN](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/lineDashOffset)
| borderJoinStyle | [JoinStyle](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/enums/JoinStyle.java) | Line joint style. See [MDN](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/lineJoin) 
| borderWidth | int | The width of the line in pixels.
| cubicInterpolationMode | String | Algorithm used to interpolate a smooth curve from the discrete data points.
| fill | [Fill](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/enums/Fill.java) | How to fill the area under the line. 
| hidden | boolean | if the dataset will appear or not.
| label | String | The label for the dataset which appears in the legend and tooltips. 
| lineTension | double | Bezier curve tension of the line. Set to 0 to draw straightlines. This option is ignored if monotone cubic interpolation is used.
| pointBackgroundColor | String[] - [IsColor](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/IsColor.java)[] - [Gradient](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Gradient.java)[] | The fill color for points.
| pointBorderColor | String[] - [IsColor](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/IsColor.java)[] - [Gradient](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Gradient.java)[] |  The border color for points.
| pointBorderWidth | int[] | The width of the point border in pixels.
| pointHitRadius | double[] | The pixel size of the non-displayed point that reacts to mouse events.
| pointHoverBackgroundColor | String[] - [IsColor](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/IsColor.java)[] - [Gradient](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Gradient.java)[] | Point background color when hovered.
| pointHoverBorderColor | String[] - [IsColor](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/IsColor.java)[] - [Gradient](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Gradient.java)[] | Point border color when hovered.
| pointHoverBorderWidth | int[] | Border width of point when hovered. 
| pointHoverRadius | double[] | The radius of the point when hovered.
| pointRadius | double[] | The radius of the point shape. If set to 0, the point is not rendered.
| pointStyle | [PointStyle](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/enums/PointStyle.java)[] - [ImageElement](http://www.gwtproject.org/javadoc/latest/com/google/gwt/dom/client/ImageElement.html)[] - [ImageResource](http://www.gwtproject.org/javadoc/latest/com/google/gwt/resources/client/ImageResource.html)[]| Style of the point.   
| pointRotation | double[] | the rotation of the point in degrees.
| showLines | boolean | If `false`, the line is not drawn for this dataset. 
| spanGaps | boolean | If `true`, lines will be drawn between points with no or null data. If `false`, points with `NaN` data will create a break in the line
| steppedLine | [SteppedLine](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/enums/SteppedLine.java) | If the line is shown as a stepped line.
| type | [Type](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/enums/Type.java) | The type of dataset based on type of chart.
| xAxisID | String | The ID of the x axis to plot this dataset on. If not specified, this defaults to the ID of the first found x axis. See [Scales](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/options/Scales.java#L39) object.
| yAxisID | String | The ID of the y axis to plot this dataset on. If not specified, this defaults to the ID of the first found y axis. See [Scales](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/options/Scales.java#L44) object.

Every chart has got a method to create a typed dataset accordingly with the chart type. The dataset can be also created instantiating the constructor.

```java
LineChart chart = new LineChart();
LineDataset dataset = chart.newDataset();
...
...
LineDataset datasetNew = new LineDataset();
...
chart.getData().setDatasets(dataset, datasetNew);
```


## Data structure

The data of a dataset for a line chart can be passed in two formats.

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

When the data is an array or list of doubles, the x axis is generally a category. The points are placed onto the axis using their position in the array. When a line chart is created with a category axis, the labels property of the data object must be specified.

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

This alternate is used for sparse datasets, such as those in scatter or time series charts. Each data point is specified using an object containing x and y properties.

You can set data of charts as an array of strings. Each point in the data array corresponds to the label at the same index on the x axis.

```java
...
dataset.setDataString("label1", "label2");
....
```

## Options

The line chart defines the following configuration options. These options are merged with the global chart configuration options to form the options passed to the chart.

To set the options at chart level, you can get a typed object accordingly with the chart type.

```java
LineChart chart = new LineChart();
LineOptions options = chart.getOptions();
```

The following are the attributes that you can set, on top of [common options](General) and [common elements](Configuration) for all charts:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| showLines | boolean | `true` | If `false`, the lines between points are not drawn. 
| spanGaps | boolean | `false` | If `false`, NaN data causes a break in the line.

