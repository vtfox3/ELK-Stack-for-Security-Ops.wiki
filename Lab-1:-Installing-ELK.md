## Add Elastic signing key so downloaded packages can be verified. If you've already downloaded Elastic packages this isn't necessary)   
  
``` wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add - ```  
  
Install apt-transport-https package:  
```
sudo apt-get update
sudo apt-get install apt-transport-https
```  
