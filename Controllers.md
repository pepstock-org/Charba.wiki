# Controllers

Controllers are able to extend existing chart types or creating new onex implementing a specific interface. Leveraging on [Chart.JS](http://www.chartjs.org/) implementation, **Charba** provides the features to set a controller.

A controller must implement the [Controller](https://github.com/pepstock-org/Charba/blob/1.7/src/org/pepstock/charba/client/Controller.java) interface:

```java
public interface Controller {

	/**
	 * Controller must define a unique id in order to be configurable.<br>
	 * Returns the controller id.
	 * 
	 * @return the controller id.
	 */
	Type getType();
	
	/**
	 * Controller must define the extended chart to use.<br>
	 * If the controller does not extend any existing chart, returns <code>null</code>
	 * 
	 * @return chart type extended by controller. <code>null</code> if the controller does not extend any chart.
	 */
	ChartType getChartType();

	/**
	 * Initializes the controller.
	 * 
	 * @param jsThis context of controller 
	 * @param chart chart instance
	 * @param datasetIndex dataset index
	 */
	void initialize(Context jsThis, AbstractChart<?, ?> chart, int datasetIndex);

	/**
	 * Create elements for each piece of data in the dataset. Store elements in an array on the dataset.
	 * 
	 * @param jsThis context of controller
	 * @param chart chart instance
	 */
	void addElements(Context jsThis, AbstractChart<?, ?> chart);

	/**
	 * Create a single element for the data at the given index and reset its state.
	 * 
	 * @param jsThis context of controller
	 * @param chart chart instance
	 * @param index dataset index
	 */
	void addElementAndReset(Context jsThis, AbstractChart<?, ?> chart, int index);

	/**
	 * Draw the representation of the dataset.
	 * 
	 * @param jsThis context of controller
	 * @param chart chart instance
	 * @param ease if specified, this number represents how far to transition elements.
	 */
	void draw(Context jsThis, AbstractChart<?, ?> chart, double ease);

	/**
	 * Remove hover styling from the given element.
	 * 
	 * @param jsThis context of controller
	 * @param chart chart instance
	 * @param element element to be removed.
	 */
	void removeHoverStyle(Context jsThis, AbstractChart<?, ?> chart, StyleElement element);

	/**
	 * Add hover styling to the given element.
	 * 
	 * @param jsThis context of controller
	 * @param chart chart instance
	 * @param element element to be set.
	 */
	void setHoverStyle(Context jsThis, AbstractChart<?, ?> chart, StyleElement element);

	/**
	 * Update the elements in response to new data.
	 * 
	 * @param jsThis context of controller
	 * @param chart chart instance
	 * @param reset if true, put the elements into a reset state so they can animate to their final values
	 */
	void update(Context jsThis, AbstractChart<?, ?> chart, boolean reset);

}
```

The easy way to implement a controller is to extends the [AbstractController](https://github.com/pepstock-org/Charba/blob/1.7/src/org/pepstock/charba/client/controllers/AbstractController.java) class and implement `getType` and `getChartType` methods and then extends only the methods you want to implement.

`getType` returns the chart type that you want to create, `getChartType` is the chart type of existing one that you wnat to extend. In case you are creating a chart from scratch, `getChartType` should return null. 

A controller must be registered at global level as following:

```java

// REGISTER
try {
	Defaults.getControllers().extend(new MyController());
} catch (InvalidControllerTypeExceptio e) {
	// exception
}

```

## Controller type


Controllers must define a unique id in order to be configurable.

This id should follow the name convention:

 * can not start with a dot or an underscore
 * can not contain any non-URL-safe characters

## Extending 

The usual usage of a controller is to extend an existing chart and change the behavior of it.

The controller is implementing the behavior but you should extend the current chart (for instance line) extending LineChart and its options and datasets (if needed). 

Here is an example.

First of all, creates and registers a controller:

```java
try {
	Defaults.getControllers().extend(new AbstractController() {

			/* (non-Javadoc)
			 * @see org.pepstock.charba.client.Controller#getType()
			 */
			@Override
			public Type getType() {
				return LineMyChart.TYPE;
			}
			/* (non-Javadoc)
			 * @see org.pepstock.charba.client.Controller#getChartType()
			 */
			@Override
			public ChartType getChartType() {
				return ChartType.line;
			}

			/* (non-Javadoc)
			 * @see org.pepstock.charba.client.controllers.AbstractController#draw(org.pepstock.charba.client.controllers.Context, org.pepstock.charba.client.AbstractChart, double)
			 */
			@Override
			public void draw(Context jsThis, AbstractChart<?, ?> chart, double ease) {
				super.draw(jsThis, chart, ease);
		        // Now we can do some custom drawing for this dataset. Here we'll draw a red box around the first point in each dataset
				
				DatasetMetaItem metaItem = chart.getDatasetMeta(jsThis.getIndex());
				List<DatasetItem> items = metaItem.getDatasets();
				for (DatasetItem item : items) {
					DatasetViewItem view = item.getView();
					Context2d ctx = chart.getCanvas().getContext2d();
					ctx.save();
					ctx.setStrokeStyle(view.getBorderColorAsString());
					ctx.setLineWidth(1D);
					ctx.strokeRect(view.getX() - 10, view.getY() - 10,  20, 20);
					ctx.restore();
				}
			}
	});
} catch (InvalidControllerTypeException e) {
	// error!
}
```

The best practice, extending existing chart, is to call `super.draw(jsThis, chart, ease);` (or whatever other method) in order that the parent chart can do own work.

Then you can extends teh cahrt with our chart type, as following:

```java
public class LineMyChart extends LineChart {
	
	public static final ControllerType TYPE = new ControllerType("myline");

	/* (non-Javadoc)
	 * @see org.pepstock.charba.client.LineChart#getType()
	 */
	@Override
	public Type getType() {
		return TYPE;
	}

}
```

Now you have a chart with type `myline` that you can use into your GWT project. 