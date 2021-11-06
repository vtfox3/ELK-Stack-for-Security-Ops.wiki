## Configure Filebeat
1. install filebeat ``` sudo apt-get filebeat ```
2. edit filebeat.yml ``` sudo vim /etc/filebeat/filebeat.yml ```
* update the kibana and output sections with the correct info for your kibana and elasticsearch instances
3. show supported modules ```sudo filebeat modules list```
4. enable modules 
* ``` sudo filebeat modules enable apache ```
* ``` sudo filebeat modules enable system ```
5. ``` sudo filebeat setup -e ```
## Starting filebeat
* ensure elasticsearch logstash and kibana are running
1. start filebeat
* ``` sudo service filebeat start ```
2. in kibana click discover tab and select the predefined "filebeat-*" index pattern 
3. click dashboard and find a dashbaord relevant to apache 
4. find a dashboard relevant to system 




