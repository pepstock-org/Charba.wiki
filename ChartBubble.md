# Bubble chart

(quoted from [Bubble chart](https://en.wikipedia.org/wiki/Bubble_chart) definition in Wikipedia)

A bubble chart is a type of chart that displays three dimensions of data. Each entity with its triplet (x, y, r) of associated data is plotted as a disk that expresses two of the vi values through the disk's xy location and the third through its size.

Bubble charts can be considered a variation of the scatter plot, in which the data points are replaced with bubbles.

A bubble chart is used to display three dimensions of data at the same time. The location of the bubble is determined by the first two dimensions and the corresponding horizontal and vertical axes. The third dimension is represented by the size of the individual bubbles

[[images/bubble.png|align=center]]

## Dataset

The bubble chart allows a number of properties to be specified for each [bubble dataset](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/data/BubbleDataset.java). These are used to set display properties for a specific dataset. For example, the color of the bubbles is generally set this way.

The following are the attributes that you can set:

| Name | Type | Description
| ---- | ---- | -----------
| backgroundColor | String[] - [IsColor](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/IsColor.java)[] - [Pattern](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Pattern.java)[] - [Gradient](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Gradient.java)[] | bubble background color 
| borderColor | String[] - [IsColor](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/IsColor.java)[] - [Gradient](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Gradient.java)[] | bubble border color 
| borderWidth | int[] | bubble border width (in pixels)
| hidden | boolean | if the dataset will appear or not.
| hitRadius | double[] | bubble additional radius for hit detection (in pixels)
| hoverBackgroundColor | String[] - [IsColor](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/IsColor.java)[] - [Pattern](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Pattern.java)[] - [Gradient](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Gradient.java)[] | bubble background color when hovered
| hoverBorderColor | String[] - [IsColor](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/IsColor.java)[] - [Gradient](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Gradient.java)[] | bubble border color hovered
| hoverBorderWidth | int[] | bubble border width when hovered (in pixels) 
| hoverRadius | double[] | bubble additional radius when hovered (in pixels)
| label | String | The label for the dataset which appears in the legend and tooltips.  
| pointStyle | PointStyle[] | bubble shape style
| radius | double[] | bubble radius (in pixels) 
| rotation | double[] |the rotation of the point in degrees.

Every chart has got a method to create a typed dataset accordingly with the chart type. The dataset can be also created instantiating the constructor.

```java
BubbleChart chart = new BubbleChart();
BubbleDataset dataset = chart.newDataset();
...
...
BubbleDataset datasetNew = new BubbleDataset();
...
chart.getData().setDatasets(dataset, datasetNew);
```

## Data structure

Bubble chart datasets need to contain a data array of points, each points represented by an object containing the following properties:

```java
...
DataPoint dp1 = new DataPoint();
dp1.setX(10);
dp1.setY(20);
// Bubble radius in pixels (not scaled).
dp1.setR(1);

dataset.setDataPoint(dp1);
...
```

**Important**: the radius property is not scaled by the chart, it is the raw radius in pixels of the bubble that is drawn.

## Options

The bubble chart defines the following configuration options. These options are merged with the global chart configuration options to form the options passed to the chart.

To set the options at chart level, you can get a typed object accordingly with the chart type.

```java
BubbleChart chart = new BubbleChart();
BubbleOptions options = chart.getOptions();
```
