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
			 * Generates legend items for each thing in the legend. Default implementation returns the text + styling for the color box.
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

# Elements
