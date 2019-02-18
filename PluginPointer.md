## Chart cursor pointer plugin

**Charba** provides an plugin implementation to set the cursor of the chart when a dataset selection handler has been activate.

The goal is to change the style of [cursor](http://www.gwtproject.org/javadoc/latest/com/google/gwt/dom/client/Style.Cursor.html) to highlight that a dataset could be clickable.

This plugin can be set both at global and at chart level.

The implementation is [ChartPointer](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/impl/plugins/ChartPointer.java) and can be set as following:

```java
// GLOBAL
Defaults.get().getPlugins().register(new ChartPointer());

// INLINE
chart.getPlugins().add(new ChartPointer());
```

The ID of plugin is `cursorpointer`.

It could be that you set this plugin as global one for all your charts but you want to change it for only one instance.

In this case you should instantiate a [ChartPointerOptions](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/impl/plugins/ChartPointerOptions.java) and set it to your chart options as following, setting the color you want:

```java
// INLINE
// Set "crosshair" overriding the default cursor
ChartPointerOptions option = new ChartPointerOptions();
option.setCursorPointer(Cursor.CROSSHAIR);

chart.getOptions().getPlugins().setOptions(ChartPointer.ID, option);

// GLOBAL
// Set "crosshair" overriding the default cursor
ChartPointerOptions option = new ChartPointerOptions();
option.setCursorPointer(Cursor.CROSSHAIR);

Defaults.get().getOptions().getPlugins().setOptions(ChartPointer.ID, option);
```

If you need to read the plugin options, there is the specific factory, [org.pepstock.charba.client.impl.plugins.ChartPointerOptionsFactory](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/impl/plugins/ChartPointerOptionsFactory.java) as static reference inside the [plugin](https://github.com/pepstock-org/Charba/blob/2.0/src/org/pepstock/charba/client/impl/plugins/ChartPointer.java) which can be used to retrieve the options form chart, as following:

```java
// INLINE
// reads the options from chart
ChartPointerOptions option = null;
if (chart.getOptions().getPlugins().hasOptions(ChartPointer.ID)){
   options = chart.getOptions().getPlugins().getOptions(ChartPointer.ID, ChartPointer.FACTORY);
}

// GLOBAL
if (Defaults.get().getOptions().getPlugins().hasOptions(ChartPointer.ID)){
   options = Defaults.get().getOptions().getPlugins().getOptions(ChartPointer.ID, ChartPointer.FACTORY);
}
```

The following are the attributes that you can set to plugin options:

| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| cursorPointer | [com.google.gwt.dom.client.Style.Cursor](http://www.gwtproject.org/javadoc/latest/com/google/gwt/dom/client/Style.Cursor.html) | Cursor.POINTER | Cursor style when it's over of selectable dataset on chart. 

