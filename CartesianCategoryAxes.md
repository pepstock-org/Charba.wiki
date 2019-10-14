# Cartesian Category Axes

The [category axis](http://www.pepstock.org/Charba/2.5/org/pepstock/charba/client/configuration/CartesianCategoryAxis.html) will draw the labels from one of the label arrays included in the chart data.

## Tick Configuration

The category axis provides the following options for configuring [tick marks](http://www.pepstock.org/Charba/2.5/org/pepstock/charba/client/configuration/CartesianCategoryTick.html). These options extend the [common tick configuration](CartesianAxes#tick-configuration).

Table with options:

| Name | Type | Default | Description
| -----| ---- | --------| -----------
| labels | String[] | [] | An array of labels to display.
| min | String |  | The minimum item to display.
| max | String |  | The maximum item to display.

For both the `min` and `max` properties, the value must be in the `labels` array.

The further customization of ticks, a callback is provided.

### Callback

It is also common to want to change the tick marks to include information about the data type. 

To apply a custom callback, you can set a [CategoryTickCallback](http://www.pepstock.org/Charba/2.5/org/pepstock/charba/client/callbacks/CategoryTickCallback.html) instance to the axis options, as following:

```java
axis.getTicks().setCallback(new CategoryTickCallback() {

   /**
    * Changes the tick marks to include information about the data type.
    * 
    * @param axis axis instance where this callback as been defined
    * @param value value of tick
    * @param index index of tick
    * @param values list of all tick values
    * @return the tick to apply or if the callback returns null the associated grid line will be hidden.
    */
   public String onCallback(Axis axis, String value, int index, List<String> values){
      // add a label
      return value + myLabel;
   }
         
});
```
