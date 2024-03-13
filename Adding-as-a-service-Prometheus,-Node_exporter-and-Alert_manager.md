##Adding as service

https://www.cherryservers.com/blog/install-prometheus-ubuntu

https://jaanhio.me/blog/linux-node-exporter-setup/


### Adding prometheus as service

```
sudo groupadd --system prometheus
sudo useradd -s /sbin/nologin --system -g prometheus prometheus
```
```
sudo mkdir /etc/prometheus
sudo mkdir /var/lib/prometheus
```
```
sudo cp prometheus /usr/local/bin
sudo cp promtool /usr/local/bin
sudo chown prometheus:prometheus /usr/local/bin/prometheus
sudo chown prometheus:prometheus /usr/local/bin/promtool
```
```
sudo cp -r consoles /etc/prometheus
sudo cp -r console_libraries /etc/prometheus
sudo cp prometheus.yml /etc/prometheus
```
`
sudo nano /etc/systemd/system/prometheus.service
`
```
[Unit]
Description=Prometheus
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
    --config.file /etc/prometheus/prometheus.yml \
    --storage.tsdb.path /var/lib/prometheus/ \
    --web.console.templates=/etc/prometheus/consoles \
    --web.console.libraries=/etc/prometheus/console_libraries

[Install]
WantedBy=multi-user.target
```

```
sudo systemctl daemon-reload
sudo systemctl enable prometheus
sudo systemctl start prometheus
sudo systemctl status prometheus
```

### Adding node_exporter as a service.
http://172.25.1.210:9100/metrics
```
sudo cp node_exporter /usr/local/bin/
sudo chown prometheus:prometheus /usr/local/bin/node_exporter
```
```
sudo nano /etc/systemd/system/node_exporter.service
```
```
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/node_exporter --collector.systemd

[Install]
WantedBy=multi-user.target
```
```
sudo systemctl daemon-reload
sudo systemctl start node_exporter
sudo systemctl status node_exporter
```


### Adding Alertmanager as a service

```
sudo mkdir /etc/alertmanager/
sudo mkdir /var/lib/alertmanager
sudo chown  prometheus:prometheus /etc/alertmanager
sudo chown  prometheus:prometheus /var/lib/alertmanager
```
```
sudo cp alertmanager /usr/bin/
sudo cp amtool /usr/bin/
sudo cp alertmanager.yml /etc/alertmanager/alertmanager.yml
sudo chown prometheus:prometheus /usr/bin/alertmanager
sudo chown prometheus:prometheus /usr/bin/amtool
sudo chown prometheus:prometheus /etc/alertmanager/alertmanager.yml
```

### Alertmanager service file
```
sudo vi/usr/lib/systemd/system/alertmanager.service
```
```
[Unit]
Description=AlertManager
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/bin/alertmanager \
  --config.file /etc/alertmanager/alertmanager.yml \
  --storage.path /var/lib/alertmanager/
	
[Install]
WantedBy=multi-user.target
```

Change mode of the alertmanager.service file
`
sudo chmod 664 /usr/lib/systemd/system/alertmanager.service
`
 ```
sudo systemctl daemon-reload
sudo systemctl start alertmanager
sudo systemctl enable alertmanager.service
sudo systemctl status alertmanager
```

http://<alertmanager-ip>:9093

Verify all the three service are up and running

For more details see ps(1).
abhishek@monitoring:~$ ps -u prometheus
    PID TTY          TIME CMD
 206449 ?        04:43:10 node_exporter
1291186 ?        00:23:25 prometheus
2637083 ?        00:00:00 alertmanager