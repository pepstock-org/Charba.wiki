**Charba** provides some callbacks or events out-of-the-box implementation, developed for common purposes.

## AtLeastOneDatasetHandler event

**Charba** provides common implementation for legend click event handler to enable the control about how many datasets are hidden, in order to have at least 1 dataset visible and avoid to have an empty chart.

The class is named [AtLeastOneDatasetHandler](http://www.pepstock.org/Charba/2.2/org/pepstock/charba/client/impl/callbacks/AtLeastOneDatasetHandler.html) into package [org.pepstock.charba.client.impl.callbacks](http://www.pepstock.org/Charba/2.2/org/pepstock/charba/client/impl/callbacks/package-summary.html).

To set the event handler, you can set to the chart, as following:

```java
chart.addHandler(new AtLeastOneDatasetHandler(), LegendClickEvent.TYPE);
```

## NoSelectedDatasetTicksCallback callback

**Charba** provides common implementation for tick callback to format the number of ticks in case of all datasets are hidden, to avoid the annoying standard format of double.

The class is named [NoSelectedDatasetTicksCallback](http://www.pepstock.org/Charba/2.2/org/pepstock/charba/client/impl/callbacks/NoSelectedDatasetTicksCallback.html) into package [org.pepstock.charba.client.impl.callbacks](http://www.pepstock.org/Charba/2.2/org/pepstock/charba/client/impl/callbacks/package-summary.html).

To set the callback, you can set an instance to the axis options, as following:

```java
axis.getTicks().setCallback(new NoSelectedDatasetTicksCallback());
```

## DataLabelsPointerHandler handler

**Charba** provides a common listener handler for [DATALABELS listener](DataLabels#listeners-element) to change the cursor type when the labels are clickable.

The class is named [DataLabelsPointerHandler](http://www.pepstock.org/Charba/2.2/org/pepstock/charba/client/impl/callbacks/DataLabelsPointerHandler.html) into package [org.pepstock.charba.client.impl.callbacks](http://www.pepstock.org/Charba/2.2/org/pepstock/charba/client/impl/callbacks/package-summary.html).

To set the callback, you can set an instance to the axis options, as following:

```java
DataLabelsPointerHandler handler = new DataLabelsPointerHandler();

DataLabelsOptions options = new DataLabelsOptions();
options.setListenersHandler(handler);
```

The handler can be customized at constructor level, setting which [cursor](http://www.gwtproject.org/javadoc/latest/com/google/gwt/dom/client/Style.Cursor.html) must be used hovering the labels, as following:

```java
// uses the Cursor.POINTER
DataLabelsPointerHandler handler = new DataLabelsPointerHandler();

// uses the Cursor.CROSSHAIR
DataLabelsPointerHandler handler = new DataLabelsPointerHandler(Cursor.CROSSHAIR);
```

## DataLabelsSelectionHandler handler

**Charba** provides a common listener handler for [DATALABELS listener](DataLabels#listeners-element) to invoke dataset selection handlers if there were defined. The handler accepts [DatasetSelectionEventHandler](http://www.pepstock.org/Charba/2.2/org/pepstock/charba/client/events/DatasetSelectionEventHandler.html) instances in order to notify which dataset has been selected clicking on the label.

The class is named [DataLabelsSelectionHandler](http://www.pepstock.org/Charba/2.2/org/pepstock/charba/client/impl/callbacks/DataLabelsSelectionHandler.html) into package [org.pepstock.charba.client.impl.callbacks](http://www.pepstock.org/Charba/2.2/org/pepstock/charba/client/impl/callbacks/package-summary.html).

To set the callback, you can set an instance to the axis options, as following:

```java
DataLabelsSelectionHandler handler = new DataLabelsSelectionHandler();

handler.addDatasetSelectionEventHandler(new DatasetSelectionEventHandler() {
	
	/**
	 * Invoked when the user clicks on the chart to select a dataset.
	 * 
	 * @param event chart dataset selection event
	 */			
	@Override
	public void onSelect(DatasetSelectionEvent event) {
		// logic
	}
});

DataLabelsOptions options = new DataLabelsOptions();
options.setListenersHandler(handler);
```

Against to the [dataset selection event handler](General#onselect-event-for-dataset-selection), at chart level, this invocation to the handler is synchronous.

The handler can be customized at constructor level, setting which [cursor](http://www.gwtproject.org/javadoc/latest/com/google/gwt/dom/client/Style.Cursor.html) must be used hovering the labels, as following:

```java
// uses the Cursor.POINTER
DataLabelsSelectionHandler handler = new DataLabelsSelectionHandler();

// uses the Cursor.CROSSHAIR
DataLabelsSelectionHandler handler = new DataLabelsSelectionHandler(Cursor.CROSSHAIR);
```

## PercentageCallback formatter 

**Charba** provides a common callback for [DATALABELS formatter](DataLabels#formatting) in order to provide the percentage of the value for each data index per dataset.

The class is named [PercentageCallback](http://www.pepstock.org/Charba/2.2/org/pepstock/charba/client/impl/callbacks/PercentageCallback.html) into package [org.pepstock.charba.client.impl.callbacks](http://www.pepstock.org/Charba/2.2/org/pepstock/charba/client/impl/callbacks/package-summary.html).

To set the callback, you can set an instance to the axis options, as following:

```java
PercentageCallback callback = new PercentageCallback();

DataLabelsOptions options = new DataLabelsOptions();
options.setFormatter(callback);
```

The handler can be customized at constructor level, setting:

   * number format, as String argument, in order to have a good format of percentage to show. Default is `##0.##%`;
   * stacked, as boolean argument, in order to calculate the percentage on the total of the dataset (`false`) or using the same data index of stacked datasets (`true`). Default is `false`. 
