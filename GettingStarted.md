# Getting Started

**Charba** is injecting java script resources, by [ClientBundle](http://www.gwtproject.org/doc/latest/DevGuideClientBundle.html#TextResource) in order to have a self-consistent package without any dependencies with other configuration (for instance into HTML page of GWT application).

Injecting java script resources, the GWT application could be pretty big, mainly due to [Chart.JS](http://www.chartjs.org/) minified file that is more than 200 KB of size.

Therefore, since version 2.3, **Charba** forces the user to define which kind of resources must be applied to GWT project, before starting using **Charba**. That means before calling whatever **Charba** API, the resource to use to inject [Chart.JS](http://www.chartjs.org/) must be set, otherwise an exception will occur.

**Charba** provides 2 objects, where [Chart.JS](http://www.chartjs.org/) module are defined in different way:

 1. **[EmbeddedResources](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/resources/EmbeddedResources.html)** where [Chart.JS](http://www.chartjs.org/) java script file is defined by [TextResource](http://www.gwtproject.org/javadoc/latest/index.html?com/google/gwt/resources/client/TextResource.html), therefore loaded synchronously with GWT application
 1. **[DeferredResources](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/resources/DeferredResources.html)** where [Chart.JS](http://www.chartjs.org/) java script file is defined by [ExternalTextResource](http://www.gwtproject.org/javadoc/latest/index.html?com/google/gwt/resources/client/ExternalTextResource.html), therefore loaded asynchronously with GWT application

Then, before using **Charba**, you must set which kind of resources you want to use (and that's **mandatory**):

```java
ResourcesType.setClientBundle(EmbeddedResources.INSTANCE);
// or
ResourcesType.setClientBundle(DeferredResources.INSTANCE);
```

Setting the embedded one, nothing change comparing with previous versions of **Charba**.

For users who wants to leverage on asynchronously loading of [Chart.JS](http://www.chartjs.org/) module or want to leverage on [GWT code splitting](http://www.gwtproject.org/doc/latest/DevGuideCodeSplitting.html), they should use the deferred resources and start using **Charba** inside the callback of successfully load of [Chart.JS](http://www.chartjs.org/).

To help the users who want to use the deferred resources, **Charba** provides an utility, [EntryPointStarter](http://www.pepstock.org/Charba/2.7/org/pepstock/charba/client/resources/EntryPointStarter.html) which waits the callback for you. The following is an example related to GWT code splitting:

```java
GWT.runAsync(new RunAsyncCallback() {
	@Override
	public void onFailure(Throwable throwable) {
		Window.alert("Code download failed");
	}

	@Override
	public void onSuccess() {
		EntryPointStarter.run(new Runnable() {
			
			@Override
			public void run() {
				// UI cretion and starting point to invoke CHARBA API
			}
		});
	}
});
```

## Polyfilling your GWT project

Starting from **Charba** version 2.x, leveraging on [JSINTEROP](http://www.gwtproject.org/doc/latest/DevGuideCodingBasicsJsInterop.html), it does not work on `Internet Explorer 11` and other aged browser because of Javascript lanaguage implementation can not provide all methods needed for **Charba** and JSINTEROP.

The common solution is to apply a polyfill, which is adding the “missing pieces” without which nothing would work as expected.
Polyfills are in fact a very bad thing, as long as they are a very big thing. Don't add them unless you need them. 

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

The following steps describe how to polyfill you GWT application by CoreJs.

 1. **Get CoreJs**. Seeing the [CoreJs installation section](https://github.com/zloirock/core-js#installation), there is [this official link](https://unpkg.com/core-js-bundle@3.6.1/minified.js), for last version 3.6.1, where you can download CoreJs. 
 1. **Add to your project**. You can save the minified CoreJs file in your project, for instance in your WAR folder, the same folder of GWT html page.
 1. **Change your html page**. You can add the following HTML script tag in you web page, in the `head` section, before loading your GWT application:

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

To activate the polyfill by `polyfill.io`, you just need to add the following HTML script tag in you web page, in the `head` section, before loading your GWT application:

```html
 <head>
    ...
	<script src="https://polyfill.io/v3/polyfill.js?features=es5,es6,es7"></script>
	<script type="text/javascript" src="your_application/your_application.nocache.js"></script>
    ...
 </head>
```

