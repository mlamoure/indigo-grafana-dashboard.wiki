# What this plugin does
This plugin includes both InfluxDB (a time series database) and Grafana.  Previous plugins that worked to do this required steps for installation outside of Indigo.  This plugin does not, thus simplifying the installation and management.

Both InfluxDB and Grafana are within the plugin, nothing is installed outside of the plugin directory.  The plugin config asks for a location to put the Influx and Grafana data only.  This is so that your historical data and dashboards are not wiped during each plugin update.

# Configuration


_Note: The Influx Data Location can get large.  Mine is 3GB with a years worth of historical data in it._

# Migration of a previous instance of InfluxDB

