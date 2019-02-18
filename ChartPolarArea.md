# PolarArea chart

(quoted from [Polar area chart](https://en.wikipedia.org/wiki/Pie_chart#Polar_area_diagram) definition in Wikipedia)

The polar area chart is similar to a usual pie chart, except sectors have equal angles and differ rather in how far each sector extends from the center of the circle. The polar area chart is used to plot cyclic phenomena.

Polar area charts are similar to pie charts, but each segment has the same angle - the radius of the segment differs depending on the value.

This type of chart is often useful when we want to show a comparison data similar to a pie chart, but also show a scale of values for context.

[[images/polar.png|align=center]]

## Dataset

The polar area chart allows a number of properties to be specified for each [polar area dataset](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/data/PolarAreaDataset.java). These are used to set display properties for a specific dataset. 

The following are the attributes that you can set:

| Name | Type | Description
| ---- | ---- | -----------
| backgroundColor | String[] - [IsColor](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/IsColor.java)[] - [Pattern](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Pattern.java)[] - [Gradient](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Gradient.java)[] | The fill color/pattern of the arcs in the dataset.
| borderColor | String[] - [IsColor](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/IsColor.java)[] - [Gradient](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Gradient.java)[] | The border color of the arcs in the dataset. 
| borderWidth | int[] | The border width of the arcs in the dataset.
| hidden | boolean | if the dataset will appear or not.
| hoverBackgroundColor | String[] - [IsColor](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/IsColor.java)[] - [Pattern](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Pattern.java)[] - [Gradient](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Gradient.java)[] | The fill color/pattern of the arcs when hovered. 
| hoverBorderColor | String[] - [IsColor](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/IsColor.java)[] - [Gradient](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Gradient.java)[] | The stroke color of the arcs when hovered.
| hoverBorderWidth | int[] | The stroke width of the arcs when hovered.
| label | String | The label for the dataset which appears in the legend and tooltips. 

Every chart has got a method to create a typed dataset accordingly with the chart type. The dataset can be also created instantiating the constructor.

```java
   PolarAreaChart chart = new PolarAreaChart();
   PolarAreaDataset dataset = chart.newDataset();
   ...
   ...
   PolarAreaDataset datasetNew = new PolarAreaDataset();
   ...
   chart.getData().setDatasets(dataset, datasetNew);
```


## Data structure

The data of a dataset for a polar area chart is specified as a an array of numbers. Each point in the data array corresponds to the label at the same index on the x axis.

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

For a polar area chart, to provide context of what each point means, we include an array of strings that show around each point in the chart.

```java
   ...
   chart.getData().setLabels("label1", "label2");
   ...
```

## Options

The polar area chart defines the following configuration options. These options are merged with the global chart configuration options to form the options passed to the chart.

To set the options at chart level, you can get a typed object accordingly with the chart type.

```java
PolarAreaChart chart = new PolarAreaChart();
PolarAreaOptions options = chart.getOptions();
```
