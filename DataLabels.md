**Charba** provides out of the box the feature to enable [DataLabels](https://github.com/chartjs/chartjs-plugin-datalabels) which is a highly customizable plugin that displays labels on data for any type of charts, with all its capabilities.

**Charba** is injecting the `chartjs-plugin-datalabels.min.js`, the released version [0.5.0](https://github.com/chartjs/chartjs-plugin-datalabels/releases/tag/v0.5.0).

## Activation

The data labels plugin is injected directly into document.

The plugin ID is a constant everywhere available, `DataLabelsPlugin.ID`, in [DataLabelsPlugin](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/ext/datalabels/DataLabelsPlugin.java) entry point.

This plugin registers itself globally, meaning that once injected, all charts will display labels. In case you want it enabled only for a few charts, you can enable it as following:

```java
// --------------------------------------
// enabling the plugin without any parameter
// the plugin is NOT registered to all charts
// --------------------------------------
DataLabelsPlugin.enable();

// --------------------------------------
// enabling the plugin with true parameter
// the plugin is registered to all charts
// --------------------------------------
DataLabelsPlugin.enable(true)
```

To activate the plguin in a specfic chart, it0's enough to provide the configuration options (see [below](Datalabels#configuration)) or enabling it by:

```java
// --------------------------------------
// enabling the plugin to a chart instance 
// by an options
// --------------------------------------
chart.getOptions().getPlugins().setOptions(DataLabelsPlugin.ID, options);

// --------------------------------------
// enabling the plugin to a chart instance 
// by a boolean using default
// --------------------------------------
chart.getOptions().getPlugins().setEnabled(DataLabelsPlugin.ID, true);
```

## Configuration

The plugin options can be changed at 3 different levels and are evaluated with the following priority:

  * per dataset, by `dataset.setOptions` method
  * per chart by `chart.getOptions().getPlugins().setOptions` method
  * or globally by `Defaults.get().getGlobal().getPlugins().setOptions` method
  
The configuration class [DataLabelsOptions](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/ext/datalabels/DataLabelsOptions.java) contains all properties needed to configure the plugin.

```java
// --------------------------------------
// creating object and setting some properties
// --------------------------------------
DataLabelsOptions options = new DataLabelsOptions();
options.setAlign(Align.center);
options.setBackgroundColor(new BackgroundColorCallback() {

	@Override
	public Object backgroundColor(AbstractChart<?, ?> chart, Context context) {
		LineDataset ds = (LineDataset)chart.getData().getDatasets().get(context.getDatasetIndex());
		return ds.getBackgroundColor();
	}
});
```

The complete options are described by following table:

| Name | Type |  Default
| ---- | ---- | ----
| [align](positioning.md#alignment-and-offset) | [Align](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/ext/datalabels/Align.java) | Align.center
| [anchor](positioning.md#anchoring) | [Anchor](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/ext/datalabels/Anchor.java) | Anchor.center
| backgroundColor | String/IsColor | `null`
| borderColor | String/IsColor | `null`
| borderRadius | double | 0
| borderWidth | int | 0
| [clamp](positioning.md#clamping) | boolean | false
| [clip](positioning.md#clipping) | boolean | false
| color | String/IsColor | [defaultFontColor](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/options/Options.java)
| [display](positioning.md#visibility) | [Display](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/ext/datalabels/Display.java) | Display.isTrue
| [offset](positioning.md#alignment-and-offset) | doubel | 4
| opacity | double | 1
| [rotation](positioning.md#rotation) | double | 0
| [textAlign](formatting.md#text-alignment) | [TextAlign](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/ext/datalabels/TextAlign.java) | TextAlign.start
| textStrokeColor | String/IsColor | the `color` property
| textStrokeWidth | int | 0
| textShadowBlur | double | 0
| textShadowColor | String/IsColor | the `color` property

## Font element

Every options has got a inner element to set font options.

```java
options.getFont().setFontSize(12);
options.getFont().setWeight(Weight.bold);
```

The complete options are described by following table:

| Name | Type |  Default
| ---- | ---- | ----
| fontFamily | String | [defaultFontFamily](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/options/Options.java)
| fontSize | int | [defaultFontSize](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/options/Options.java)
| fontStyle | [FontStyle](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/enums/FontStyle.java) | [defaultFontStyle](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/options/Options.java)
| weight | [Weight](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/ext/datalabels/Weight.java) | Weight.normal
| [lineHeight](formatting.md#multiline-labels) | Number/String | - | - | 1.2

## Padding element

Every options has got a inner element to set padding options.

```java
options.getPadding().setTop(12);
```

The complete options are described by following table:

| Name | Type |  Default
| ---- | ---- | ----
| top | int | 4
| right | int | 4
| bottom | int | 4
| left | int | 4

## Callbacks on options

All options also accept a callback which is called for each data and that takes the unique argument [Context](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/ext/datalabels/Context.java) representing contextual information (see [option context](DataLabels#option-context)).

All callbacks will be invoked passing the context and the chart instance.

Example:

```java
DataLabelsOptions options = new DataLabelsOptions();
options.setBackgroundColor(new BackgroundColorCallback() {

	@Override
	public Object backgroundColor(AbstractChart<?, ?> chart, Context context) {
		LineDataset ds = (LineDataset)chart.getData().getDatasets().get(context.getDatasetIndex());
		return ds.getBackgroundColor();
	}
});
```

The colored properties (backgroundColor, borderColor, color, textStrokeColor and textShadowColor) can be set (by callbacks) also to a [pattern](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/data/Pattern.java), [gradient](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/colors/Gradient.java), [CanvasPattern](http://www.gwtproject.org/javadoc/latest/com/google/gwt/canvas/dom/client/CanvasPattern.html) or [CanvasGradient](http://www.gwtproject.org/javadoc/latest/com/google/gwt/canvas/dom/client/CanvasGradient.html), as following:

```java
DataLabelsOptions options = new DataLabelsOptions();
options.setBackgroundColor(new BackgroundColorCallback() {

	@Override
	public Object backgroundColor(AbstractChart<?, ?> chart, Context context) {
		LineDataset ds = (LineDataset)chart.getData().getDatasets().get(context.getDatasetIndex());
		return ds.getBackgroundColorAsGradient();
	}
});
```

## Option Context

The option context is used to give contextual information when resolving options. It mainly applies to all callbacks (not only to set properties, but also for listeners and formatter).

The context object contains the following properties:

| Name | Type |  Description
| ---- | ---- | ----
| active | boolean | Whether the associated element is hovered, default is `false`.
| datasetIndex | int | index of the associated dataset
| index | int | index of the associated data

## Anchoring

An anchor point is defined by an orientation vector and a position on the data element. The orientation depends on the scale type (vertical, horizontal or radial). The position is calculated based on the [Anchor](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/ext/datalabels/Anchor.java) option and the orientation vector.

Supported values for [Anchor](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/ext/datalabels/Anchor.java):
- `center` (default): element center
- `start`: lowest element boundary
- `end`: highest element boundary

![chartjs-plugin-datalabels](https://github.com/chartjs/chartjs-plugin-datalabels/blob/v0.5.0/docs/assets/anchor.png)

## Clamping

The `clamp` option, when `true`, enforces the anchor position to be calculated based on the *visible geometry* of the associated element (i.e. part inside the chart area).

![chartjs-plugin-datalabels](https://github.com/chartjs/chartjs-plugin-datalabels/blob/v0.5.0/docs/assets/clamp.png)

If the element is fully hidden (i.e. entirely outside the chart area), anchor points will **not** be adjusted and thus will also be outside the viewport.

## Alignment and Offset

The [Align](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/ext/datalabels/Align.java) option defines the position of the label relative to the anchor point position and orientation. Its value can be expressed either by a number representing the clockwise angle (in degree) or by one of the following string presets:

- `center` (default): the label is centered on the anchor point
- `start`: the label is positioned before the anchor point, following the same direction
- `end`: the label is positioned after the anchor point, following the same direction
- `right`: the label is positioned to the right of the anchor point (0)
- `bottom`: the label is positioned to the bottom of the anchor point (90)
- `left`: the label is positioned to the left of the anchor point (180)
- `top`: the label is positioned to the top of the anchor point (270)

The `offset` represents the distance (in pixels) to pull the label *away* from the anchor point. This option is **not applicable** when [Align](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/ext/datalabels/Align.java) is `'center'`. Also note that if [Align](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/ext/datalabels/Align.java) is `'start'`, the label is moved in the opposite direction. The default value is `4`.

![chartjs-plugin-datalabels](https://github.com/chartjs/chartjs-plugin-datalabels/blob/v0.5.0/docs/assets/align.png)

## Rotation

This option controls the clockwise rotation angle (in degrees) of the label, the rotation center point being the label center. The default value is `0` (no rotation).

## Visibility

The [Display](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/ext/datalabels/Display.java) option controls the visibility of labels and accepts the following values:

- `isTrue` (default): the label is drawn
- `isFalse`: the label is hidden
- `auto`: the label is hidden if it overlaps with another label

## Overlap

The [Display](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/ext/datalabels/Display.java) is `auto` option can be used to prevent overlapping labels, based on the following rules when two labels overlap:

- if both labels are `isTrue`, they will be drawn overlapping
- if both labels are `auto`, the one with the highest data index will be hidden. If labels are at the same data index, the one with the lowest dataset index will be hidden
- if one label is `isTrue` and the other one is `auto`, the one with `auto` will be hidden (whatever the data/dataset indices)

Labels with `isFalse` don't contribute to the overlap detection.

## Clipping

When the `clip` option is `true`, the part of the label which is outside the chart area will be masked (see [CanvasRenderingContext2D.clip()](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/clip))

## Formatting

Every options has got a inner element to set formatter callback.

```java
option.setFormatter(new FormatterCallback() {
			
	@Override
	public String format(AbstractChart<?, ?> chart, double value, Context context) {
		LineDataset ds = (LineDataset)chart.getData().getDatasets().get(context.getDatasetIndex());
		double diff = context.getIndex() > 0 ? value - ds.getData().get(context.getIndex()-1) : 0;
		StringBuffer sb = new StringBuffer();
		sb.append(diff < 0 ? '\u25B2' : diff > 0 ? '\u25BC' : '\u25C6');
		return sb.append(" ").append(Math.round(value)).toString();
	}
});
```

The default behavior can be overridden thanks to the `formatter` option.

## Multiline Labels

Labels can be displayed on multiple lines by using the newline character (`\n`) between each line or by providing an array of strings where each item represents a new line.

Example:

```java
option.setFormatter(new FormatterCallback() {
			
	@Override
	public String format(AbstractChart<?, ?> chart, double value, Context context) {
		StringBuffer sb = new StringBuffer();
		sb.append("line1").append('\n').append("line2").append('\n').append(value);
		return sb.toString();
	}
});
```

The space between each line can be adjusted using the font `lineHeight` option.

## Text Alignment

The [TextAlign](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/ext/datalabels/TextAlign.java) option only applies to multiline labels and specifies the text alignment being used when drawing the label text. Note that  right-to-left text detection based on the current locale is not currently implemented.

Supported values for [TextAlign](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/ext/datalabels/TextAlign.java):

- `start` (default): the text is left-aligned
- `center`: the text is centered
- `end`: the text is right-aligned
- `left`: alias of `start`
- `right`: alias of `end`

## Listeners element

Every options has got a inner element to set listener handlers.

```java
option.getListeners().setEnterEventHandler(new EnterEventHandler() {
		
	@Override
	public boolean onEnter(AbstractChart<?, ?> chart, Context context) {
		if (chart.isInitialized()) {
			chart.getCanvas().getElement().getStyle().setCursor(Cursor.POINTER);
		}
		return true;
	}
});
option.getListeners().setLeaveEventHandler(new LeaveEventHandler() {
			
	@Override
	public boolean onLeave(AbstractChart<?, ?> chart, Context context) {
		if (chart.isInitialized()) {
			chart.getCanvas().getElement().getStyle().setCursor(Cursor.DEFAULT);
		}
		return true;
	}
});
```

The `listeners` element allows to register callbacks to be notified when an event is detected on a specific label. This option is an object where the property is the type of the event to listen and the value is a callback with a unique `context` argument.

The `context` contains the same information as for other callbacks, can be modified (e.g. add new options, by `context.setOptions` method) and thus, **if the callback explicitly returns `true`**, the label is updated with the new context and the chart re-rendered. This allows to implement visual interactions with labels such as highlight, selection, etc.

Listeners can be registered for any label at chart level or for labels of a specific dataset.

If no listener is registered, incoming events are immediately ignored, preventing extra computation such as intersecting label bounding box. That means there should be no performance penalty for configurations that don't use events.

### Events

This plugin currently supports the following label events and interface to be implemented:

| **Name** | **Charba events** | **Description**
| ---- | ---- | ----
| enter | `mousemove` | the mouse is moved over a label. See [EnterEventHandler](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/ext/datalabels/EnterEventHandler.java)
| leave | `mousemove` | the mouse is moved out of a label. See  [LeaveEventHandler](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/ext/datalabels/LeaveEventHandler.java)
| click | `click` | the mouse's primary button is pressed and released on a label. See [ClickEventHandler](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/ext/datalabels/ClickEventHandler.java)

**Charba** event that need to be enabled in order to get the associated label event working.

### Charba listener

**Charba** provides an implementation of events handler to change the cursor when hover on labels. See [DataLabelsPointer](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/impl/callbacks/DataLabelsPointer.java), where you can override the onClick method to apply your logic.