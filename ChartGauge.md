# Gauge chart (under-review)

A GAUGE chart is **Charba** extension of [Chart.JS](http://www.chartjs.org/) doughnut chart, by a [controller](Controllers) implementation.

A gauge charts are divided into segments, the arc of each segment shows the proportional value of data.

[[images/gauge.png|align=center]]

This chart doesn't allow any legend, hover, layout and tooltips components.

All elements for meter chart are in [org.pepstock.charba.client.impl.charts](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/impl/charts/) package.

## Dataset

The gauge chart allows a number of properties to be specified for the [gauge dataset](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/impl/charts/GaugeDataset.java). 

A gauge chart can have ONLY 1 dataset.

The following are the attributes that you can set:

| Name | Type | Description
| ---- | ---- | -----------
| backgroundColor | String[] - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java)[] | The fill color of the arcs in the dataset. 
| percentageThreshold | boolean | if true, use the percentage as threshold instead of the value. 
| thresholds | [org.pepstock.charba.client.impl.charts.Threshold](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/impl/charts/Threshold.java)[] | the thresholds to apply to the gauge 

Every chart has got a method to create a typed dataset accordingly with the chart type. The dataset can be also created instantiating the constructor, passing the maximum value of chart.

The default value of maximum value is **100**.

```java
int maxValue = 200;
GaugeChart chart = new GaugeChart();
GaugeDataset dataset = chart.newDataset(maxValue);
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
GaugeChart chart = new GaugeChart();
MeterOptions options = chart.getOptions();
```

The following are the attributes that you can set:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| animatedDisplay | boolean | false | if the display will be shown based on the animation of chart.
| cutoutPercentage | double | 90 | ALWAYS 90. 
| display | [org.pepstock.charba.client.impl.charts.MeterDisplay]((https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/impl/charts/MeterDisplay.java)) | MeterDisplay.value | Determines which information must be displayed into meter chart.
| displayFontColor | [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | rgba(128, 128, 128) | Color of font color 
| fontFamily | String | "'Helvetica Neue', 'Helvetica', 'Arial', sans-serif" | font family of label 
| fontStyle | [org.pepstock.charba.client.enums.FontStyle](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/enums/FontStyle.java)  | FontStyle.normal |  font style of label
| format | String | ##0 |  format to apply to the value.
