# Controllers

Controllers are able to extend existing chart types or creating new onex implementing a specific interface. Leveraging on [Chart.JS](http://www.chartjs.org/) implementation, **Charba** provides the features to set a controller.

A controller must implement the [Controller](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/Controller.java) interface:

```java
public interface Controller {

   /**
    * Controller must define a unique id in order to be configurable
    * Returns the controller id.
    * 
    * @return the controller id.
    */
   ControllerType getType();

   /**
    * Initializes the controller.
    * 
    * @param context context of controller
    * @param chart chart instance
    * @param datasetIndex dataset index
    */
   void initialize(Context context, AbstractChart<?, ?> chart, int datasetIndex);

   /**
    * Create elements for each piece of data in the dataset. Store elements in an array on the dataset.
    * 
    * @param context context of controller
    * @param chart chart instance
    */
   void addElements(Context context, AbstractChart<?, ?> chart);

   /**
    * Create a single element for the data at the given index and reset its state.
    * 
    * @param context context of controller
    * @param chart chart instance
    * @param index dataset index
    */
   void addElementAndReset(Context context, AbstractChart<?, ?> chart, int index);

   /**
    * Draw the representation of the dataset.
    * 
    * @param context context of controller
    * @param chart chart instance
    * @param ease if specified, this number represents how far to transition elements.
    */
   void draw(Context context, AbstractChart<?, ?> chart, double ease);

   /**
    * Remove hover styling from the given element.
    * 
    * @param context context of controller
    * @param chart chart instance
    * @param element element to be removed.
    */
   void removeHoverStyle(Context context, AbstractChart<?, ?> chart, StyleElement element);

   /**
    * Add hover styling to the given element.
    * 
    * @param context context of controller
    * @param chart chart instance
    * @param element element to be set.
    */
   void setHoverStyle(Context context, AbstractChart<?, ?> chart, StyleElement element);

   /**
    * Update the elements in response to new data.
    * 
    * @param context context of controller
    * @param chart chart instance
    * @param reset if true, put the elements into a reset state so they can animate to their final values
    */
   void update(Context context, AbstractChart<?, ?> chart, boolean reset);
}
```

**Pay attention** that not all methods of [Chart.JS controller](https://www.chartjs.org/docs/latest/developers/charts.html) are implemented and furthermore the few documentation about what every method should do enabling new chart, is suggesting to implement controllers ONLY extending existing chart types. 

The easy way to implement a controller is to extends the [AbstractController](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/controllers/AbstractController.java) class and implement `getType` which returne the new chart type to register.

A controller must be registered at global level as following:

```java

// REGISTER
try {
   Defaults.get().getControllers().extend(new MyController());
} catch (InvalidControllerTypeExceptio e) {
   // exception
}

```

## Controller type

Controllers must define a unique id in order to be configurable.

This id should follow the name convention:

 * can not start with a dot or an underscore
 * can not contain any non-URL-safe characters
 
The [ControllerType](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/controllers/ControllerType.java) is an entity which must be implemented for every controller you want to implement. A controller type implements [Type](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/Type.java) intergace like all other chart types available out-of-the-box. 

Here are the way how to create a controller type:

```java

// in this case the scale type of chart is MULTI scale by default
ControllerType chartFromScratch = new ControllerType("completelynew");

// in this case is creating a chart with single scale
ControllerType chartFromScratchWithScale = new ControllerType("completelynewwithscale", ScaleType.single);

// in this case is creating a chart extending the existing chart LINE
ControllerType chartExtendLine = new ControllerType("extendedline", ChartType.line);

```

## Extending 

The usual usage of a controller is to extend an existing chart and change the behavior of it.

The controller is implementing the behavior but you should extend the current chart (for instance line) extending LineChart and its options and datasets (if needed). 

Here is an example.

First of all, creates and registers a controller:

```java
try {
   Defaults.get().getControllers().extend(new AbstractController() {

      /* (non-Javadoc)
       * @see org.pepstock.charba.client.Controller#getType()
       */
      @Override
      public ControllerType getType() {
         return LineMyChart.TYPE;
      }

      /* (non-Javadoc)
       * @see org.pepstock.charba.client.controllers.AbstractController#draw(org.pepstock.charba.client.controllers.Context, org.pepstock.charba.client.AbstractChart, double)
       */
      @Override
      public void draw(Context jsThis, AbstractChart<?, ?> chart, double ease) {
         super.draw(jsThis, chart, ease);
           // Now we can do some custom drawing for this dataset. Here we'll draw a red box around the first point in each dataset
         
         DatasetMetaItem metaItem = chart.getDatasetMeta(jsThis.getIndex());
         List<DatasetItem> items = metaItem.getDatasets();
         for (DatasetItem item : items) {
            DatasetViewItem view = item.getView();
            Context2d ctx = chart.getCanvas().getContext2d();
            ctx.save();
            ctx.setStrokeStyle(view.getBorderColorAsString());
            ctx.setLineWidth(1D);
            ctx.strokeRect(view.getX() - 10, view.getY() - 10,  20, 20);
            ctx.restore();
         }
      }
   });
} catch (InvalidControllerTypeException e) {
   // error!
}
```

The best practice, extending existing chart, is to call `super.draw(jsThis, chart, ease);` (or whatever other method) in order that the parent chart can do own work.

Then you can extends the chart with our chart type, as following:

```java
public class LineMyChart extends LineChart {
   
   public static final ControllerType TYPE = new ControllerType("myline", ChartType.line);

   /* (non-Javadoc)
    * @see org.pepstock.charba.client.LineChart#getType()
    */
   @Override
   public Type getType() {
      return TYPE;
   }

}
```

Now you have a chart with type `myline` that you can use into your GWT project. 
