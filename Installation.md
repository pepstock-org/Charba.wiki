# Requirements

**Charba** is built on JDK 7 and [Google Web toolkit](http://www.gwtproject.org/) version 2.7.0 to be able that all developers could use it, without the limitation to use last versions of java and [Google Web toolkit](http://www.gwtproject.org/).

**Charba** has got embedded [Chart.JS](http://www.chartjs.org/), currently the bundle distribution (with moment.js for time series) and the [version 2.7.1](https://github.com/chartjs/Chart.js/releases/tag/v2.7.1).

# Installation

Currently **Charba** is available on [MVN repository](https://mvnrepository.com/artifact/org.pepstock/charba), but is not the final version, it's a pre-release.

It will be soon available also on [GitHub release](https://github.com/pepstock-org/Charba/releases).

To install in your GWT project, you must the following configuration into your GWT project module configuration:

```xml
...
    <inherits name="org.pepstock.charba.Charba"/>
...
```