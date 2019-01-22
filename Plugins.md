# Plugins

Plugins are the most efficient way to customize or change the default behavior of a chart. Leveraging on [Chart.JS](http://www.chartjs.org/) implementation, **Charba** provides the features to set a plugin both at global and at chart level (inline plugin).

A plugin must implement the [Plugin](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/Plugin.java) interface:

```java
public interface Plugin {

	/**
	 * Plugins must define a unique id in order to be configurable.<br>
	 * Returns the plugin id. A plugin id <br>
	 * <ul>
	 * <li>can not start with a dot or an underscore
	 * <li>can not contain any non-URL-safe characters
	 * <li>cannot contain uppercase letters
	 * <li>should be something short, but also reasonably descriptive
	 * </ul>
	 * 
	 * @return the plugin id.
	 */
	String getId();

	/**
	 * Called before initializing 'chart'.
	 * 
	 * @param chart The chart instance.
	 * @param options plugin options set by user into chart options.
	 */
	void onBeforeInit(AbstractChart<?, ?> chart, JavaScriptObject options);

	/**
	 * Called after 'chart' has been initialized and before the first update.
	 * 
	 * @param chart The chart instance.
	 * @param options plugin options set by user into chart options.
	 */
	void onAfterInit(AbstractChart<?, ?> chart, JavaScriptObject options);

	/**
	 * Called before updating 'chart'. If any plugin returns <code>false</code>, the update is cancelled (and thus subsequent
	 * render(s)) until another 'update' is triggered.
	 * 
	 * @param chart The chart instance.
	 * @param options plugin options set by user into chart options.
	 * @return <code>false</code> to cancel the chart update.
	 */
	boolean onBeforeUpdate(AbstractChart<?, ?> chart, JavaScriptObject options);

	/**
	 * Called after 'chart' has been updated and before rendering. Note that this hook will not be called if the chart update
	 * has been previously cancelled.
	 * 
	 * @param chart The chart instance.
	 * @param options plugin options set by user into chart options.
	 */
	void onAfterUpdate(AbstractChart<?, ?> chart, JavaScriptObject options);

	/**
	 * Called before laying out 'chart'. If any plugin returns <code>false</code>, the layout update is cancelled until another
	 * 'update' is triggered.
	 * 
	 * @param chart The chart instance.
	 * @param options plugin options set by user into chart options.
	 * @return <code>false</code> to cancel the chart layout.
	 */
	boolean onBeforeLayout(AbstractChart<?, ?> chart, JavaScriptObject options);

	/**
	 * Called after the 'chart' has been layed out. Note that this hook will not be called if the layout update has been
	 * previously cancelled.
	 * 
	 * @param chart The chart instance.
	 * @param options plugin options set by user into chart options.
	 */
	void onAfterLayout(AbstractChart<?, ?> chart, JavaScriptObject options);

	/**
	 * Called before updating the 'chart' datasets. If any plugin returns <code>false</code>, the datasets update is cancelled
	 * until another 'update' is triggered.
	 * 
	 * @param chart The chart instance.
	 * @param options plugin options set by user into chart options.
	 * @return <code>false</code> to cancel the datasets update.
	 */
	boolean onBeforeDatasetsUpdate(AbstractChart<?, ?> chart, JavaScriptObject options);

	/**
	 * Called after the 'chart' datasets have been updated. Note that this hook will not be called if the datasets update has
	 * been previously cancelled.
	 * 
	 * @param chart The chart instance.
	 * @param options plugin options set by user into chart options.
	 */
	void onAfterDatasetsUpdate(AbstractChart<?, ?> chart, JavaScriptObject options);

	/**
	 * Called before updating the 'chart' dataset at the given 'args.index'. If any plugin returns <code>false</code>, the
	 * datasets update is cancelled until another 'update' is triggered.
	 * 
	 * @param chart The chart instance.
	 * @param datasetIndex The dataset index.
	 * @param options plugin options set by user into chart options.
	 * @return <code>false</code> to cancel the chart datasets drawing.
	 */
	boolean onBeforeDatasetUpdate(AbstractChart<?, ?> chart, int datasetIndex, JavaScriptObject options);

	/**
	 * Called after the 'chart' datasets at the given 'args.index' has been updated. Note that this hook will not be called if
	 * the datasets update has been previously cancelled.
	 * 
	 * @param chart The chart instance.
	 * @param datasetIndex The dataset index.
	 * @param options plugin options set by user into chart options.
	 */
	void onAfterDatasetUpdate(AbstractChart<?, ?> chart, int datasetIndex, JavaScriptObject options);

	/**
	 * Called before rendering 'chart'. If any plugin returns <code>false</code>, the rendering is cancelled until another
	 * 'render' is triggered.
	 * 
	 * @param chart The chart instance.
	 * @param options plugin options set by user into chart options.
	 * @return <code>false</code> to cancel the chart rendering.
	 */
	boolean onBeforeRender(AbstractChart<?, ?> chart, JavaScriptObject options);

	/**
	 * Called after the 'chart' has been fully rendered (and animation completed). Note that this hook will not be called if the
	 * rendering has been previously cancelled.
	 * 
	 * @param chart The chart instance.
	 * @param options plugin options set by user into chart options.
	 */
	void onAfterRender(AbstractChart<?, ?> chart, JavaScriptObject options);

	/**
	 * Called before drawing 'chart' at every animation frame specified by the given easing value. If any plugin returns
	 * <code>false</code>, the frame drawing is cancelled until another 'render' is triggered.
	 * 
	 * @param chart The chart instance.
	 * @param easing The current animation value, between 0.0 and 1.0.
	 * @param options plugin options set by user into chart options.
	 * @return <code>false</code> to cancel the chart drawing.
	 */
	boolean onBeforeDraw(AbstractChart<?, ?> chart, double easing, JavaScriptObject options);

	/**
	 * Called after the 'chart' has been drawn for the specific easing value. Note that this hook will not be called if the
	 * drawing has been previously cancelled.
	 * 
	 * @param chart The chart instance.
	 * @param easing The current animation value, between 0.0 and 1.0.
	 * @param options plugin options set by user into chart options.
	 */
	void onAfterDraw(AbstractChart<?, ?> chart, double easing, JavaScriptObject options);

	/**
	 * Called before drawing the 'chart' datasets. If any plugin returns <code>false</code>, the datasets drawing is cancelled
	 * until another 'render' is triggered.
	 * 
	 * @param chart The chart instance.
	 * @param easing The current animation value, between 0.0 and 1.0.
	 * @param options plugin options set by user into chart options.
	 * @return <code>false</code> to cancel the chart datasets drawing.
	 */
	boolean onBeforeDatasetsDraw(AbstractChart<?, ?> chart, double easing, JavaScriptObject options);

	/**
	 * Called after the 'chart' datasets have been drawn. Note that this hook will not be called if the datasets drawing has
	 * been previously cancelled.
	 * 
	 * @param chart The chart instance.
	 * @param easing The current animation value, between 0.0 and 1.0.
	 * @param options plugin options set by user into chart options.
	 */
	void onAfterDatasetsDraw(AbstractChart<?, ?> chart, double easing, JavaScriptObject options);

	/**
	 * Called before drawing the 'chart' dataset at the given 'args.index' (datasets are drawn in the reverse order). If any
	 * plugin returns <code>false</code>, the datasets drawing is cancelled until another 'render' is triggered.
	 * 
	 * @param chart The chart instance.
	 * @param datasetIndex The dataset index.
	 * @param easing The current animation value, between 0.0 and 1.0.
	 * @param options plugin options set by user into chart options.
	 * @return <code>false</code> to cancel the chart datasets drawing.
	 */
	boolean onBeforeDatasetDraw(AbstractChart<?, ?> chart, int datasetIndex, double easing, JavaScriptObject options);

	/**
	 * Called after the 'chart' datasets at the given 'args.index' have been drawn (datasets are drawn in the reverse order).
	 * Note that this hook will not be called if the datasets drawing has been previously cancelled.
	 * 
	 * @param chart The chart instance.
	 * @param datasetIndex The dataset index.
	 * @param easing The current animation value, between 0.0 and 1.0.
	 * @param options plugin options set by user into chart options.
	 */
	void onAfterDatasetDraw(AbstractChart<?, ?> chart, int datasetIndex, double easing, JavaScriptObject options);

	/**
	 * Called before drawing the 'tooltip'. If any plugin returns <code>false</code>, the tooltip drawing is cancelled until
	 * another 'render' is triggered.
	 * 
	 * @param chart The chart instance.
	 * @param tooltip The tooltip instance.
	 * @param easing The current animation value, between 0.0 and 1.0.
	 * @param options plugin options set by user into chart options.
	 * @return <code>false</code> to cancel the chart tooltip drawing.
	 */
	boolean onBeforeTooltipDraw(AbstractChart<?, ?> chart, TooltipModel tooltip, double easing, JavaScriptObject options);

	/**
	 * Called after drawing the 'tooltip'. Note that this hook will not be called if the tooltip drawing has been previously
	 * cancelled.
	 * 
	 * @param chart The chart instance.
	 * @param tooltip The tooltip instance.
	 * @param easing The current animation value, between 0.0 and 1.0.
	 * @param options plugin options set by user into chart options.
	 */
	void onAfterTooltipDraw(AbstractChart<?, ?> chart, TooltipModel tooltip, double easing, JavaScriptObject options);

	/**
	 * Called before processing the specified 'event'. If any plugin returns <code>false</code>, the event will be discarded.
	 * 
	 * @param chart The chart instance.
	 * @param event The event object.
	 * @param options plugin options set by user into chart options.
	 * @return <code>false</code> to discard the event.
	 */
	boolean onBeforeEvent(AbstractChart<?, ?> chart, ChartNativeEvent event, JavaScriptObject options);

	/**
	 * Called after the 'event' has been consumed. Note that this hook will not be called if the 'event' has been previously
	 * discarded.
	 * 
	 * @param chart The chart instance.
	 * @param event The event object.
	 * @param options plugin options set by user into chart options.
	 */
	void onAfterEvent(AbstractChart<?, ?> chart, ChartNativeEvent event, JavaScriptObject options);

	/**
	 * Called after the chart as been resized.
	 * 
	 * @param chart The chart instance.
	 * @param size The new canvas display size (eq. canvas.style width and height).
	 * @param options plugin options set by user into chart options.
	 */
	void onResize(AbstractChart<?, ?> chart, SizeItem size, JavaScriptObject options);

	/**
	 * Called after the chart as been destroyed.
	 * 
	 * @param chart The chart instance.
	 * @param options plugin options set by user into chart options.
	 */
	void onDestroy(AbstractChart<?, ?> chart, JavaScriptObject options);
}
```

The easy way to implement a plugin is to extends the [AbstractPlugin](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/plugins/AbstractPlugin.java) class and implement `getId` method and then extends only the methods you want to implement.

A plugin can be registered/unregistered at global level as following:

```java

// REGISTER
try {
	Defaults.getPlugins().register(new ChartBackgroundColor());
} catch (InvalidPluginIdException e) {
	// exception
}

// UNREGISTER
try {
	Defaults.getPlugins().unregister("pluginid");
} catch (InvalidPluginIdException e) {
	// exception
}

```

At chart level, this is an example how to register it:

```java

AbstractPlugin p = new AbstractPlugin() {
			
	@Override
	public String getId() {
		return "test";
	}
	
	/* (non-Javadoc)
	 * @see org.pepstock.charba.client.plugins.AbstractPlugin#onAfterDatasetsDraw(org.pepstock.charba.client.AbstractChart, double)
	 */
	@Override
	public void onAfterDatasetsDraw(AbstractChart<?, ?> chart, double easing, JavaScriptObject options) {
		// logic
	}
};
try {
	chart.getPlugins().add(p);
} catch (InvalidPluginIdException e) {
	// exception
}

```

Only for inline plugins, you can also enable/disable them , as following:

```java

try {
	if (!chart.getPlugins().isEnabled("pluginid")){
		chart.getPlugins().setEnabled("pluginid", true);
	}
} catch (InvalidPluginIdException e) {
	// exception
}
```

## Plugin ID


Plugins must define a unique id in order to be configurable.

This id should follow the name convention:

 * can not start with a dot or an underscore
 * can not contain any non-URL-safe characters
 * can not contain upper case letters

If a plugin is intended to be released publicly, you may want to check and to see if there's something by that name already. 
To do that, see the following samples:


```java
 	
// ONLY GLOBAL
Set<String> ids = Defaults.getPlugins().getIds();

```

## Options

A plugin could need to be configured. Apart the public methods that every plugin can expose to set specific values and to be aligned with [Chart.JS](http://www.chartjs.org/) way to pass configuration to plugins, the chart options can host the configuration of the plugin which will pass at runtime to all methods of [Plugin](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/Plugin.java) interface.

Here is an example. First of all, you must crate a class which extends JavaScriptObject or to wrap it, as following:

```java
public final class ChartBackgroundColorOptions extends JavaScriptObjectContainer{
	
	private final String color;
	
	/**
	 * Name of fields of JavaScript object.
	 */
	private enum Property implements Key{
		backGroundColor
	}
	
	/**
	 * Builds the object with a new java script object setting the default value of plugin.
	 */
	public ChartBackgroundColorOptions() {
		super();
		this.color = ChartBackgroundColor.DEFAULT_BACKGROUND_COLOR;
	}

	/**
	 * Builds the object using the java script object of options, set by user.<br>
	 * Used internally to call the plugin.
	 * 
	 * @param javaScriptObject configuration of plugin.
	 * @param color default color to use.
	 */
	ChartBackgroundColorOptions(JavaScriptObject javaScriptObject, String color) {
		super((GenericJavaScriptObject)javaScriptObject);
		this.color = color;
	}

	/**
	 * Returns the background color.
	 * 
	 * @return the background color.
	 */
	public String getBackgroundColorAsString(){
		return getValue(Property.backGroundColor, color);
	}
	
	/**
	 * Returns the background color.
	 * 
	 * @return the background color.
	 */
	public IsColor getBackgroundColor(){
		return ColorBuilder.parse(getBackgroundColorAsString());
	}
	
	/**
	 * Sets the background color.
	 * @param color the background color.
	 */
	public void setBackgroundColor(String color){
		setValue(Property.backGroundColor, color);
	}

	/**
	 * Sets the background color.
	 * @param color the background color.
	 */
	public void setBackgroundColor(IsColor color){
		setBackgroundColor(color.toRGBA());
	}

	/**
	 * Returns the java script object of this options.
	 * 
	 * @return the java script object of this options.
	 */
	public final JavaScriptObject getObject(){
		return super.getJavaScriptObject();
	}

}

```

Then, here is how to create the instance and pass to chart options:

```java

ChartBackgroundColorOptions option = new ChartBackgroundColorOptions();
option.setBackgroundColor("green");
try {
	chart.getOptions().getPlugins().setOptions(ChartBackgroundColor.ID, option.getObject());
} catch (InvalidPluginIdException e) {
	// exception
}

```

## Importing existing Chart.JS plugins 

Some plugins, written in java script, are already developed and available for [Chart.JS](http://www.chartjs.org/docs/latest/notes/extensions.html#plugins).

**Charba** provides you the way to import and leverage on these plugins, only at global level.

These are the steps:

 1. take the java script plugin and store in your GWT project into resource folder 
 1. create a GWT [ClientBundle](http://www.gwtproject.org/doc/latest/DevGuideClientBundle.html) to get the java script plugin as GWT [TextResource](http://www.gwtproject.org/doc/latest/DevGuideClientBundle.html#TextResource)
 1. use **Charba Injector** to inject the plugin. It's **IMPORTANT** to inject [Chart.JS](http://www.chartjs.org/) before the plugin becuas eusually the plugin registers iteself and therefore [Chart.JS](http://www.chartjs.org/) must be available. Here the example
```java
// MUST BE perform before the plugin
Injector.ensureInjected();
Injector.ensureInjected(Resources.INSTANCE.pieceLabelJsSource());
```
 1. Create a GWT Javascript object, with some properties to configure the plugin (see [above](#options))
 1. Create the view with a chart with the following statement to activate the plugin:
```java
PieceLabelOptions option = new PieceLabelOptions();
option.setRender("percentage");
option.setPrecision(2);
option.setFontColor("white");
option.setFontSize(16);

Merger.merge(chart.getOptions(), option, PieceLabelOptions.ID);
```

The [Merger](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/commons/Merger.java) utility class has been created to add a java script object in another one. In this case this enables to add the plugin configuration in any other configuration object of **Charba**. 

## Out-Of-The-Box Plugins

**Charba** provides an plugin implementation to set the background color of the chart. This plugin can be set both at global and at chart level.

The implementation is [ChartBackgroundColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/plugins/impl/ChartBackgroundColor.java) and can be set as following:

```java
// GLOBAL
try {
	Defaults.getPlugins().register(new ChartBackgroundColor());
} catch (InvalidPluginIdException e) {
	// exception
}
// INLINE
try {
	chart.getPlugins().add(new ChartBackgroundColor());
} catch (InvalidPluginIdException e) {
	// exception
}
```

The ID of plugin is `backgroundcolor`.

To set the background color, you must create the instance passing the color into constructor:

```java

// Default is "white"
new ChartBackgroundColor();
// Set "green"
new ChartBackgroundColor("green");
// Set "green" by HtmlColor
new ChartBackgroundColor(HtmlColor.Green);

```

It could be that you set this plugin as global one for all your charts but you want to change it for only one instance.

In this case you should instantiate a [ChartBackgroundColorOptions](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/plugins/impl/ChartBackgroundColorOptions.java) and set it to your chart options as following, setting the color you want:

```java
// Set "green" overriding the GLOBAL one
ChartBackgroundColorOptions option = new ChartBackgroundColorOptions();
option.setBackgroundColor(HtmlColor.Green);
try {
	chart.getOptions().getPlugins().setOptions(ChartBackgroundColor.ID, option.getObject());
} catch (InvalidPluginIdException e) {
	// exception
}

```






