## What, Why, where ?
**What:**  
Prometheus is an open-source monitoring and alerting tool designed to collect and store metrics from applications and infrastructure.
time-series metrics
pull based 

**Why:**  
It’s used to track performance, uptime, and other key metrics, providing insights for system reliability and alerting on issues before they escalate.

**Where:**  
Prometheus is commonly used in cloud-native environments, especially with Kubernetes, for monitoring applications, servers, databases, and networks. It's popular in SRE, DevOps, and infrastructure monitoring.

## Why can't i just use a CMD terminal to get all those information?

While you can use a command-line terminal to gather system information, Prometheus provides several advantages over manual or script-based methods:

1. **Automation:** Prometheus automatically collects metrics at regular intervals without manual intervention.
2. **Historical Data:** It stores time-series data, allowing you to analyze trends and patterns over time.
3. **Alerting:** Prometheus integrates with Alertmanager to notify you of issues (e.g., threshold breaches) in real time.
4. **Scalability:** It can handle monitoring for large-scale, distributed systems across many nodes and services.
5. **Visualization:** Prometheus integrates with tools like Grafana for easy metric visualization, making complex data more accessible.
6. **Multi-source Integration:** It can scrape data from various sources (apps, databases, networks) in a uniform format.

Using a terminal provides real-time data, but lacks the automation, historical tracking, alerting, and scalability features essential for managing complex systems.


# Course Pluralsight : Getting Started with Prometheus
Topic : 
1. Understanding how it works
2. Running and configuring 
3. Querying Metrics with PromQL

## Understanding how it works  [https://medium.com/@tech_18484/understand-prometheus-architecture-1ab83afd53b8]

![image](https://github.com/user-attachments/assets/680dc733-f78a-41ef-bafe-7916699d58e2)
![image](https://github.com/user-attachments/assets/ec920a5f-792f-42de-85c8-782d31c3bc1d)
Keywords: Node exporter , HTTP Server  ,Time Series DataBase(TSDB)


Prometheus architecture:
1. Prometheus Server:
1.1 Data retrieval worker 
1.2 Time Series DataBase(TSDB) This database is just where we store all the metrics
1.3 HTTP Server : HTTP server is just there to allow us to retrieve the data stored in the database.







![image](https://github.com/user-attachments/assets/88b0c58b-4e39-4a77-bdc9-42f6a93b9942)
It can fetch data from 
- Websites on window
- Batch process on linux
- Windows server
- Linux servers
