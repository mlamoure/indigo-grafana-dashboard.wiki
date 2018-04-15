The most interesting panels in Grafana for home automation are:

* Discrete Panels
* Graph Panels
* Singlestat Panels

# Discrete Panels
**What it does**: This panel shows discrete values in a horizontal graph.  As for anything in Grafana, the date range dictates the range of data that is charted.  For Discrete Panels, this means the left to right covers the time range.  

**Good for**: Discrete panels show state transitions clearly, very nice for motion sensors, weather conditions, lights, or presence values.

**Bad for**: Numeric values like temperature

## Example Discrete panel metrics for InfluxDB / Indigo

### Single variable metric example
![](https://raw.githubusercontent.com/mlamoure/indigo-grafana-dashboard/master/wiki_images/Discrete_single_variable.png)

### Multiple device metric example
In this example, the indigo setup has motion sensors that are all commonly have the word "Motion" in them, such as "Living room motion sensor".  To show the transitions between active and inactive (motion and no motion), we can do a query that will pull all devices with "Motion" in the name.  However, if we have devices that match that pattern that we don't want to be included, we can add conditions to exclude them.

The query notion for Influx to match a pattern is: 

`field =~ /pattern/`

For more information, see "Regex matching" [here](http://docs.grafana.org/features/datasources/influxdb/#filter-data-where).

![](https://raw.githubusercontent.com/mlamoure/indigo-grafana-dashboard/master/wiki_images/discrete_multiple_device_query.png)

**Result**:
![](https://raw.githubusercontent.com/mlamoure/indigo-grafana-dashboard/master/wiki_images/discrete_multiple_device.png)

