The most interesting panels in Grafana for home automation are:

* Discrete Panels
* Graph Panels
* Singlestat Panels

# Discrete Panels
**What it does**: This panel shows discrete values in a horizontal graph.  As for anything in Grafana, the date range dictates the range of data that is charted.  For Discrete Panels, this means the left to right covers the time range.  

**Good for**: Discrete panels show state transitions clearly, very nice for motion sensors, weather conditions, lights, or presence values.

**Bad for**: Numeric values like temperature

## Example queries for InfluxDB / Indigo

### Boolean variable query
![](https://raw.githubusercontent.com/mlamoure/indigo-grafana-dashboard/master/wiki_images/Discrete_single_variable.png)