# TBD

 

#### NoSelectedDatasetTicksCallback implementation

Charba is provising common implementation for tick callback to format the number of ticks in case of all datasets are hidden, to avoid the annoying standard format of double.

The class is named [NoSelectedDatasetTicksCallback](https://github.com/pepstock-org/Charba/tree/jsinterop/src/org/pepstock/charba/client/callbacks/impl/NoSelectedDatasetTicksCallback.java) into package `org.pepstock.charba.client.callbacks.impl`.

To set the callback, you can set an instance to the axis options, as following:

```java

axis.getTicks().setCallback(new NoSelectedDatasetTicksCallback());

```