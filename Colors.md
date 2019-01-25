The colors on charts is very important because can make the difference to have an understandable result or not.

Usually the colors are managed as string, following the syntax defined for CSS, but sometimes this is annoying because its' easier to have the name of the color.

**Charba** provides a package `org.pepstock.charba.client.colors` with:

  * [IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) interface to manage colors
  * [Color](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/Color.java) entity to create and manage colors
  * 2 enumerations with
     * all [color names](https://www.w3schools.com/colors/colors_names.asp) defined for HTML, by enum [HtmlColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/HtmlColor.java)
     * all [color names](http://gwtmaterialdesign.github.io/gwt-material-demo/#colors) defined for GWT Material, by enum [GwtMaterialColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/GwtMaterialColor.java)

**Charba**is using [IsColor](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/colors/IsColor.java) and colors as string in our methods where you must define a color.


## Patterns

An alternative option is to pass a [Pattern](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/data/Pattern.java) object instead of a color.

[[images/pattern.png|align=center]]

For example, if you wanted to fill a dataset with a pattern from an image you could do the following:

```java

LineDataset dataset = new LineDataset();
      
Pattern pattern = new Pattern(chart, Images.INSTANCE.pattern());
      
dataset.setBackgroundColor(pattern);
dataset.setBorderColor(HtmlColor.Black);
...
dataset.setFill(Fill.origin);

```

where Images.INSTANCE.pattern() is a method of a ClientBundle, where the image is inside the project, as following:


```java

public interface Images extends ClientBundle {

   /**
    * Static reference to be used everywhere.
    */
   Images INSTANCE = GWT.create(Images.class);

   /**
    */
   @Source("/images/crossline-lines.png")
   ImageResource pattern();

```

At the moment the patterns can be used ONLY on datasets.

To avoid to have patterns without loaded images, it' suggested to prefetch the images at starting of application, as following:

```java

// loads images
Image.prefetch(Images.INSTANCE.pattern().getSafeUri());

```