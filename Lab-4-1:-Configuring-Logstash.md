**Reference**
---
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
