# Requirements

**Charba** is built on JDK 8 and [Google Web toolkit](http://www.gwtproject.org/) version 2.8.2.

**Charba** is now leveraging on [JSINTEROP](http://www.gwtproject.org/doc/latest/DevGuideCodingBasicsJsInterop.html) method to integrate java script objects and then it needs of [jsinterop-annotations](https://github.com/gwtproject/gwt/tree/master/user/src/jsinterop/annotations), version 1.0.2 to be built.

**Charba** has got embedded [Chart.JS](http://www.chartjs.org/), currently the bundle distribution (with moment.js for time series) and the [version 2.7.3](https://github.com/chartjs/Chart.js/releases/tag/v2.7.3).

**Charba** has got embedded [DataLabels](https://github.com/chartjs/chartjs-plugin-datalabels), currently the [version 0.5.0](https://github.com/chartjs/chartjs-plugin-datalabels/releases/tag/v0.5.0).

**Charba** has got embedded [Labels](https://github.com/emn178/chartjs-plugin-labels), currently the [version 1.1.0](https://github.com/emn178/chartjs-plugin-labels/releases/tag/v1.1.0).

See here the license and versions matrix.

| Component | Version | License
| --------- | ------- | -------
| [Google Web toolkit](http://www.gwtproject.org/) | [2.8.2](https://github.com/gwtproject/gwt/releases/tag/2.8.2) | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)
| [jsinterop-annotations](https://github.com/gwtproject/gwt/tree/master/user/src/jsinterop/annotations) | 1.0.2 | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)
| [Chart.JS](http://www.chartjs.org/) | [2.7.3](https://github.com/chartjs/Chart.js/releases/tag/v2.7.3) | [MIT](https://raw.githubusercontent.com/chartjs/Chart.js/v2.7.3/LICENSE.md)
| [DataLabels](https://github.com/chartjs/chartjs-plugin-datalabels) | [0.5.0](https://github.com/chartjs/chartjs-plugin-datalabels/releases/tag/v0.5.0) | [MIT](https://raw.githubusercontent.com/chartjs/chartjs-plugin-datalabels/v0.5.0/LICENSE.md)
| [Labels](https://github.com/emn178/chartjs-plugin-labels) | [1.1.0](https://github.com/emn178/chartjs-plugin-labels/releases/tag/v1.1.0) | [MIT](https://raw.githubusercontent.com/emn178/chartjs-plugin-labels/v1.1.0/LICENSE.txt)

Building
--------

To build **Charba**, you can check out the project and to run [Ant build.xml](https://github.com/pepstock-org/Charba/blob/2.0/build.xml).

It creates a `charba.[version.release].jar` file into `dist` folder, ready to be included into your project.

Installation
------------

Currently **Charba** is available on [MVN repository](https://mvnrepository.com/artifact/org.pepstock/charba).

It will be available also on [GitHub release](https://github.com/pepstock-org/Charba/releases).

If you are using [Apache Maven](https://maven.apache.org/):

```xml
<dependency>
    <groupId>org.pepstock</groupId>
    <artifactId>charba</artifactId>
    <version>2.0</version>
</dependency>
```

If you are using [Apache Ivy](http://ant.apache.org/ivy/):

```xml
<dependency org="org.pepstock" name="charba" rev="2.0"/>
```

If you are using [Gradle](https://gradle.org/):

```json
compile group: 'org.pepstock', name: 'charba', version: '2.0'
```

To install in your GWT project, you must the following configuration into your GWT project module configuration:

```xml
...
    <inherits name="org.pepstock.charba.Charba"/>
...
```

**Charba** is now leveraging on [JSINTEROP](http://www.gwtproject.org/doc/latest/DevGuideCodingBasicsJsInterop.html).

As the name suggests, JsInterop is a way of interoperating Java with JavaScript. It offers a better way of communication between the two using annotations instead of having to write java script in your classes (using JSNI).

**Pay attention** that GWT compiler (you are using for your project) requires `-generateJsInteropExports` to be passed.


