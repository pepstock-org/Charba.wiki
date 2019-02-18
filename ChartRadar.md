# Radar chart

(quoted from [Radar chart](https://en.wikipedia.org/wiki/Radar_chart) definition in Wikipedia)

A radar chart is a graphical method of displaying multivariate data in the form of a two-dimensional chart of three or more quantitative variables represented on axes starting from the same point. The relative position and angle of the axes is typically uninformative. It is equivalent to a parallel coordinates plot, with the axes arranged radially. 

They are often useful for comparing the points of two or more different data sets.

[[images/radar.png|align=center]]

## Dataset

The radar chart allows a number of properties to be specified for each [radar dataset](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/data/RadarDataset.java). These are used to set display properties for a specific dataset. For example, the color of a line is generally set this way.

The following are the attributes that you can set:

| Name | Type | Description
| ---- | ---- | -----------
| backgroundColor | String - [IsColor](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/IsColor.java) - [Pattern](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Pattern.java) - [Gradient](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Gradient.java)| The fill color under the line.
| borderCapStyle | [CapStyle](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/enums/CapStyle.java) | Cap style of the line. See [MDN](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/lineCap)
| borderColor | String - [IsColor](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/IsColor.java) - [Gradient](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Gradient.java)| The color of the line.
| borderDash | int[] | Length and spacing of dashes. See [MDN](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/setLineDash)
| borderDashOffset | int | Offset for line dashes. See [MDN](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/lineDashOffset)
| borderJoinStyle | [JoinStyle](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/enums/JoinStyle.java) | Line joint style. See [MDN](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/lineJoin) 
| borderWidth | int | The width of the line in pixels.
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
| type | [Type](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/enums/Type.java) | The type of dataset based on type of chart.

Every chart has got a method to create a typed dataset accordingly with the chart type. The dataset can be also created instantiating the constructor.

```java
   RadarChart chart = new RadarChart();
   RadarDataset dataset = chart.newDataset();
   ...
   ...
   RadarDataset datasetNew = new RadarDataset();
   ...
   chart.getData().setDatasets(dataset, datasetNew);
```


## Data structure

The data of a dataset for a radar chart is specified as a an array of numbers. Each point in the data array corresponds to the label at the same index on the x axis.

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

For a radar chart, to provide context of what each point means, we include an array of strings that show around each point in the chart.

```java
   ...
   chart.getData().setLabels("label1", "label2");
   ...
```

## Options

The radar chart defines the following configuration options. These options are merged with the global chart configuration options to form the options passed to the chart.

To set the options at chart level, you can get a typed object accordingly with the chart type.

```java
RadarChart chart = new RadarChart();
RadarOptions options = chart.getOptions();
```
