## Chart cursor pointer plugin

**Charba** provides an plugin implementation to set the cursor of the chart when a dataset selection handler has been activate.

The goal is to change the style of [cursor](http://www.gwtproject.org/javadoc/latest/com/google/gwt/dom/client/Style.Cursor.html) to highlight that a dataset could be clickable.

This plugin can be set both at global and at chart level.

The implementation is [ChartPointer](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/impl/plugins/ChartPointer.java) and can be set as following:

```java
// GLOBAL
try {
   Defaults.get().getPlugins().register(new ChartPointer());
} catch (InvalidPluginIdException e) {
   // exception
}
// INLINE
try {
   chart.getPlugins().add(new ChartPointer());
} catch (InvalidPluginIdException e) {
   // exception
}
```

The ID of plugin is `cursorpointer`.

It could be that you set this plugin as global one for all your charts but you want to change it for only one instance.

In this case you should instantiate a [ChartPointerOptions](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/impl/plugins/ChartPointerOptions.java) and set it to your chart options as following, setting the color you want:

```java
// INLINE
// Set "crosshair" overriding the default cursor
ChartPointerOptions option = new ChartPointerOptions();
option.setCursorPointer(Cursor.CROSSHAIR);
try {
   chart.getOptions().getPlugins().setOptions(ChartPointer.ID, option);
} catch (InvalidPluginIdException e) {
   // exception
}

// GLOBAL
// Set "crosshair" overriding the default cursor
ChartPointerOptions option = new ChartPointerOptions();
option.setCursorPointer(Cursor.CROSSHAIR);
try {
   Defaults.get().getOptions().getPlugins().setOptions(ChartPointer.ID, option);
} catch (InvalidPluginIdException e) {
   // exception
}

```

If you need to read the plugin options, there is the specific factory, [org.pepstock.charba.client.impl.plugins.ChartPointerOptionsFactory](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/impl/plugins/ChartPointerOptionsFactory.java) which can be used to retrieve the options form chart, as following:

```java

// creates the factory. Could be better to have a static final instance
ChartPointerOptionsFactory factory = new ChartPointerOptionsFactory();

// INLINE
// reads the options from chart
ChartPointerOptions option = null;
try {
   if (chart.getOptions().getPlugins().hasOptions(ChartPointer.ID)){
      options = chart.getOptions().getPlugins().getOptions(ChartPointer.ID, factory);
   }
} catch (InvalidPluginIdException e) {
   // exception
}

// GLOBAL
// reads the options from global options
ChartPointerOptions option = null;
try {
   if (Defaults.get().getOptions().getPlugins().hasOptions(ChartPointer.ID)){
      options = Defaults.get().getOptions().getPlugins().getOptions(ChartPointer.ID, factory);
   }
} catch (InvalidPluginIdException e) {
   // exception
}

```

The following are the attributes that you can set to plugin options:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| cursorPointer | [com.google.gwt.dom.client.Style.Cursor](http://www.gwtproject.org/javadoc/latest/com/google/gwt/dom/client/Style.Cursor.html) | Cursor.POINTER | Cursor style when it's over of selectable dataset on chart. 
| cursorDefault | [com.google.gwt.dom.client.Style.Cursor](http://www.gwtproject.org/javadoc/latest/com/google/gwt/dom/client/Style.Cursor.html) | Cursor.DEFAULT | Cursor style when it's NOT over of selectable dataset on chart.
