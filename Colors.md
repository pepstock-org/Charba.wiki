The colors on charts is very important because can make the difference to have an understandable result or not.

Usually the colors are managed as string, following the syntax defined for CSS, but sometimes this is annoying because its' easier to have the name of the color.

**Charba** provides a package `org.pepstock.charba.client.colors` with:

  * [IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) interface to manage colors
  * [Color](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/Color.java) entity to create and manage colors
  * 2 enumerations with
     * all [color names](https://www.w3schools.com/colors/colors_names.asp) defined for HTML, by enum [HtmlColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/HtmlColor.java)
     * all [color names](http://gwtmaterialdesign.github.io/gwt-material-demo/#colors) defined for GWT Material, by enum [GwtMaterialColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/GwtMaterialColor.java)

**Charba**is using [IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) and colors as string in our methods where you must define a color.
