# Requirements

**Charba** is built on JDK 7 and [Google Web toolkit](http://www.gwtproject.org/) version 2.8.2 (tested also with GWT 2.7.0) to be able that all developers could use it, without the limitation to use last versions of java and [Google Web toolkit](http://www.gwtproject.org/).

**Charba** has got embedded [Chart.JS](http://www.chartjs.org/), currently the bundle distribution (with moment.js for time series) and the [version 2.7.1](https://github.com/chartjs/Chart.js/releases/tag/v2.7.1).

Building
--------

To build **Charba**, you can check out the project and to run [Ant build.xml](https://github.com/pepstock-org/Charba/blob/master/build.xml).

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
    <version>1.2</version>
</dependency>
```

If you are using [Apache Ivy](http://ant.apache.org/ivy/):

```xml
<dependency org="org.pepstock" name="charba" rev="1.2"/>
```

If you are using [Gradle](https://gradle.org/):

```json
compile group: 'org.pepstock', name: 'charba', version: '1.2'
```

To install in your GWT project, you must the following configuration into your GWT project module configuration:

```xml
...
    <inherits name="org.pepstock.charba.Charba"/>
...
```