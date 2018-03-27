# What this plugin does
This plugin builds a time-series dashboard for Indigo (indigodomo.com) home automation software.  It uses two components to make this happen: a time series database called InfluxDB, and a data visualization tool called Grafana.

This plugin includes both InfluxDB and Grafana within it.  Previous plugins that worked to do this required steps for installation outside of Indigo.  This plugin does not, thus simplifying the installation and management.

Both InfluxDB and Grafana are included within the plugin, nothing is installed outside of the plugin directory.  The plugin config asks for a location to put the Influx and Grafana data only.  This is so that your historical data and dashboards are not wiped during each plugin update.

# Configuration

1. Install the latest version of the plugin through the releases page:
1. 

_Note: The Influx Data Location can get large.  Mine is 3GB with a years worth of historical data in it._


# Migration of a previous instance of InfluxDB

# Security
When using the built-in InfluxDB and Grafana servers, the plugin manages the configuration file for these servers.

* InfluxDB: Influx does not support binding to the local machine, so the server is open on the network.  The plugin does set the "auth-enabled" flag to true.  An administrator account is created using the login / password supplied in the plugin configuration.  HTTPS is not enabled.

* Grafana: Like InfluxDB, Grafana is open to access outside of the local machine.  The default admin account for Grafana is admin/admin.  As the configuration instructions explain, you should change this once you log into your Grafana instance for the first time.  These configuration changes are stored in your Grafana Data directory and should persist even if you upgrade the plugin.

# Included dependencies

* InfluxDB Server: 1.5.1
* Grafana Server: 5.0.3
* Influx Python Client: 5.0.0 


