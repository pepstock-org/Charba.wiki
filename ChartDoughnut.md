# Doughnut chart

A doughnut charts are divided into segments, the arc of each segment shows the proportional value of each piece of data.

They are excellent at showing the relational proportions between data.

[[images/doughnut.png|align=center]]

## Dataset

The doughnut chart allows a number of properties to be specified for each [doughnut dataset](https://github.com/pepstock-org/Charba/blob/1.2/src/org/pepstock/charba/client/data/DoughnutDataset.java). These are used to set display properties for a specific dataset. For example, the colour of a the dataset's arc are generally set this way.

The following are the attributes that you can set:

| Name | Type | Description
| ---- | ---- | -----------
| backgroundColor | String[] | The fill color of the arcs in the dataset.
| borderColor | String[] | The border color of the arcs in the dataset. 
| borderWidth | int[] | The border width of the arcs in the dataset.
| hoverBackgroundColor | String[] | The fill colour of the arcs when hovered. 
| hoverBorderColor | String[] | The stroke colour of the arcs when hovered.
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
