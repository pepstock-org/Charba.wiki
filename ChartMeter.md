# Meter chart

A meter charts are divided into 2 segments, the arc of each segment shows the proportional value of data.

[[images/meter.png|align=center]]

This chart doesn't allow any legend, hover, layout and tooltips components.

## Dataset

The meter chart allows a number of properties to be specified for the [meter dataset](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/data/MeterDataset.java). A meter chart can have ONLY 1 dataset.

The following are the attributes that you can set:

| Name | Type | Description
| ---- | ---- | -----------
| backgroundColor | String[] | The fill color of the arcs in the dataset. It could accept maximum 2 values, the first one for value and the other for empty part.


Every chart has got a method to create a typed dataset accordingly with the chart type. The dataset can be also created instantiating the constructor, passing the maximum value of chart.

The default value of maximum value is **100**.

```java
int maxValue = 200;
MeterChart chart = new MeterChart();
MeterDataset dataset = chart.newDataset(maxValue);
...
chart.getData().setDatasets(dataset);
```

## Data structure

The data of a dataset for a meter chart is specified as single value. pay attention that to set the value into the dataset you must use `setValue` method. Calling `setData` method, an exception will be throw. 

```java
...
dataset.setValue(100);
...
```

## Options

The meter chart defines the following configuration options. It extends the [doughnut chart](ChartDoughnut).

To set the options at chart level, you can get a typed object accordingly with the chart type.

```java
MeterChart chart = new MeterChart();
MeterOptions options = chart.getOptions();
```

The following are the attributes that you can set:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| cutoutPercentage | double | 90 | ALWAYS 90. 
| display | MeterDisplay | MeterDisplay.value | Determines which information must be displayed into meter chart.
| displayFontColor | String | rgba(128, 128, 128) | Color of font color 
| fontFamily | String | "'Helvetica Neue', 'Helvetica', 'Arial', sans-serif" | font family of label 
| fontStyle | FontStyle | FontStyle.normal |  font style of label
| format | String | ##0 |  format to apply to the value.
