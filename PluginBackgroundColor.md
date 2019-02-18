## Chart background color plugin

**Charba** provides an plugin implementation to set the background color, pattern or gradient of the chart. This plugin can be set both at global and at chart level.

The implementation is [ChartBackgroundColor](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/impl/plugins/ChartBackgroundColor.java) and can be set as following:

```java
// GLOBAL
Defaults.get().getPlugins().register(new ChartBackgroundColor());

// INLINE
chart.getPlugins().add(new ChartBackgroundColor());
```

The ID of plugin is `backgroundcolor` ([ID](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/impl/plugins/ChartBackgroundColor.java)).

To set the background color or pattern or gradient, you must create the instance passing the color or pattern or gradient into constructor:

```java

// Default is "white"
new ChartBackgroundColor();
// Set "green"
new ChartBackgroundColor("green");
// Set "green" by HtmlColor
new ChartBackgroundColor(HtmlColor.Green);
// Set gradient
Gradient gradient = new Gradient(GradientType.radial, GradientOrientation.inOut,  GradientScope.canvas);
gradient.addColorStop(0, HtmlColor.White);
gradient.addColorStop(1, HtmlColor.Gray);
new ChartBackgroundColor(gradient);
// Set pattern
Pattern pattern = new Pattern(Images.INSTANCE.pattern());
new ChartBackgroundColor(pattern);
```

It could be that you set this plugin as global one for all your charts but you want to change it for only one instance.

In this case you should instantiate a [ChartBackgroundColorOptions](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/impl/plugins/ChartBackgroundColorOptions.java) and set it to your chart options as following, setting the color  or pattern or gradient you want:

```java
// Set "green" overriding the GLOBAL one
ChartBackgroundColorOptions option = new ChartBackgroundColorOptions();
option.setBackgroundColor(HtmlColor.Green);

// Set a gradient overriding the GLOBAL one
Gradient gradient = new Gradient(GradientType.radial, GradientOrientation.inOut,  GradientScope.canvas);
gradient.addColorStop(0, HtmlColor.White);
gradient.addColorStop(1, HtmlColor.Gray);
option.setBackgroundColor(gradient);

// Set a pattern overriding the GLOBAL one
Pattern pattern = new Pattern(Images.INSTANCE.pattern());
option.setBackgroundColor(pattern);

chart.getOptions().getPlugins().setOptions(ChartBackgroundColor.ID, option);
```

If you need to read the plugin options, there is the specific factory, [ChartBackgroundColorOptionsFactory](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/impl/plugins/ChartBackgroundColorOptionsFactory.java) as static reference inside the [plugin](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/impl/plugins/ChartBackgroundColor.java) which can be used to retrieve the options form chart as following:

```java
// reads the options form chart
ChartBackgroundColorOptions option = null;

if (chart.getOptions().getPlugins().hasOptions(ChartBackgroundColor.ID)){
   options = chart.getOptions().getPlugins().getOptions(ChartBackgroundColor.ID, ChartBackgroundColor.FACTORY);
}
```

The following are the attributes that you can set to plugin options:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| backgroundColor | String - [IsColor](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/IsColor.java) - [Pattern](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Pattern.java) - [Gradient](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Gradient.java) | HtmlColor.white | The fill color of the chart background. 
