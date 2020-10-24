# Cartesian Category Axes

This type of axes will draw the labels from one of the label arrays included in the chart data.

## Tick Configuration

The category axis provides the following options for configuring tick marks. These options extend the [common tick configuration](CartesianAxes#tick-configuration).

Table with options:

| Name | Type | Default | Description
| -----| ---- | --------| -----------
| labels | String[] | [] | An array of labels to display.
| min | String |  | The minimum item to display.
| max | String |  | The maximum item to display.

For both the `min` and `max` properties, the value must be in the `labels` array.
