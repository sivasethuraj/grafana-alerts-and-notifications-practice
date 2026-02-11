# Grafana
- Welcome to the Grafana Basics Course
In this course, you will learn the fundamentals of Grafana, a powerful open-source platform for visualizing and analyzing data.

*What is Grafana?*  
- Grafana is a leading data visualization and monitoring tool that allows you to create interactive dashboards and graphs to gain insights from your data. It supports a wide range of data sources, including databases, cloud services, and time series databases like Prometheus and InfluxDB.

## Course Overview
Throughout this course, you will learn the following:

- How to install Grafana on your local machine or server.
The basics of configuring Grafana and connecting it to a data source such as Prometheus.
Creating a basic dashboard to visualize your data.
By the end of this course, you will have a solid understanding of Grafana and be able to create your own monitoring dashboard to gain valuable insights from your data.

> ### Step 1: Collecting Metrics
- Before we can start visualizing our data, we need to collect some metrics. The easiest todo this is by collecting our virtiual enviroments system metrics. To do this we will use Node Exporter and Prometheus. Lets break down each of these components and we can install them within our virtual enviroment.

## Node Exporter
Node Exporter is a Prometheus exporter for hardware and OS metrics exposed by *nix kernels, written in Go with pluggable metric collectors. It allows for the collection of hardware and OS metrics and is a great way to collect system metrics for your virtual enviroment. Lets install Node Exporter on our virtual enviroment:

Download the latest version of Node Exporter from the Prometheus download page.

```sh 
wget https://github.com/prometheus/node_exporter/releases/download/v1.7.0/node_exporter-1.7.0.linux-amd64.tar.gz
# Extract the tarball and navigate to the extracted directory. Move to bin directory.

tar -xvf node_exporter-1.7.0.linux-amd64.tar.gz && cd node_exporter-1.7.0.linux-amd64 && sudo cp node_exporter /usr/local/bin
#Lets turn Node Exporter into a service (we will do the hard work for you).

sudo useradd -rs /bin/false node_exporter && echo -e "[Unit]\nDescription=Node Exporter\nAfter=network.target\n\n[Service]\nUser=node_exporter\nGroup=node_exporter\nType=simple\nExecStart=/usr/local/bin/node_exporter\n\n[Install]\nWantedBy=multi-user.target" | sudo tee /etc/systemd/system/node_exporter.service > /dev/null && sudo systemctl daemon-reload && sudo systemctl start node_exporter
#Lets finaly check if Node Exporter is running by visiting the following URL in your browser: http://localhost:9100. If you see a page with a bunch of metrics, then Node Exporter is running correctly.
```
## Prometheus
Prometheus is a monitoring and alerting toolkit that is designed for reliability, scalability, and maintainability. It is a powerful tool for collecting and querying metrics and is a great way to store the metrics collected by Node Exporter. Lets install Prometheus on our virtual enviroment:

Download the latest version of Prometheus from the Prometheus download page.

```sh 
wget https://github.com/prometheus/prometheus/releases/download/v2.50.1/prometheus-2.50.1.linux-amd64.tar.gz

# Extract the tarball and navigate to the extracted directory. Move to bin directory.
tar -xvf prometheus-2.50.1.linux-amd64.tar.gz && cd prometheus-2.50.1.linux-amd64 && sudo cp prometheus /usr/local/bin

# Lets turn Prometheus into a service (we will do the hard work for you).
sudo useradd -rs /bin/false prometheus && sudo mkdir /etc/prometheus /var/lib/prometheus && sudo cp prometheus.yml /etc/prometheus/prometheus.yml && sudo cp -r consoles/ console_libraries/ /etc/prometheus/ && sudo chown -R prometheus:prometheus /etc/prometheus /var/lib/prometheus && echo -e "[Unit]\nDescription=Prometheus\nAfter=network.target\n\n[Service]\nUser=prometheus\nGroup=prometheus\nType=simple\nExecStart=/usr/local/bin/prometheus --config.file=/etc/prometheus/prometheus.yml --storage.tsdb.path=/var/lib/prometheus --web.console.templates=/etc/prometheus/consoles --web.console.libraries=/etc/prometheus/console_libraries\n\n[Install]\nWantedBy=multi-user.target" | sudo tee /etc/systemd/system/prometheus.service > /dev/null && sudo systemctl daemon-reload && sudo systemctl start prometheus
```
Lets finally add the Node Exporter as a target to Prometheus. Here is what the prometheus.yml file should look like:
```yaml
    # my global config
global:
    scrape_interval: 5s # Set the scrape interval to every 15 seconds. Default is every 1 minute.
    evaluation_interval: 5s # Evaluate rules every 15 seconds. The default is every 1 minute.
    # scrape_timeout is set to the global default (10s).

    # Alertmanager configuration
    alerting:
    alertmanagers:
        - static_configs:
            - targets:
            # - alertmanager:9093

    # Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
    rule_files:
    # - "first_rules.yml"
    # - "second_rules.yml"

    # A scrape configuration containing exactly one endpoint to scrape:
    scrape_configs:
    # The job name is added as a label `job=<job_name>` <span class='kc-markdown-code-copy'></span> to any timeseries scraped from this config.
    - job_name: "Node Exporter"

        # metrics_path defaults to '/metrics'
        # scheme defaults to 'http'.

        static_configs:
        - targets: ["0.0.0.0:9100"]
```
We will copy this file to the ```/etc/prometheus``` directory and restart the prometheus service.

```sh
sudo cp /education/prometheus.yml /etc/prometheus/prometheus.yml && sudo systemctl restart prometheus
```
Lets finaly check if Prometheus is running by visiting the following URL in your browser: http://localhost:9090. If you see a page with a graph, then Prometheus is running correctly.


> ### Step 2: Installing Grafana
In this step, we will install Grafana on within our virtual environment. Grafana is an open-source platform for monitoring and observability that allows you to create, explore, and share dashboards and data visualizations.

Installing Grafana
Lets install Grafana via apt install.
```sh
sudo apt-get install -y apt-transport-https software-properties-common wget &&
sudo mkdir -p /etc/apt/keyrings/ &&
wget -q -O - https://apt.grafana.com/gpg.key | gpg --dearmor | sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null &&
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" | sudo tee -a /etc/apt/sources.list.d/grafana.list &&
sudo apt-get update && sudo apt-get install -y grafana

#Lets make sure our Grafana service is running.
sudo systemctl start grafana-server && sudo systemctl status grafana-server
```

We should now be able to access Grafana by visiting the following URL in your browser: http://localhost:3000. If you see a page with a login prompt, then Grafana is running correctly.


> ### Step 3: Provisioning our Prometheus datasource
Now that we have our Grafana and Prometheus services running, we need to configure Grafana to use Prometheus as a data source. This will allow us to visualize the metrics collected by Prometheus in Grafana. We will show you two methods to do this: using the Grafana UI and using a provisioning file.


> Method 1: Using the Grafana UI

Open your browser and go to the Grafana UI by clicking on the following link: http://localhost:3000

Sign in with the following credentials:

**Username: admin  
Password: admin**  
Once logged in, open the left hand side menu, then click on Connections -> Data Sources. data_sources.png

Click on the Add data source button.

Select Prometheus from the list of data sources. data_sources_list.png

In the Connection section, set the following fields:

Prometheus server URL: http://localhost:9090
Click on the Save & Test button to save the data source and test the connection to Prometheus. save_and_test.png

You have now successfully configured Grafana to use Prometheus as a data source. You can now start creating dashboards to visualize the metrics collected by Prometheus.

You have now successfully configured Grafana to use Prometheus as a data source using a provisioning file. You can now start creating dashboards to visualize the metrics collected by Prometheus.

> ![promotheus ui](image-6.png)

> ![Node exporter ui](image-5.png)  

> ![Grafana login](image-4.png)  

> ![Grafana UI](image-3.png)  

> ![alt text](image-2.png)  

> ![Data source promotheus](image-1.png)

> ![Dash board](image.png)

> ![Dash board](image-7.png)
