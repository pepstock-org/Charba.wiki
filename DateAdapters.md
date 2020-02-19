Since version **3** of **Charba**, [Chart.JS](http://www.chartjs.org/) is not longer provided by the bundle artifact where there was a default date time library to use for time series.

The [Chart.JS](http://www.chartjs.org/) time scale requires both a date library and corresponding adapter to be present.

[Chart.JS](http://www.chartjs.org/) is providing the integration with 3 date libraries, that you can choose by the specific resource type:

 1. [Moment.js](https://momentjs.com/) which remains the default for **Charba**, enabled by `EmbeddedResources` or `DeferredResources` classes.
 1. [Luxon](https://moment.github.io/luxon/) which can be enabled by `LuxonEmbeddedResources` or `LuxonDeferredResources` classes. 
 1. [Date-fns](https://date-fns.org/) which can be enabled by `DatefnsEmbeddedResources` or `DatefnsDeferredResources` classes. 

# Moment.js

[Moment.js](https://momentjs.com/) is a lightweight JavaScript date library for parsing, validating, manipulating, and formatting dates.

These are the defaults that the library implements that you can change into cartesian time axis.

| Name | Default 
| ---- | ------- 
| millisecond | 'h:mm:ss.SSS a'
| second | 'h:mm:ss a' 
| minute | 'h:mm a' 
| hour | 'hA'
| day | 'MMM D' 
| week | 'll' 
| month | 'MMM YYYY' 
| quarter | '[Q]Q - YYYY' 
| year | 'YYYY' 

To see all available formats, have a look [here](https://moment.github.io/luxon/docs/manual/formatting.html) into Moment.js documentation.

# Luxon

[Luxon](https://moment.github.io/luxon/) is a powerful, modern, and friendly wrapper for Javascript dates and times. 

These are the defaults that the library implements that you can change into cartesian time axis.

| Name | Default 
| ---- | ------- 
| millisecond | 'h:mm:ss.SSS a' 
| second | 'h:mm:ss a' 
| minute | 'h:mm a' 
| hour | 'h' 
| day | 'MMM d' 
| week | 'DD' 
| month | 'MMM yyyy' 
| quarter | ''Q'q - yyyy' 
| year | 'yyyy'

To see all available formats, have a look [here](https://moment.github.io/luxon/docs/manual/formatting.html) into Luxon documentation.
 
# Datefns

[Date-fns](https://date-fns.org/) provides the most comprehensive, yet simple and consistent toolset for manipulating JavaScript dates.

These are the defaults that the library implements that you can change into cartesian time axis.

| Name | Default 
| ---- | ------- 
| millisecond | 'h:mm:ss.SSS aaaa'
| second | 'h:mm:ss aaaa'
| minute | 'h:mm aaaa'
| hour | 'ha'
| day | 'MMM d'
| week | 'pp'
| month | 'MMM yyyy'
| quarter | 'qqq - yyyy'
| year | 'yyyy'

To see all available formats, have a look [here](https://date-fns.org/v2.9.0/docs/format) into Datefns documentation.

# Using the date adapter

**Charba** enables the possibility to get a [date adapter](http://www.pepstock.org/Charba/2.8/org/pepstock/charba/client/adapters/DateAdapter.html) instance from [Chart.JS](http://www.chartjs.org/) which can provides some capabilities, like formatting, parsing and date operations.

```java
// creates it
DateAdapter adapter = ResourcesType.getClientBundle().getModule().createDateAdapter();
```

