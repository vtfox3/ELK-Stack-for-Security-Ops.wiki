## Lab Prep
* stop filebeat, metricbeat, and logstash ``` sudo systemctl stop [service] ```

## Configuring a basic pipeline:
```
cd /usr/share/logstash
bin/logstash -e 'input { stdin { } } output { stdout{} }'
```
after logstash starts enter "hello world" 

---

## Basic file parsing with logstash
* download sample data for testing: 
  * ``` cd ~ ```
  * wget https://download.elastic.co/demos/logstash/gettingstarted/logstash-tutorial.log.gz
  * gunzip logstash-tutorial.log.gz
 
* traverse to /usr/share/logstash and create a new file named ``` first-pipeline.conf ```
* import the following into this file:
```
input {
    beats {
        port => "5044"
    }
}
# The filter part of this file is commented out to indicate that it is
# optional.
# filter {
#
# }
output {
    stdout { codec => rubydebug }
}
```
* verify the config by running: ``` bin/logstash -f first-pipeline.conf --config.test_and_exit ```

---

## Configure filebeat to send test log to logstash:
in a new terminal make a new file in /etc/filebeat called ``` test-filebeat.yml ```
* inside this file
```
filebeat.inputs:
- type: log
  paths:
    - /path/to/file/logstash-tutorial.log  (Links to an external site.)
output.logstash:
  hosts: ["your_server_IP:5044"]
```

---

## Start logstash and filebeat and parse the test log
* from logstash terminal:
```
bin/logstash -f first-pipeline.conf --config.reload.automatic
```
* from filebeat terminal enter:
```
sudo ./filebeat -e -c test-filebeat.yml -d "publish"
```
[Reference](https://www.elastic.co/guide/en/beats/filebeat/current/filebeat-installation-configuration.html) I ran into an issue where ``` ./filebeat ``` wasn't working, as the command could not be found. Something had gone wrong with my filebeat installation so I copied my filebeat.yml file into the new filebeat folder