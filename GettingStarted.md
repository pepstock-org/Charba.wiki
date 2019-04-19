# Getting Started

**Charba** is injecting java script resources, by [ClientBundle](http://www.gwtproject.org/doc/latest/DevGuideClientBundle.html#TextResource) in order to have a self-consistent package without any dependencies with other configuration (for instance into HTML page of GWT application).

Injecting java script resources, the GWT application could be pretty big, mainly due to [Chart.JS](http://www.chartjs.org/) minified file that is more than 200 KB of size.

Therefore, since version 2.3, **Charba** forces the user to define which kind of resources must be applied to GWT project, before starting using **Charba**. That means before calling whatever **Charba** API, the resource to use to inject [Chart.JS](http://www.chartjs.org/) must be set, otherwise an exception will occur.

**Charba** provides 2 objects, where [Chart.JS](http://www.chartjs.org/) module are defined in different way:

 1. **[EmbeddedResources](http://www.pepstock.org/Charba/2.4/org/pepstock/charba/client/resources/EmbeddedResources.html)** where [Chart.JS](http://www.chartjs.org/) java script file is defined by [TextResource](http://www.gwtproject.org/javadoc/latest/index.html?com/google/gwt/resources/client/TextResource.html), therefore loaded synchronously with GWT application
 1. **[DeferredResources](http://www.pepstock.org/Charba/2.4/org/pepstock/charba/client/resources/DeferredResources.html)** where [Chart.JS](http://www.chartjs.org/) java script file is defined by [ExternalTextResource](http://www.gwtproject.org/javadoc/latest/index.html?com/google/gwt/resources/client/ExternalTextResource.html), therefore loaded asynchronously with GWT application

Then, before using **Charba**, you must set which kind of resources you want to use (and that's **mandatory**):

```java
ResourcesType.setClientBundle(EmbeddedResources.INSTANCE);
// or
ResourcesType.setClientBundle(DeferredResources.INSTANCE);
```

Setting the embedded one, nothing change comparing with previous versions of **Charba**.

For users who wants to leverage on asynchronously loading of [Chart.JS](http://www.chartjs.org/) module or want to leverage on [GWT code splitting](http://www.gwtproject.org/doc/latest/DevGuideCodeSplitting.html), they should use the deferred resources and start using **Charba** inside the callback of successfully load of [Chart.JS](http://www.chartjs.org/).

To help the users who want to use the deferred resources, **Charba** provides an utility, [EntryPointStarter](http://www.pepstock.org/Charba/2.4/org/pepstock/charba/client/resources/EntryPointStarter.html) which waits the callback for you. The following is an example related to GWT code splitting:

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
