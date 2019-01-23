# TBD

 

#### NoSelectedDatasetTicksCallback implementation

Charba is provising common implementation for tick callback to format the number of ticks in case of all datasets are hidden, to avoid the annoying standard format of double.

The class is named [NoSelectedDatasetTicksCallback](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/callbacks/impl/NoSelectedDatasetTicksCallback.java) into package `org.pepstock.charba.client.callbacks.impl`.

To set the callback, you can set an instance to the axis options, as following:

```java

axis.getTicks().setCallback(new NoSelectedDatasetTicksCallback());

```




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






