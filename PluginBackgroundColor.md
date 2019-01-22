## Chart background color plugin

**Charba** provides an plugin implementation to set the background color of the chart. This plugin can be set both at global and at chart level.

The implementation is [ChartBackgroundColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/impl/plugins/ChartBackgroundColor.java) and can be set as following:

```java
// GLOBAL
try {
	Defaults.get().getPlugins().register(new ChartBackgroundColor());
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

In this case you should instantiate a [ChartBackgroundColorOptions](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/impl/plugins/ChartBackgroundColorOptions.java) and set it to your chart options as following, setting the color you want:

```java
// Set "green" overriding the GLOBAL one
ChartBackgroundColorOptions option = new ChartBackgroundColorOptions();
option.setBackgroundColor(HtmlColor.Green);
try {
	chart.getOptions().getPlugins().setOptions(ChartBackgroundColor.ID, option);
} catch (InvalidPluginIdException e) {
	// exception
}

```

If you need to read the plugin options, there is the specific factory, [org.pepstock.charba.client.impl.plugins.ChartBackgroundColorOptionsFactory](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/impl/plugins/ChartBackgroundColorOptionsFactory.java) whcih can be used to retrieve the options form chart, as following:

```java

// creates the factory. Could be better to have a static final instance
ChartBackgroundColorOptionsFactory factory = new ChartBackgroundColorOptionsFactory();

// reads the options form chart
ChartBackgroundColorOptions option = null;
try {
	if (chart.getOptions().getPlugins().hasOptions(ChartBackgroundColor.ID)){
		options = chart.getOptions().getPlugins().getOptions(ChartBackgroundColor.ID, factory);
	}
} catch (InvalidPluginIdException e) {
	// exception
}

```

The following are the attributes that you can set to plugin options:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| backgroundColor | String - [org.pepstock.charba.client.colors.IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | white | The fill color of the chart background. 
