# Plugins

Plugins are the most efficient way to customize or change the default behavior of a chart. Leveraging on [Chart.JS](http://www.chartjs.org/) implementation, **Charba** provides the features to set a plugin both at global and at chart level (inline plugin).

A plugin must implement the [Plugin](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/Plugin.java) interface:

```java
public interface Plugin {

   /**
    * Plugins must define a unique id in order to be configurable.
    * Returns the plugin id. A plugin id 
    *
    * can not start with a dot or an underscore
    * can not contain any non-URL-safe characters
    * cannot contain upper-case letters
    * should be something short, but also reasonably descriptive
    * 
    * @return the plugin id.
    */
   String getId();

   /**
    * Called before initializing configuration of 'chart'.
    * 
    * @param chart The chart instance.
    */
   void onConfigure(AbstractChart<?, ?> chart);

   /**
    * Called before initializing 'chart'.
    * 
    * @param chart The chart instance.
    */
   void onBeforeInit(AbstractChart<?, ?> chart);

   /**
    * Called after 'chart' has been initialized and before the first update.
    * 
    * @param chart The chart instance.
    */
   void onAfterInit(AbstractChart<?, ?> chart);

   /**
    * Called before updating 'chart'. If any plugin returns false, the update is cancelled (and thus subsequent
    * render(s)) until another 'update' is triggered.
    * 
    * @param chart The chart instance.
    * @return false to cancel the chart update.
    */
   boolean onBeforeUpdate(AbstractChart<?, ?> chart);

   /**
    * Called after 'chart' has been updated and before rendering. Note that this hook will not be called if the chart update
    * has been previously cancelled.
    * 
    * @param chart The chart instance.
    */
   void onAfterUpdate(AbstractChart<?, ?> chart);

   /**
    * Called before laying out 'chart'. If any plugin returns false, the layout update is cancelled until another
    * 'update' is triggered.
    * 
    * @param chart The chart instance.
    * @return false to cancel the chart layout.
    */
   boolean onBeforeLayout(AbstractChart<?, ?> chart);

   /**
    * Called after the 'chart' has been layed out. Note that this hook will not be called if the layout update has been
    * previously cancelled.
    * 
    * @param chart The chart instance.
    */
   void onAfterLayout(AbstractChart<?, ?> chart);

   /**
    * Called before updating the 'chart' datasets. If any plugin returns false, the datasets update is cancelled
    * until another 'update' is triggered.
    * 
    * @param chart The chart instance.
    * @return false to cancel the datasets update.
    */
   boolean onBeforeDatasetsUpdate(AbstractChart<?, ?> chart);

   /**
    * Called after the 'chart' datasets have been updated. Note that this hook will not be called if the datasets update has
    * been previously cancelled.
    * 
    * @param chart The chart instance.
    */
   void onAfterDatasetsUpdate(AbstractChart<?, ?> chart);

   /**
    * Called before updating the 'chart' dataset at the given 'args.index'. If any plugin returns false, the
    * datasets update is cancelled until another 'update' is triggered.
    * 
    * @param chart The chart instance.
    * @param item the dataset item.
    * @return false to cancel the chart datasets drawing.
    */
   boolean onBeforeDatasetUpdate(AbstractChart<?, ?> chart, DatasetPluginItem item);

   /**
    * Called after the 'chart' datasets at the given 'args.index' has been updated. Note that this hook will not be called if
    * the datasets update has been previously cancelled.
    * 
    * @param chart The chart instance.
    * @param item the dataset item.
    */
   void onAfterDatasetUpdate(AbstractChart<?, ?> chart, DatasetPluginItem item);

   /**
    * Called before rendering 'chart'. If any plugin returns false, the rendering is cancelled until another
    * 'render' is triggered.
    * 
    * @param chart The chart instance.
    * @return false to cancel the chart rendering.
    */
   boolean onBeforeRender(AbstractChart<?, ?> chart);

   /**
    * Called after the 'chart' has been fully rendered (and animation completed). Note that this hook will not be called if the
    * rendering has been previously cancelled.
    * 
    * @param chart The chart instance.
    */
   void onAfterRender(AbstractChart<?, ?> chart);

   /**
    * Called before drawing 'chart' at every animation frame specified by the given easing value. If any plugin returns
    * false, the frame drawing is cancelled until another 'render' is triggered.
    * 
    * @param chart The chart instance.
    * @param easing The current animation value, between 0.0 and 1.0.
    * @return false to cancel the chart drawing.
    */
   boolean onBeforeDraw(AbstractChart<?, ?> chart, double easing);

   /**
    * Called after the 'chart' has been drawn for the specific easing value. Note that this hook will not be called if the
    * drawing has been previously cancelled.
    * 
    * @param chart The chart instance.
    * @param easing The current animation value, between 0.0 and 1.0.
    */
   void onAfterDraw(AbstractChart<?, ?> chart, double easing);

   /**
    * Called before drawing the 'chart' datasets. If any plugin returns false, the datasets drawing is cancelled
    * until another 'render' is triggered.
    * 
    * @param chart The chart instance.
    * @param easing The current animation value, between 0.0 and 1.0.
    * @return false to cancel the chart datasets drawing.
    */
   boolean onBeforeDatasetsDraw(AbstractChart<?, ?> chart, double easing);

   /**
    * Called after the 'chart' datasets have been drawn. Note that this hook will not be called if the datasets drawing has
    * been previously cancelled.
    * 
    * @param chart The chart instance.
    * @param easing The current animation value, between 0.0 and 1.0.
    */
   void onAfterDatasetsDraw(AbstractChart<?, ?> chart, double easing);

   /**
    * Called before drawing the 'chart' dataset at the given 'args.index' (datasets are drawn in the reverse order). If any
    * plugin returns false, the datasets drawing is cancelled until another 'render' is triggered.
    * 
    * @param chart The chart instance.
    * @param item the dataset item.
    * @return false to cancel the chart datasets drawing.
    */
   boolean onBeforeDatasetDraw(AbstractChart<?, ?> chart, DatasetPluginItem item);

   /**
    * Called after the 'chart' datasets at the given 'args.index' have been drawn (datasets are drawn in the reverse order).
    * Note that this hook will not be called if the datasets drawing has been previously cancelled.
    * 
    * @param chart The chart instance.
    * @param item the dataset item.
    */
   void onAfterDatasetDraw(AbstractChart<?, ?> chart, DatasetPluginItem item);

   /**
    * Called before drawing the 'tooltip'. If any plugin returns false, the tooltip drawing is cancelled until
    * another 'render' is triggered.
    * 
    * @param chart The chart instance.
    * @param item The tooltip instance.
    * @return false to cancel the chart tooltip drawing.
    */
   boolean onBeforeTooltipDraw(AbstractChart<?, ?> chart, TooltipPluginItem item);

   /**
    * Called after drawing the 'tooltip'. Note that this hook will not be called if the tooltip drawing has been previously
    * cancelled.
    * 
    * @param chart The chart instance.
    * @param item The tooltip instance.
    */
   void onAfterTooltipDraw(AbstractChart<?, ?> chart, TooltipPluginItem item);

   /**
    * Called before processing the specified 'event'. If any plugin returns false, the event will be discarded.
    * 
    * @param chart The chart instance.
    * @param event The event object.
    * @return false to discard the event.
    */
   boolean onBeforeEvent(AbstractChart<?, ?> chart, ChartNativeEvent event);

   /**
    * Called after the 'event' has been consumed. Note that this hook will not be called if the 'event' has been previously
    * discarded.
    * 
    * @param chart The chart instance.
    * @param event The event object.
    */
   void onAfterEvent(AbstractChart<?, ?> chart, ChartNativeEvent event);

   /**
    * Called after the chart as been resized.
    * 
    * @param chart The chart instance.
    * @param size The new canvas display size (eq. canvas.style width and height).
    */
   void onResize(AbstractChart<?, ?> chart, SizeItem size);

   /**
    * Called after the chart as been destroyed.
    * 
    * @param chart The chart instance.
    */
   void onDestroy(AbstractChart<?, ?> chart);
}
```

The easy way to implement a plugin is to extends the [AbstractPlugin](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/plugins/AbstractPlugin.java) class and implement `getId` method and then extends only the methods you want to implement.

A plugin can be registered/unregistered at global level as following:

```java

// REGISTER
try {
   Defaults.get().getPlugins().register(new ChartBackgroundColor());
} catch (InvalidPluginIdException e) {
   // exception
}

// UNREGISTER
try {
   Defaults.get().getPlugins().unregister("pluginid");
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
   public void onAfterDatasetsDraw(AbstractChart<?, ?> chart, double easing) {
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
Set<String> ids = Defaults.get().getPlugins().getIds();

```

## Options

A plugin could need to be configured. Apart the public methods that every plugin can expose to set specific values and to be aligned with [Chart.JS](http://www.chartjs.org/) way to pass configuration to plugins, the chart options can host the configuration of the plugin which will pass at runtime to all methods of [Plugin](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/Plugin.java) interface.

A plugin can consume configuration by options from:

  * Default global options
  * Chart options
  * Chart dataset 

Here is same example how to set options:

```java

// GLOBAL options
Defaults.get().getOptions().getPlugin().setOptions("pluginID", options);

// CHART 
chart.getOptions().getPlugin().setOptions("pluginID", options);

// Dataset 
dataset.setOptions("pluginID", options);

```

The `options` to store must extend and internal object of **Charba**, [org.pepstock.charba.client.commons.NativeObjectContainer](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/commons/NativeObjectContainer.java) and leverage on available methods to store the plugin configuration.

To read the stored configuration, here are some example: 

```java

// GLOBAL options
if (Defaults.get().getOptions().getPlugin().hasOptions("pluginID")){
   Defaults.get().getOptions().getPlugin().getOptions("pluginID", factory);
}
// CHART 
if (chart.getOptions().getPlugin().hasOptions("pluginID")){
   chart.getOptions().getPlugin().getOptions("pluginID", factory);
}

// Dataset 
if (dataset.hasOptions("pluginID")){
   dataset.getOptions("pluginID", factory);
}

```

The `factory` is an implementation of [org.pepstock.charba.client.commons.NativeObjectContainerFactory](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/commons/NativeObjectContainerFactory.java) interface necessary to enable **Charba** to create your options, passing the java script object which maintain the configuration.

See [here](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/impl/plugins/) the out of the box plugins available that you can use for your implementation.

Here is how to create the instance and pass to chart options:

```java

ChartBackgroundColorOptions option = new ChartBackgroundColorOptions();
option.setBackgroundColor("green");
try {
   chart.getOptions().getPlugins().setOptions(ChartBackgroundColor.ID, option);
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
 1. use **Charba Injector** to inject the plugin. It's **IMPORTANT** to inject [Chart.JS](http://www.chartjs.org/) before the plugin because usually the plugin registers itself and therefore [Chart.JS](http://www.chartjs.org/) must be available. Here the example

```java
// MUST BE perform before the plugin
Injector.ensureInjected();
Injector.ensureInjected(Resources.INSTANCE.pieceLabelJsSource());
```

 1. Create a GWT java script object, with some properties to configure the plugin (see [above](#options))
 1. Create the view with a chart with the following statement to activate the plugin:

```java
PieceLabelOptions option = new PieceLabelOptions();
option.setRender("percentage");
option.setPrecision(2);
option.setFontColor("white");
option.setFontSize(16);

chart.getOptions().merge(option, PieceLabelOptions.ID);
```

The `merge` method has been created on configuration options (all elements) to add a java script object in another one. In this case this enables to add the plugin configuration in any other configuration object of **Charba**. 