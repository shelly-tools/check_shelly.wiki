# Installation
check_shelly is written in PHP, all you need is to place the script within the sites monitoring plugins directory and make it executable.

Download via

`sudo su -c 'curl https://raw.githubusercontent.com/shelly-tools/check_shelly/master/check_shelly >/opt/omd/sites/monitorng/local/lib/monitoring-plugins/check_shelly'`

Now we change ownership and make it executable

`sudo chmod +x /opt/omd/sites/monitoring/local/lib/monitoring-plugins/check_shelly`

`sudo chown monitoring:monitoring /opt/omd/sites/monitoring/local/lib/monitoring-plugins/check_shelly`


