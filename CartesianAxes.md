# Cartesian Axes

Axes are an integral part of a chart. They are used to determine how data maps to a pixel value on the chart.
In a cartesian chart, there is 1 or more X axis and 1 or more Y axis to map points onto the 2 dimensional canvas. These axes are know as 'cartesian axes'.

Axes that follow a cartesian grid are known as 'Cartesian Axes'. Cartesian axes are used for line, bar, and bubble charts. 

 * **linear**
 * **logarithmic**
 * **category**
 * **time**
 
## Cartesian Linear axes

All of the included cartesian axes support a number of common options.

| Name | Type | Default | Description
| -----| ---- | --------| -----------
| id | String | null | The ID is used to link datasets and scale axes together.
| offset | boolean | false | If true, extra space is added to the both edges and the axis is scaled to fit into the chart area. This is set to `true` in the bar chart by default.
| position | Position | default | Position of the axis in the chart.
| stacked | boolean | false | if the axis are stacked or not.

## Axis ID
The properties `dataset.xAxisID` or `dataset.yAxisID` have to match the scale properties `scales.xAxes.id` or `scales.yAxes.id`. This is especially needed if multi-axes charts are used.

All cartesian axes could be created specifying the type (horizontal or vertical) at constructor level. See [CartesianAxisType](https://github.com/pepstock-org/Charba/blob/1.5/src/org/pepstock/charba/client/enums/CartesianAxisType.java) object which enumerates all possible values. 

CartesianAxisType contains:

 * **x** to set the axes as horizontal
 * **y** to set the axes as vertical

Every cartesian axis has got own default type, as following:

| Type | Default Orientation
| -----| -------------------
| linear| CartesianAxisType.y
| logarithmic| CartesianAxisType.y
| category| CartesianAxisType.x
| time| CartesianAxisType.x  

## Tick Configuration

The following options are common to all cartesian axes but do not apply to other axes.

| Name | Type | Default | Description
| -----| ---- | --------| -----------
| autoSkip | boolean | true | If true, automatically calculates how many labels that can be shown and hides labels accordingly. Turn it off to show all labels no matter what
| autoSkipPadding | int | 0 | Padding between the ticks on the horizontal axis when `autoSkip` is enabled.
| labelOffset | int | 0 | Distance in pixels to offset the label from the centre point of the tick (in the y direction for the x axis, and the x direction for the y axis). 
| maxRotation | int | 90 | Maximum rotation for tick labels when rotating to condense labels. Note: Rotation doesn't occur until necessary. *Note: Only applicable to horizontal scales.*
| minRotation | int | 0 | Minimum rotation for tick labels. *Note: Only applicable to horizontal scales.*
| mirror | boolean | false | Flips tick labels around axis, displaying the labels inside the chart instead of outside. *Note: Only applicable to vertical scales.*
| padding | int | 10 | Padding between the tick label and the axis. When set on a vertical axis, this applies in the horizontal (X) direction. When set on a horizontal axis, this applies in the vertical (Y) direction.


## GridLines Configuration

## ScaleLabel Configuration
 