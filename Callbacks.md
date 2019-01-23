**Charba** provides some callbacks or events out-of-the-box implementation, developed for common purposes.

## AtLeastOneDatasetHandler event implement

**Charba** provides common implementation for legend click event handler to enable the control about how many datasets are hidden, in order to have at least 1 dataset visible and avoid to have an empty chart.

The class is named [AtLeastOneDatasetHandler](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/impl/callbacks/AtLeastOneDatasetHandler.java) into package `org.pepstock.charba.client.impl.callbacks`.

To set the event handler, you can set to the chart, as following:

```java

chart.addHandler(new AtLeastOneDatasetHandler(), LegendClickEvent.TYPE);

```

## NoSelectedDatasetTicksCallback callback implementation

**Charba** provides common implementation for tick callback to format the number of ticks in case of all datasets are hidden, to avoid the annoying standard format of double.

The class is named [NoSelectedDatasetTicksCallback](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/impl/callbacks/NoSelectedDatasetTicksCallback.java) into package `org.pepstock.charba.client.impl.callbacks`.

To set the callback, you can set an instance to the axis options, as following:

```java

axis.getTicks().setCallback(new NoSelectedDatasetTicksCallback());

```
