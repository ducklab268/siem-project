# Home Lab SIEM Project

Lightweight SIEM home lab using ELK Stack (Elasticsearch, Kibana, Filebeat) on Parrot OS.

## 🖥️ Requirements

- Parrot OS (Linux)
- Minimum 8GB RAM
- 250GB SSD
- Internet connection for downloading packages

## ⚙️ Project Structure

siem-project/
│
├── elasticsearch-8.13.0-amd64.deb
├── kibana-8.13.0-amd64.deb
├── filebeat-8.13.0-amd64.deb
├── setup.sh
├── start-siem.sh
└── README.md


## 🚀 Installation Steps

1. **Install packages manually (or using setup.sh)**  
```bash
sudo dpkg -i elasticsearch-8.13.0-amd64.deb
sudo dpkg -i kibana-8.13.0-amd64.deb
sudo dpkg -i filebeat-8.13.0-amd64.deb

Edit /etc/filebeat/filebeat.yml and set:
filebeat.inputs:
- type: log
  enabled: true
  paths:
    - /var/log/*.log

output.elasticsearch:
  hosts: ["localhost:9200"]

setup.kibana:
  host: "localhost:5601"

Open Kibana in browser: http://localhost:5601
# siem-project
