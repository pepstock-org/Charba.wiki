The options are used to change how the chart behaves. There are properties to control styling, fonts, the legend, etc.

This concept was introduced to keep configuration [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself), and allow for changing options globally across chart types, using chart type defaults and scales defaults appropriately, avoiding the need to specify options for each instance, or the default for a particular chart type.

**Charba** doesn't merges the options object but delegates  [Chart.JS](http://www.chartjs.org/) to do it which merges the option object passed to the chart with the global configuration.

This way you can be as specific as you would like in your individual chart configuration, while still changing the defaults for all chart types where applicable. The defaults for each chart type are discussed in the documentation for that chart type.

**Charba** is providing a singleton [org.pepstock.charba.client.Defaults](https://github.com/pepstock-org/Charba/blob/master/src/org/pepstock/charba/client/Defaults.java) which allows the developer to set the global options for all charts.

# Options

To change the global options, **Charba** is providing the method ```getGlobal``` in the [org.pepstock.charba.client.Defaults](https://github.com/pepstock-org/Charba/blob/master/src/org/pepstock/charba/client/Defaults.java).

With this method you can get all global configuration of [Chart.JS](http://www.chartjs.org/) and you have got all ```set``` and ```get``` methods to change or retrieve the global configuration items.

# Scales

To change the global scale, **Charba** is providing the method ```getScale``` in the [org.pepstock.charba.client.Defaults](https://github.com/pepstock-org/Charba/blob/master/src/org/pepstock/charba/client/Defaults.java).

With this method you can get all global configuration of [Chart.JS](http://www.chartjs.org/) for scale (common one, not related to chart type) and you have got all ```set``` and ```get``` methods to change or retrieve the global configuration items.

# Charts

To change the global scale for a specific chart type, **Charba** is providing the method ```getChartGlobal``` in the [org.pepstock.charba.client.Defaults](https://github.com/pepstock-org/Charba/blob/master/src/org/pepstock/charba/client/Defaults.java).

With this method you can get all global configuration for a specific chart of [Chart.JS](http://www.chartjs.org/) and you have got all ```set``` and ```get``` methods to change or retrieve the global configuration items.

The chart type are defined into a enumeration, [org.pepstock.charba.client.Type](https://github.com/pepstock-org/Charba/blob/master/src/org/pepstock/charba/client/Type.java).
 