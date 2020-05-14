If you want to filter your events, use the "trigger" and "filter" properties.

* If trigger is set to _**always**_, all events will be outputed.

* If trigger is set to _**match**_, only events with the filter content in the summary property will be outputed.

* If trigger is set to **_no match_**, only events without the filter content in the summary property will be outputed.

The following example shows the usage of _**match**_. The first output was with filter "test". As you see, only events with "test" and "test2" are in the output payload. If you set filter to "test2", only events with the summary "test2" are in the payload.

![](https://github.com/naimo84/node-red-contrib-ical-events/raw/master/examples/filter.png)
