## Datasets Items Selector plugin

**Charba** provides an plugin implementation to select an area on the chart which represents a set of dataset items of the chart and inform you by event about the range of dataset items selected.

The goal is to enable zooming or drill down/up of the data on chart instance.

[[images/datasetsItemsSelector.png|align=center]]

It works ONLY with chart [line](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/ChartType.java) and [bar](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/ChartType.java) types.

This plugin can be set both at global and at chart level.

The implementation is [DatasetsItemsSelector](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/impl/plugins/DatasetsItemsSelector.java) and can be set as following:

```java
// GLOBAL
try {
   Defaults.get().getPlugins().register(new DatasetsItemsSelector());
} catch (InvalidPluginIdException e) {
   // exception
}
// INLINE
try {
   chart.getPlugins().add(new DatasetsItemsSelector());
} catch (InvalidPluginIdException e) {
   // exception
}
```

The ID of plugin is `datasetsitemsselector`.

It could be that you set this plugin as global one for all your charts but you want to change it for only one instance.

In this case you should instantiate a [DatasetsItemsSelectorOptions](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/impl/plugins/DatasetsItemsSelectorOptions.java) and set it to your chart options as following, setting the color you want:

```java
// INLINE
// Set "green" by HtmlColor
DatasetsItemsSelectorOptions option = new DatasetsItemsSelectorOptions();
option.setColor(HtmlColor.Green);
try {
   chart.getOptions().getPlugins().setOptions(DatasetsItemsSelector.ID, option);
} catch (InvalidPluginIdException e) {
   // exception
}

// GLOBAL
// Set "green" by HtmlColor
DatasetsItemsSelectorOptions option = new DatasetsItemsSelectorOptions();
option.setColor(HtmlColor.Green);
try {
   Defaults.get().getOptions().getPlugins().setOptions(DatasetsItemsSelector.ID, option);
} catch (InvalidPluginIdException e) {
   // exception
}

```

If you need to read the plugin options, there is the specific factory, [org.pepstock.charba.client.impl.plugins.DatasetsItemsSelectorOptionsFactory](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/impl/plugins/DatasetsItemsSelectorOptionsFactory.java) which can be used to retrieve the options form chart, as following:

```java

// creates the factory. Could be better to have a static final instance
DatasetsItemsSelectorOptionsFactory factory = new DatasetsItemsSelectorOptionsFactory();

// INLINE
// reads the options from chart
DatasetsItemsSelectorOptions option = null;
try {
   if (chart.getOptions().getPlugins().hasOptions(DatasetsItemsSelector.ID)){
      options = chart.getOptions().getPlugins().getOptions(DatasetsItemsSelector.ID, factory);
   }
} catch (InvalidPluginIdException e) {
   // exception
}

// GLOBAL
// reads the options from global options
DatasetsItemsSelectorOptions option = null;
try {
   if (Defaults.get().getOptions().getPlugins().hasOptions(DatasetsItemsSelector.ID)){
      options = Defaults.get().getOptions().getPlugins().getOptions(DatasetsItemsSelector.ID, factory);
   }
} catch (InvalidPluginIdException e) {
   // exception
}

```

The following are the attributes that you can set to plugin options:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| color | String - [IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | GwtMaterialColor ORANGE_LIGHTEN_3.alpha(0.3D) | The color of selected area on chart. 
| xAxisID | String | [Scales.DEFAULT_X_AXIS_ID](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/options/Scales.java#L39) | the ID of the x axis (cartesian category or time axis) to use to calculate the amount of selectable items
| borderColor | String - [IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) | GwtMaterialColor GREY_DARKEN_2 | the border color of the selected area.
| borderDash | int[] | [] | the line dash pattern used when stroking lines, using an array of values which specify alternating lengths of lines and gaps which describe the pattern.
| borderWidth | int | 0 | the border width of the selected area.

## Events

When the selection of area on chart has been finished, an event will fire apssing the range of the selected datasets items.

To catch the event and manage it, you can add a [DatasetRangeSelectionEventHandler](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/impl/plugins/DatasetRangeSelectionEventHandler.java) instance to the chart options, as following:

```java

chart.addHandler(new DatasetRangeSelectionEventHandler() {

   /**
    * Invoked when the user selects an area on the chart.
    * 
    * @param event chart dataset selection event
    */
   @Override 
   public void onSelect(DatasetRangeSelectionEvent event){
      // logic
   }
         
}, DatasetRangeSelectionEvent.TYPE);

```

The [event](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/impl/plugins/DatasetRangeSelectionEvent.java) provides 2 methods to get the range of the selected datasets:

  * `getFrom()` provides the starting index on datasets
  * `getTo()` provides the ending index on datasets

## Selection reset

To reset a selection, the plugin provides 2 methods:

  * `reset(AbstractChart<?, ?> chart)` which resets the selected area on passed chart instance WITHOUT firing any events
  * `reset(AbstractChart<?, ?> chart, boolean fireEvent)` which resets the selected area on passed chart instance, setting if the event must be fired

In case of the event will be fired, the [event](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/impl/plugins/DatasetRangeSelectionEvent.java) will report from both methods (`getFrom()` and `getTo()`) a DatasetRangeSelectionEvent.RESET_SELECTION value.

```java

chart.addHandler(new DatasetRangeSelectionEventHandler() {

   /**
    * Invoked when the user selects an area on the chart.
    * 
    * @param event chart dataset selection event
    */
   @Override 
   public void onSelect(DatasetRangeSelectionEvent event){
      if (event.getTo() == DatasetRangeSelectionEvent.RESET_SELECTION) {
         // reset!
      } else {
         // selection!
      }
   }
         
}, DatasetRangeSelectionEvent.TYPE);

```

To update a current selection is NOT mandatory to reset it but it's enough to reselect new area on the chart.
