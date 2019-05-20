# Cartesian Logarithmic Axes

The [logarithmic axis](http://www.pepstock.org/Charba/2.5/org/pepstock/charba/client/configuration/CartesianLogarithmicAxis.html) is use to chart numerical data. It can be placed on either the x or y axis. As the name suggests, logarithmic interpolation is used to determine where a value lies on the axis.

[[images/logScale.png|align=center]]

## Tick Configuration

The logarithmic axis provides the following options for configuring [tick marks](http://www.pepstock.org/Charba/2.5/org/pepstock/charba/client/configuration/CartesianLogarithmicTick.html). These options extend the [common tick configuration](CartesianAxes#tick-configuration).

Table with options:

| Name | Type | Default | Description
| -----| ---- | --------| -----------
| min | double | `Double.MIN_VALUE` | User defined minimum number for the scale, overrides minimum value from data.
| max | double | `Double.MAX_VALUE` | User defined maximum number for the scale, overrides maximum value from data.

The `min` and `max` settings set explicit ends to the axes. When these are set, some data points may not be visible.
