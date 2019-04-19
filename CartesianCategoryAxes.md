# Cartesian Category Axes

The [category axis](http://www.pepstock.org/Charba/2.4/org/pepstock/charba/client/configuration/CartesianCategoryAxis.html) will draw the labels from one of the label arrays included in the chart data.

## Tick Configuration

The category axis provides the following options for configuring [tick marks](http://www.pepstock.org/Charba/2.4/org/pepstock/charba/client/configuration/CartesianCategoryTick.html). These options extend the [common tick configuration](CartesianAxes#tick-configuration).

Table with options:

| Name | Type | Default | Description
| -----| ---- | --------| -----------
| labels | String[] | [] | An array of labels to display.
| min | String |  | The minimum item to display.
| max | String |  | The maximum item to display.

For both the `min` and `max` properties, the value must be in the `labels` array.
