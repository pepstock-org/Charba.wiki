# My first chart

It's easy to get started with **Charba**. 

In this example, we create a bar chart with a single dataset.

```java
// sets resource type
ResourcesType.setClientBundle(EmbeddedResources.INSTANCE);

BarChart chart = new BarChart();
// for GWT widget
// BarChartWidget chart = new BarChartWidget();

chart.getOptions().setResponsive(true);
chart.getOptions().getTitle().setText("My first chart");

BarDataset dataset = chart.newDataset();
dataset.setLabel("dataset 1");

dataset.setBackgroundColor(HtmlColor.CORNFLOWER_BLUE.alpha(0.2));
dataset.setBorderColor(HtmlColor.CORNFLOWER_BLUE);
dataset.setBorderWidth(1);
dataset.setData(20, 5, 40, 35, 50, 70, 80);

chart.getData().setLabels("January", "February", "March", "April", "May", "June", "July");
chart.getData().setDatasets(dataset);

// add to DOM by Elemental 2
DomGlobal.document.body.appendChild(chart.getChartElement().as());
// add to DOM for GWT widget
// RootPanel.get().add(chart);
```

[[images/gettingStarted.png|align=center]]

# Java script resources

**Charba** is injecting java script resources, in order to have a self-consistent package without any dependencies with other configuration (for instance into HTML page of application).

Injecting java script resources, the application could be pretty big, mainly due to [Chart.JS](http://www.chartjs.org/) minified file that is more than 190 KB of size.

Therefore, since version 2.3, **Charba** forces the user to define which kind of resources must be applied to own project, before starting using **Charba**. That means before calling whatever **Charba** API, the resource to use to inject [Chart.JS](http://www.chartjs.org/) must be set, otherwise an exception will occur.

**Charba** injects also  the [Luxon](https://moment.github.io/luxon/) and the specific [adapter](https://github.com/chartjs/chartjs-adapter-luxon) in order to enable the [Chart.JS](http://www.chartjs.org/) feature to set the date time java script library to use to support time series charts.

## Embedded resources

An embedded resource contains the java script code to inject inside a specific class and, when invoked, it will inject the code into DOM tree.

There are 2 different `embedded resources` instances depending on if [Luxon](https://moment.github.io/luxon/), as date time library, has to be injected or not:

 1. **[EmbeddedResources.INSTANCE](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/resources/EmbeddedResources.html)** which injects [Chart.JS](http://www.chartjs.org/) java script file, [Luxon](https://moment.github.io/luxon/) and the specific date [adapter](https://github.com/chartjs/chartjs-adapter-luxon).
 1. **[EmbeddedResources.INSTANCE_WITHOUT_DATE_LIBRARY](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/resources/EmbeddedResources.html)** which injects [Chart.JS](http://www.chartjs.org/) java script file and the specific date [adapter](https://github.com/chartjs/chartjs-adapter-luxon). [Luxon](https://moment.github.io/luxon/) is not injected in order to leave the user to use another instance of [Luxon](https://moment.github.io/luxon/) because, for instance, it could be already in use for other purposes.

Then, before using **Charba**, you must set which kind of resources you want to use (and that's **mandatory**):

```java
// with Luxon
ResourcesType.setClientBundle(EmbeddedResources.INSTANCE);
// or without Luxon
ResourcesType.setClientBundle(EmbeddedResources.INSTANCE_WITHOUT_DATE_LIBRARY);
```

## Deferred resources (only GWT artifact)

A deferred resource contains the java script code to inject by GWT [ClientBundle](http://www.gwtproject.org/doc/latest/DevGuideClientBundle.html#TextResource) and it will be injected into DOM tree by [EntryPointStarter](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/resources/EntryPointStarter.html).

For users who wants to leverage on asynchronously loading of [Chart.JS](http://www.chartjs.org/) module, date time library and adapter or want to leverage on [GWT code splitting](http://www.gwtproject.org/doc/latest/DevGuideCodeSplitting.html), they should use the deferred resources and start using **Charba** inside the callback of successfully load of needed resources.

There are 2 different `deferred resources` instances depending on if [Luxon](https://moment.github.io/luxon/), as date time library, has to be injected or not:

 1. **[DeferredResources](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/resources/DeferredResources.html)** which defines [Chart.JS](http://www.chartjs.org/) and [Luxon](https://moment.github.io/luxon/) java script file by [ExternalTextResource](http://www.gwtproject.org/javadoc/latest/index.html?com/google/gwt/resources/client/ExternalTextResource.html), therefore loaded asynchronously with GWT application.
 1. **[DeferredResources.INSTANCE_WITHOUT_DATE_LIBRARY](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/resources/DeferredResources.html)** which defines [Chart.JS](http://www.chartjs.org/) java script file by [ExternalTextResource](http://www.gwtproject.org/javadoc/latest/index.html?com/google/gwt/resources/client/ExternalTextResource.html), therefore loaded asynchronously with GWT application. [Luxon](https://moment.github.io/luxon/) is not injected in order to leave the user to use another instance of [Luxon](https://moment.github.io/luxon/) because, for instance, it could be already in use for other purposes.

Then, before using **Charba**, you must set which kind of resources you want to use (and that's **mandatory**) by the [EntryPointStarter](https://www.pepstock.org/Charba/3.3/org/pepstock/charba/client/resources/EntryPointStarter.html), as following:

```java
GWT.runAsync(new RunAsyncCallback() {
	@Override
	public void onFailure(Throwable throwable) {
		Window.alert("Code download failed");
	}

	@Override
	public void onSuccess() {
		// with Luxon
		EntryPointStarter.run(DeferredResources.INSTANCE, new Runnable() {
		// without Luxon
		// EntryPointStarter.run(DeferredResources.INSTANCE_WITHOUT_DATE_LIBRARY, new Runnable() {
			
			@Override
			public void run() {
				// UI creation and starting point to invoke CHARBA API
			}
		});
	}
});
```

## Polyfilling your project

Starting from **Charba** version 2.x, leveraging on [JSINTEROP](http://www.gwtproject.org/doc/latest/DevGuideCodingBasicsJsInterop.html), it does not work on `Internet Explorer 11` and other aged browsers because of Javascript language implementation can not provide all methods needed to JSINTEROP.

The common solution is to apply a polyfill, which is adding the `missing pieces` without which nothing would work as expected.
Polyfills are in fact a very bad thing, as long as they are a very big thing. 

**Don't add them unless you need them.** 

The following sections will be described a couple of ways to apply a polyfill in your GWT application in order top use **Charba**. 

### Polyfilling bj `CoreJs`

Looking for a polyfill implementation, we landed on [CoreJs](https://github.com/zloirock/core-js). 

What is `core-js`?

- It is a polyfill of the JavaScript standard library, which supports:
  - The latest ECMAScript standard.
  - ECMAScript standard library proposals.
  - Some WHATWG / W3C standards (cross-platform or closely related ECMAScript).
- It is maximally modular: you can easily choose to load only the features you will be using.
- It can be used without polluting the global namespace.

It's the most universal and the most popular way to polyfill JavaScript standard library.

The following steps describe how to polyfill your application by CoreJs.

 1. **Get CoreJs**. Seeing the [CoreJs installation section](https://github.com/zloirock/core-js#installation), there is official link where you can download the last version of CoreJs. 
 1. **Add to your project**. You can save the minified CoreJs file in your project, for instance in your WAR folder, the same folder of html page.
 1. **Change your html page**. You can add the following HTML script tag in you web page, in the `head` section, before loading your application:

```html
 <head>
    ...
    <script src="corejs.min.js"></script>
    <script type="text/javascript" src="your_application/your_application.nocache.js"></script>
    ...
 </head>
```

That's all. 

### Polyfilling bj `polyfill.io`

Even if it needs a internet connection, you can leverage on [polyfill.io](https://polyfill.io/v3/).

What is `polyfill.io`?

- It's a service which accepts a request for a set of browser features and returns only the polyfills that are needed by the requesting browser. 

To activate the polyfill by `polyfill.io`, you just need to add the following HTML script tag in you web page, in the `head` section, before loading your application:

```html
 <head>
    ...
	<script src="https://polyfill.io/v3/polyfill.js?features=es5,es6,es7"></script>
	<script type="text/javascript" src="your_application/your_application.nocache.js"></script>
    ...
 </head>
```
