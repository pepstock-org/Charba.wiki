# Doughnut chart

(quoted from [Doughnut chart](https://en.wikipedia.org/wiki/Pie_chart#Doughnut_chart) definition in Wikipedia)

A doughnut chart is a variant of the pie chart, with a blank center allowing for additional information about the data as a whole to be included. Doughnut charts are similar to pie charts in that their aim is to illustrate proportions. This type of circular graph can support multiple statistics at once and it provides a better data intensity ratio to standard pie charts.

A doughnut charts are the same of pie charts and then divided into segments, the arc of each segment shows the proportional value of each piece of data.

They are excellent at showing the relational proportions between data.

[[images/doughnut.png|align=center]]

## Dataset

The doughnut chart allows a number of properties to be specified for each [doughnut dataset](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/data/DoughnutDataset.java). These are used to set display properties for a specific dataset. For example, the color of a the dataset's arc are generally set this way.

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
   DoughnutChart chart = new DoughnutChart();
   DoughnutDataset dataset = chart.newDataset();
   ...
   ...
   DoughnutDataset datasetNew = new DoughnutDataset();
   ...
   chart.getData().setDatasets(dataset, datasetNew);
```


## Data structure

The data of a dataset for a doughnut chart is specified as a an array of numbers. Each point in the data array corresponds to the label at the same index on the x axis.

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

For a doughnut chart, to provide context of what each point means, we include an array of strings that show around each point in the chart.

```java
   ...
   chart.getData().setLabels("label1", "label2");
   ...
```

## Options

The doughnut chart defines the following configuration options. These options are merged with the global chart configuration options to form the options passed to the chart.

To set the options at chart level, you can get a typed object accordingly with the chart type.

```java
DoughnutChart chart = new DoughnutChart();
DoughnutOptions options = chart.getOptions();
```

The following are the attributes that you can set, on top of [common options](General) and [common elements](Configuration) for all charts:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| circumference | double | 2 * Math.PI | Sweep to allow arcs to cover
| cutoutPercentage | double | 50 | The percentage of the chart that is cut out of the middle. 
| rotation | double | -0.5 * Math.PI | Starting angle to draw arcs from.

