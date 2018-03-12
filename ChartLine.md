# Line chart

A line chart is a way of plotting data points on a line. Often, it is used to show trend data, or the comparison of two data sets.

[[images/line.png|align=center]]

## Usage

The Line chart can be implemented leveraging on [UIBinder](http://www.gwtproject.org/doc/latest/DevGuideUiBinder.html) feature of GWT or also programmativally. 

Here is an example how to include it into a UIBinder file:

```xml

<ui:UiBinder xmlns:ui="urn:ui:com.google.gwt.uibinder"
	xmlns:g="urn:import:com.google.gwt.user.client.ui"
	xmlns:c="urn:import:org.pepstock.charba.client">

	<g:HTMLPanel  width="100%">
	   ....
		<c:LineChart ui:field="chart"/>
		...
	</g:HTMLPanel>
</ui:UiBinder> 
```

Into GWT component related to UIbinder definition, we could reference it as following:

```java
	...
	@UiField
	LineChart chart;
	...
```

In the java constructor you can set all options and datasets defintions needed for your project.

Programmatically, you could implement a line chart as following:

```java
	...
	LineChart chart = new LineChart();
	component.add(chart);
	...
```


## Dataset