## Downloading Elastic:
* Add Elastic signing key so downloaded packages can be verified. If you've already downloaded Elastic packages this isn't necessary)   
  
``` wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add - ```  
  
* Install apt-transport-https package:  
```
sudo apt-get update
sudo apt-get install apt-transport-https
```  
* Add repository definition
```
echo "deb https://artifacts.elastic.co/packages/7.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-7.x.list
```
* Install a version of elasticsearch that contains only Apache 2.0 features 
```
echo "deb https://artifacts.elastic.co/packages/oss-7.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-7.x.list
```
* Update repositories and install Elasticsearch
```
sudo apt-get update
sudo apt-get install elasticsearch
```
* Bind elasticsearch to local IP ``` sudo vim /etc/elasticsearch/elasticsearch.yml
```
# the following should be updated/uncommented/added to the Network section.  For <PrivateIP> use the IP of your VM
network.host: "<PrivateIP>"
http.port:9200
cluster.initial_master_nodes: ["<PrivateIP>"]
```
## Run Elasticsearch:
```
sudo service elasticsearch start
```
## Test that everything is working
```
curl http://(ip):9200
```
---
## Installing logstash
```
sudo apt-get install default-jre
```
* verify java is installed
```
java -version
```
* Install logstash
```
sudo apt-get install logstash
```
---
## Installing Kibana
```
sudo apt-get install kibana
```
* edit /etc/kibana/kibana.yml and change the following
```
server.port: 5601
server.host: '<YourPrivateIP>'
elasticsearch.hosts: ["http://<YourPrivateIP>:9200"]
```
* Start kibana
```
sudo service kibana start
```
### Open Kibana in your browser by going to _http://<YourPrivateIP>:5601_
---





