## Datasets Items Selector plugin

**Charba** provides an plugin implementation to select an area on the chart which represents a set of dataset items of the chart and inform you by event about the range of dataset items selected.

The goal is to enable zooming or drill down/up of the data on chart instance.

[[images/datasetsItemsSelector.png|align=center]]

It works ONLY with chart [line](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/ChartType.html) and [bar](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/ChartType.html) types.

This plugin can be set both at global and at chart level.

The implementation is [DatasetsItemsSelector](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/impl/plugins/DatasetsItemsSelector.html) and can be set as following:

```java
// GLOBAL
Defaults.get().getPlugins().register(new DatasetsItemsSelector());

// INLINE
chart.getPlugins().add(new DatasetsItemsSelector());
```

The ID of plugin is `datasetsitemsselector`.

It could be that you set this plugin as global one for all your charts but you want to change it for only one instance.

In this case you should instantiate a [DatasetsItemsSelectorOptions](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/impl/plugins/DatasetsItemsSelectorOptions.html) and set it to your chart options as following, setting the color you want:

```java
// INLINE
// Set "green" by HtmlColor
DatasetsItemsSelectorOptions option = new DatasetsItemsSelectorOptions();
option.setColor(HtmlColor.Green);

chart.getOptions().getPlugins().setOptions(DatasetsItemsSelector.ID, option);

// GLOBAL
// Set "green" by HtmlColor
DatasetsItemsSelectorOptions option = new DatasetsItemsSelectorOptions();
option.setColor(HtmlColor.Green);

Defaults.get().getOptions().getPlugins().setOptions(DatasetsItemsSelector.ID, option);
```

If you need to read the plugin options, there is the specific factory, [DatasetsItemsSelectorOptionsFactory](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/impl/plugins/DatasetsItemsSelectorOptionsFactory.html) as static reference inside the [plugin](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/impl/plugins/DatasetsItemsSelector.html) which can be used to retrieve the options form chart, as following:

```java
// INLINE
// reads the options from chart
DatasetsItemsSelectorOptions option = null;
if (chart.getOptions().getPlugins().hasOptions(DatasetsItemsSelector.ID)){
   options = chart.getOptions().getPlugins().getOptions(DatasetsItemsSelector.ID, DatasetsItemsSelector.FACTORY);
}

// GLOBAL
// reads the options from global options
DatasetsItemsSelectorOptions option = null;
if (Defaults.get().getOptions().getPlugins().hasOptions(DatasetsItemsSelector.ID)){
   options = Defaults.get().getOptions().getPlugins().getOptions(DatasetsItemsSelector.ID, DatasetsItemsSelector.FACTORY);
}
```

The following are the attributes that you can set to plugin options:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| color | String - [IsColor](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/colors/IsColor.html) | GwtMaterialColor ORANGE_LIGHTEN_3.alpha(0.3D) | The color of selected area on chart. 
| xAxisID | String | [Scales.DEFAULT_X_AXIS_ID](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/options/Scales.html#DEFAULT_X_AXIS_ID) | the ID of the x axis (cartesian category or time axis) to use to calculate the amount of selectable items
| borderColor | String - [IsColor](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/colors/IsColor.html) | GwtMaterialColor GREY_DARKEN_2 | the border color of the selected area.
| borderDash | int[] | [] | the line dash pattern used when stroking lines, using an array of values which specify alternating lengths of lines and gaps which describe the pattern.
| borderWidth | int | 0 | the border width of the selected area.

## Events

When the selection of area on chart has been finished, an event will fire apssing the range of the selected datasets items.

To catch the event and manage it, you can add a [DatasetRangeSelectionEventHandler](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/impl/plugins/DatasetRangeSelectionEventHandler.html) instance to the chart options, as following:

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

The [event](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/impl/plugins/DatasetRangeSelectionEvent.html) provides 2 methods to get the range of the selected datasets:

  * `getFrom()` provides the starting index on datasets
  * `getTo()` provides the ending index on datasets

## Selection reset

To reset a selection, the plugin provides 2 methods:

  * `reset(AbstractChart<?, ?> chart)` which resets the selected area on passed chart instance WITHOUT firing any events
  * `reset(AbstractChart<?, ?> chart, boolean fireEvent)` which resets the selected area on passed chart instance, setting if the event must be fired

In case of the event will be fired, the [event](http://www.pepstock.org/Charba/2.0/org/pepstock/charba/client/impl/plugins/DatasetRangeSelectionEvent.html) will report from both methods (`getFrom()` and `getTo()`) a DatasetRangeSelectionEvent.RESET_SELECTION value.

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
