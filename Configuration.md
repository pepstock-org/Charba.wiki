The configuration is used to change how the chart behaves. There are properties to control styling, fonts, the legend, etc.

# Animation

[Chart.JS](http://www.chartjs.org/) animates charts out of the box and **Charba** does not change this behavior. A number of options are provided to configure how the animation looks and how long it takes

The animation configuration is passed to a chart by:

```java

// example
chart.getOptions().getAnimation().setDuration(1000);
chart.getOptions().getAnimation().setEasing(Easing.easeOutQuart);

``` 


The following animation options are available. 

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| animateRotate | boolean | true | If true, the chart will animate in with a rotation animation.  
| animateScale | boolean | false | If true, will animate scaling the chart from the center outwards.
| duration | int | 1000 | The number of milliseconds an animation takes.
| easing | Easing | Easing.easeOutQuart | Easing function to use.


## onProgress event

The progress event is throw on each step of an animation. To catch the event and manage it, you can add a [AnimationProgressEventHandler](https://github.com/pepstock-org/Charba/blob/1.2/src/org/pepstock/charba/client/events/AnimationProgressEventHandler.java) instance to the chart options, as following:

```java

chart.addHandler(new AnimationProgressEventHandler() {

	/**
	 * Invoked when chart animation is progressing.
	 * 
	 * @param event animation event
	 */
	@Override 
	public void onProgress(AnimationProgressEvent event){
		// logic
	}
			
}, AnimationProgressEvent.TYPE);

``` 

## onComplete event

The complete event is throw at the end of an animation. To catch the event and manage it, you can add a [AnimationCompleteEventHandler](https://github.com/pepstock-org/Charba/blob/1.2/src/org/pepstock/charba/client/events/AnimationCompleteEventHandler.java) instance to the chart options, as following:

```java

chart.addHandler(new AnimationCompleteEventHandler() {

	/**
	 * Invoked when chart animation is complete.
	 * 
	 * @param event animation event
	 */
	@Override 
	public void onComplete(AnimationCompleteEvent event){
		// logic
	}
			
}, AnimationCompleteEvent.TYPE);

``` 

# Layout

The layout component enables the padding configuration to add to a chart.

The layout configuration is passed to a chart by:

```java

// example
chart.getOptions().getLayout().getPadding().setTop(10);
chart.getOptions().getLayout().getPadding().setBottom(10);

``` 

The following padding options are available. 


| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| bottom | int | 0 | the padding bottom in pixel.
| left | int | 0 | the padding left in pixel.
| right | int | 0 | the padding right in pixel.
| top | int | 0 | the padding top in pixel.

# Legend

The chart legend displays data about the datasets that area appearing on the chart.

The legend configuration is passed to a chart by:

```java

// example
chart.getOptions().getLegend().setDisplay(false);
chart.getOptions().getLegend().setPosition(Position.bottom);

``` 

The following legend options are available. 


| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| display | boolean | true | is the legend shown.
| fullWidth | boolean | true | Marks that this box should take the full width of the canvas (pushing down other boxes).
| position | Position | Position.top | Position of the legend.
| reverse | boolean | false | Legend will show datasets in reverse order.

## onClick event

The click event is throw when a click event is registered on a label item. To catch the event and manage it, you can add a [LegendClickEventHandler](https://github.com/pepstock-org/Charba/blob/1.2/src/org/pepstock/charba/client/events/LegendClickEventHandler.java) instance to the chart options, as following:

```java

chart.addHandler(new LegendClickEventHandler() {

	/**
	 * Invoked when the user clicks on the chart legend.
	 * 
	 * @param event legend click event
	 */
	@Override 
	public void onClick(LegendClickEvent event){
		// logic
	}
		
}, LegendClickEvent.TYPE);

```

## onHover event

The hover event is throw when a 'mousemove' event is registered on top of a label item. To catch the event and manage it, you can add a [LegendHoverEventHandler](https://github.com/pepstock-org/Charba/blob/1.2/src/org/pepstock/charba/client/events/LegendHoverEventHandler.java) instance to the chart options, as following:

```java

chart.addHandler(new LegendHoverEventHandler() {

	/**
	 * Invoked when the user hovers on the chart legend.
	 * 
	 * @param event legend hover event
	 */
	@Override 
	public void onHover(LegendHoverEvent event){
		// logic
	}
			
}, LegendHoverEvent.TYPE);

``` 

## Legend Labels

The chart legend labels to configure the legend labels.

The legend labels configuration is passed to a chart by:

```java

// example
chart.getOptions().getLegend().getLegendLabels().setPadding(5);
chart.getOptions().getLegend().getLegendLabels().setUsePointStyle(true);

``` 

The following are the attributes that you can set:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| boxWidth | int | 40 | Width of coloured box.
| fontColor | String | '#666' | Color of text.
| fontFamily | String | "'Helvetica Neue', 'Helvetica', 'Arial', sans-serif" | Font family of legend text.
| fontSize | int | 12 | Font size of text. 
| fontStyle | FontStyle | FontStyle.normal | Font style of text.
| padding | int | 10 | Padding between rows of colored boxes.
| usePointStyle | boolean | false | Label style will match corresponding point style (size is based on fontSize, boxWidth is not used in this case). 

### generateLabels callback

Generates legend items for each thing in the legend. Default implementation returns the text + styling for the color box. 

To set a custom callback, you can set a [LegendLabelsCallback](https://github.com/pepstock-org/Charba/blob/1.2/src/org/pepstock/charba/client/callbacks/LegendLabelsCallback.java) instance to the chart options, as following:

```java

chart.getOptions().getLegend().getLegendLabels().setLabelsCallBack(new LegendLabelsCallback() {

	/**
	 * Generates legend items for each thing in the legend. 
	 * 
	 * @param chart chart instance
	 * @return an array of legend items. if <code>null</code>, uses the default implementation
	 */
	@Override 
	public LegendItem[] generateLegendLabels(AbstractChart<?, ?> chart){
		// logic
		return legeItemArrayInstance;
	}
			
});

``` 

The callback returns an array of [LegendItem](https://github.com/pepstock-org/Charba/blob/1.2/src/org/pepstock/charba/client/items/LegendItem.java).

# Title

The chart title defines text to draw at the top of the chart.

The title configuration is passed to a chart by:

```java

// example
chart.getOptions().getTitle().setDisplay(true);
chart.getOptions().getTitle().getFontColor(red);
chart.getOptions().getTitle().setText("My title of chart");

``` 

The following are the attributes that you can set:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| display | boolean | false | is the title shown.
| fontColor | String | '#666' | Font color.
| fontFamily | String | "'Helvetica Neue', 'Helvetica', 'Arial', sans-serif" | Font family for the title text.
| fontSize | int | 12 | Font size. 
| fontStyle | FontStyle | FontStyle.bold | Font style.
| fullWidth | boolean | true |  Marks that this box should take the full width of the canvas (pushing down other boxes). 
| lineHeight | double | 1.2 | Height of an individual line of text. 
| padding | int | 10 | Number of pixels to add above and below the title text.
| position | Position | Poistion.top | Position of title.
| text | String/String[] | "" | Title text to display. If specified as an array, text is rendered on multiple lines.

# Tooltip

The chart tooltip defines how a small hover box with information about the chart dataset item being hovered over.

The title configuration is passed to a chart by:

```java

// example
chart.getOptions().getTooltips().setEnable(true);
chart.getOptions().getTooltips().getMode(InteractionMode.average);
chart.getOptions().getTooltips().setTitleFontSize(20);

``` 

The following are the attributes that you can set:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| backgroundColor | String | rgba(0,0,0,0.8) | Background color of the tooltips.
| bodyAlign | TextAlign | TextAlign.left | Alignment of body element of the tooltips.
| bodyFontColor | String | '#fff' | Body font color.
| bodyFontFamily | String | "'Helvetica Neue', 'Helvetica', 'Arial', sans-serif" | Body line font.
| bodyFontSize | int | 12 | Body font size. 
| bodyFontStyle | FontStyle | FontSytle.normal | Body font style 
| bodySpacing | int | 2 | Spacing to add to top and bottom of each tooltip item. 
| borderColor | String | rgba(0,0,0,0)' | Color of the border.
| borderWidth | int | 0 | Size of the border. 
| caretPadding | int | 2 | Extra distance to move the end of the tooltip arrow away from the tooltip point. 
| caretSize | int | 5 | Size, in px, of the tooltip arrow.
| cornerRadius | int | 6 | Radius of tooltip corner curves. 
| displayColors | boolean | true | if true, color boxes are shown in the tooltip.
| enabled | boolean | true | Are on-canvas tooltips enabled.
| footerAlign | TextAlign | TextAlign.left | Alignment of footer element of the tooltips. 
| footerFontColor | String | '#fff' | Footer font color.
| footerFontFamily | String | "'Helvetica Neue', 'Helvetica', 'Arial', sans-serif" | Footer font.
| footerFontSize | int | 12 | Footer font size.
| footerFontStyle | FontStyle | FontStyle.bold | Footer font style.
| footerMarginTop | int | 6 | Margin to add before drawing the footer.
| footerSpacing | int | 2 | Spacing to add to top and bottom of each footer line.
| intersect | boolean | true | if true, the tooltip mode applies only when the mouse position intersects with an element. If false, the mode will be applied at all times.
| mode | InteractionMode | InteractionMode.nearest | Sets which elements appear in the tooltip.  
| multiKeyBackground | String | '#fff' | Color to draw behind the colored boxes when multiple items are in the tooltip.
| position | TooltipPosition | TooltipPosition.average | The mode for positioning the tooltip.
| titleAlign | TextAlign | TextAlign.left | Alignment of title element of the tooltips.
| titleFontColor | String | '#fff' | Title font color 
| titleFontFamily | String | "'Helvetica Neue', 'Helvetica', 'Arial', sans-serif" | Title font 
| titleFontSize | int | 12 | Title font size 
| titleFontStyle | FontStyle | FontStyle.bold | Title font style
| titleMarginBottom | int | 6 | Margin to add on bottom of title section.
| titleSpacing | int | 2 | Spacing to add to top and bottom of each title line. 
| xPadding | int | 6 | Padding to add on left and right of tooltip.
| yPadding | int | 6 | Padding to add on top and bottom of tooltip.

## itemSort callback

Allows sorting of tooltip items. 

To set a itemSort callback, you can set a [TooltipItemSortHandler](https://github.com/pepstock-org/Charba/blob/1.2/src/org/pepstock/charba/client/callbacks/TooltipItemSortHandler.java) instance to the chart options, as following:

```java

chart.getOptions().getTooltips().setItemSortHandler(new TooltipItemSortHandler() {

	/**
	 * Allows sorting of tooltip items.
	 * 
	 * @param chart chart instance
	 * @param item1 the first object to be compared.
	 * @param item2 the second object to be compared.
	 * @return a negative integer, zero, or a positive integer as the first argument is less than, equal to, or greater than the
	 *         second.
	 */
	@Override 
	public int onItemSort(AbstractChart<?, ?> chart, TooltipItem item1, TooltipItem item2){
		// logic
		return 0;
	}
			
});

``` 

The callback uses couple of [TooltipItem](https://github.com/pepstock-org/Charba/blob/1.2/src/org/pepstock/charba/client/items/TooltipItem.java).

## filter Callback

Allows filtering of tooltip items.

To set a filter callback, you can set a [TooltipFilterHandler](https://github.com/pepstock-org/Charba/blob/1.2/src/org/pepstock/charba/client/callbacks/TooltipFilterHandler.java) instance to the chart options, as following:

```java

chart.getOptions().getTooltips().setFilterHandler(new TooltipFilterHandler() {

	/**
	 * Allows filtering of tooltip items.
	 * 
	 * @param chart chart instance
	 * @param item item to be filtered
	 * @return <code>false</code> to remove the item from the container, otherwise <code>true</code>.
	 */
	@Override 
	public boolean onFilter(AbstractChart<?, ?> chart, TooltipItem item){
		// logic
		return true;
	}
			
});

``` 

The callback uses [TooltipItem](https://github.com/pepstock-org/Charba/blob/1.2/src/org/pepstock/charba/client/items/TooltipItem.java).

## custom Callback

Custom tooltips allow you to hook into the tooltip rendering process so that you can render the tooltip in your own custom way. 

Generally this is used to create an HTML tooltip instead of an oncanvas one. You can enable custom tooltips in the chart configuration like so:
Allows filtering of tooltip items.

```java

chart.getOptions().getTooltips().setCustomCallback(new TooltipCustomCallback() {

	/**
	 * Custom tooltips allow you to hook into the tooltip rendering process so that you can render the tooltip in your own
	 * custom way.
	 * 
	 * @param chart chart instance
	 * @param model all info about tooltip to create own HTML tooltip.
	 */
	@Override 
	public onCustom(AbstractChart<?, ?> chart, TooltipModel model){
		// logic
	}
			
});

``` 

The callback uses [TooltipModel](https://github.com/pepstock-org/Charba/blob/1.2/src/org/pepstock/charba/client/items/TooltipModel.java), with the complete model about the tooltip.

## Tooltip Callbacks

The tooltip label configuration is nested the tooltip configuration using the tooltip callbacks. 

to simplify teh implementation of all callbacks available in [Chart.JS](http://www.chartjs.org/), **Charba** splits the callbacks in 4 main ones, to manage every single element of a tooltip separately:

  * Title
  * Body
  * Footer
  * Labels 

### Title tooltip callback

This callback must implement the following interface:

```java
/**
 * The tooltip label configuration is nested below the tooltip configuration using the callbacks key.<br>
 * The tooltip has the following callbacks for providing text.<br>
 * All functions must return either a string or an array of strings. Arrays of strings are treated as multiple lines of
 * text.<br>
 * This interface takes care about labels to apply to the title.
 */
public interface TooltipTitleCallback {

	/**
	 * Returns the text to render before the title.
	 * 
	 * @param chart chart instance
	 * @param items list of all tooltip items
	 * @return an array of labels to apply to the title. If returns <code>null</code>, it will be ignored.
	 */
	String[] onBeforeTitle(AbstractChart<?, ?> chart, List<TooltipItem> items);

	/**
	 * Returns text to render as the title of the tooltip.
	 * 
	 * @param chart chart instance
	 * @param items list of all tooltip items
	 * @return an array of labels to apply to the title. If returns <code>null</code>, it will be ignored.
	 */
	String[] onTitle(AbstractChart<?, ?> chart, List<TooltipItem> items);

	/**
	 * Returns text to render after the title.
	 * 
	 * @param chart chart instance
	 * @param items list of all tooltip items
	 * @return an array of labels to apply to the title. If returns <code>null</code>, it will be ignored.
	 */
	String[] onAfterTitle(AbstractChart<?, ?> chart, List<TooltipItem> items);

}
``` 

To set a title tooltip callback, you can set a [TooltipTitleCallback](https://github.com/pepstock-org/Charba/blob/1.2/src/org/pepstock/charba/client/callbacks/TooltipTitleCallback.java) instance to the chart options, as following:

```java

chart.getOptions().getTooltips().getCallbacks().setTitleCallback(new TooltipTitleCallback) {

// implementation
			
});


# Elements
