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
  * ``` cd /home/_user_ ```