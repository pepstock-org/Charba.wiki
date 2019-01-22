# Line chart

A line chart is a way of plotting data points on a line. Often, it is used to show trend data, or the comparison of two data sets.

[[images/line.png|align=center]]

## Dataset

The line chart allows a number of properties to be specified for each [line dataset](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/data/LineDataset.java). These are used to set display properties for a specific dataset. For example, the colour of a line is generally set this way.

The following are the attributes that you can set:

| Name | Type | Description
| ---- | ---- | -----------
| backgroundColor | String | The fill color under the line.
| borderCapStyle | CapStyle | Cap style of the line. See [MDN](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/lineCap)
| borderColor | String | The color of the line.
| borderDash | int[] | Length and spacing of dashes. See [MDN](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/setLineDash)
| borderDashOffset | int | Offset for line dashes. See [MDN](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/lineDashOffset)
| borderJoinStyle | JoinStyle | Line joint style. See [MDN](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/lineJoin) 
| borderWidth | int | The width of the line in pixels.
| cubicInterpolationMode | String | Algorithm used to interpolate a smooth curve from the discrete data points.
| fill | Fill | How to fill the area under the line. 
| label | String | The label for the dataset which appears in the legend and tooltips. 
| lineTension | double | Bezier curve tension of the line. Set to 0 to draw straightlines. This option is ignored if monotone cubic interpolation is used.
| pointBackgroundColor | String[] | The fill color for points.
| pointBorderColor | String[] |  The border color for points.
| pointBorderWidth | int[] | The width of the point border in pixels.
| pointHitRadius | double[] | The pixel size of the non-displayed point that reacts to mouse events.
| pointHoverBackgroundColor | String[] | Point background color when hovered.
| pointHoverBorderColor | String[] | Point border color when hovered.
| pointHoverBorderWidth | int[] | Border width of point when hovered. 
| pointHoverRadius | double[] | The radius of the point when hovered.
| pointRadius | double[] | The radius of the point shape. If set to 0, the point is not rendered.
| pointStyle | PointStyle[] | Style of the point.  
| pointRotation | double[] | the rotation of the point in degrees.
| showLines | boolean | If false, the line is not drawn for this dataset. 
| spanGaps | boolean | If true, lines will be drawn between points with no or null data. If false, points with `NaN` data will create a break in the line
| steppedLine | SteppedLine | If the line is shown as a stepped line.
| xAxisID | String | The ID of the x axis to plot this dataset on. If not specified, this defaults to the ID of the first found x axis
| yAxisID | String | The ID of the y axis to plot this dataset on. If not specified, this defaults to the ID of the first found y axis.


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

This alternate is used for sparse datasets, such as those in scatter or timeseries charts. Each data point is specified using an object containing x and y properties.

## Options

The line chart defines the following configuration options. These options are merged with the global chart configuration options to form the options passed to the chart.

To set the options at chart level, you can get a typed object accordingly with the chart type.

```java
LineChart chart = new LineChart();
LineOptions options = chart.getOptions();
```

The following are the attributes that you can set:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| showLines | boolean | true | If false, the lines between points are not drawn. 
| spanGaps | boolean | false | If false, NaN data causes a break in the line.

