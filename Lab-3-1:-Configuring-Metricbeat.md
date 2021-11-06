## Lab Prep:
1. install apache2 
```
sudo install apache2
sudo systemctl start apache2
```
* browse to your server on port 80 - you should see the default Apache page

2. check date/time on ubuntu server ``` timedatectl ```
3. ```sudo metricbeat version``` to ensure metricbeat is installed
## Configure metricbeat
1. metricbeat config file is metricbeat.yml 
```
sudo vim /etc/metricbeat/metricbeat.yml
```
* in the kibana section uncomment hosts - change localhost to ip of your elk server
* in the output section change localhost to the ip of your elk server
2. display supported modules
* ``` sudo metricbeat modules list```
* enable apache ``` sudo metricbeat modules enable apache ```
3. show config info ``` sudo metricbeat test config -e ```
4. use metricbeat setup command to load recommended index template
* ```sudo metricbeat setup -e```
## Start metricbeat
1. make sure elasticsearch, logstash, and kibana are running
* ``` systemctl status <service>
2. start metricbeat
* ``` sudo service metricbeat start ```
3. click discover in kibana, select predefined "metricbeat-*" index pattern

