
# SRE Overview and Key Concepts

## Site Reliability Engineering (SRE)

**Site Reliability Engineering (SRE)** 
Engineers design continuous  Monitoring infrastructure for systems/ website/applications and respond to incidents and improve systems to prevent future issues. They Automate these processes for efficiency . The main goals are to create scalable and highly reliable software systems.

practices and principles to ensure  scalability , availability , and Reliability of large complex infra .

Dev Team : Build the system 
SRE Team: Manages the system

How SRE is different from other profiles like DevOps 
What is Toil : mundane , repetitive and low value Tasks which can be automated by using tools
Service Levels: SLO [obj], SLI [track objective]
On-call with SRE 


### Primary Responsibilities:
- **Availability:** Ensuring that services are available and functioning correctly.
- **Latency:** Reducing the time it takes for a system to respond.
- **Performance:** Improving system performance and ensuring that systems can handle the required load.
- **Efficiency:** Optimizing resource usage to ensure that systems run efficiently.
- **Change Management:** Implementing and managing changes to the system in a controlled and effective manner.
- **Monitoring:** Setting up comprehensive monitoring to detect and resolve issues proactively.
- **Emergency Response:** Responding to incidents and outages to restore service quickly.

## Key Concepts

### Service Level Indicator (SLI):
A metric that measures the performance of a service. Examples include latency, error rate, throughput, and availability.

### Service Level Objective (SLO):
A target value or range of values for an SLI. For example, an SLO might specify that the latency of a service should be less than 100 milliseconds 99.9% of the time.

### Service Level Agreement (SLA):
A formal agreement between a service provider and a customer that specifies the performance standards the provider is expected to meet. SLAs often include SLOs as well as penalties for failing to meet those objectives.

### Error Budget:
The amount of acceptable downtime or errors for a service, calculated as 1 minus the SLO. It provides a balance between innovation and reliability by allowing a certain amount of risk.

## Tools Used by SREs

### Monitoring and Alerting:
- **Prometheus:** A time-series database for monitoring and alerting.
- **Grafana:** A visualization tool for monitoring data.
- **Nagios:** A system for monitoring and alerting on infrastructure health.

### Logging:
- **ELK Stack (Elasticsearch, Logstash, Kibana):** A set of tools for searching, analyzing, and visualizing log data.
- **Fluentd:** A log collector that can aggregate data from various sources.

### Automation:
- **Terraform:** Infrastructure as Code (IaC) tool for building, changing, and versioning infrastructure safely and efficiently.
- **Ansible:** An open-source automation tool for configuration management, application deployment, and task automation.
- **Jenkins:** A continuous integration and continuous delivery (CI/CD) automation server.

### Incident Management:
- **PagerDuty:** An incident response platform for managing incidents and ensuring timely resolution.
- **Opsgenie:** An incident management tool that helps in alerting and responding to incidents.

### Version Control:
- **Git:** A distributed version control system for tracking changes in source code during software development.

### Cloud Providers:
- **AWS (Amazon Web Services)**
- **Google Cloud Platform (GCP)**
- **Microsoft Azure**
"""
