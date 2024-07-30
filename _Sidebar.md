## Home

- [General Overview](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki#general-overview)
- [Scope](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki#scope)
- [Application Overview](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki#application-overview)
- [Objective](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki#objective)

## Setting up the remote server and installing prerequisites

- [Introduction](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Setting-up-the-remote-server-and-installing-prerequisites#introduction)
- [Server Setup](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Setting-up-the-remote-server-and-installing-prerequisites#server-setup)
- [PostgreSQL Setup](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Setting-up-the-remote-server-and-installing-prerequisites#postgresql-setup)
- [NGINX installation](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Setting-up-the-remote-server-and-installing-prerequisites#nginx-installation)
- [RabbitMQ](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Setting-up-the-remote-server-and-installing-prerequisites#rabbitmq)
- [Cloning of repo and creating of app directories](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Setting-up-the-remote-server-and-installing-prerequisites#cloning-of-repo-and-creating-of-app-directories)


## Deployment with Systemd

- [Deployment with Systemd](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Deployment-with-Systemd)

 

## NGINX Reverse Proxy Setup and SSL Configuration

- [NGINX Configuration](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/NGINX-Reverse-Proxy-Setup-and-SSL-Configuration#nginx-configuration)
  - [Upstream Services](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/NGINX-Reverse-Proxy-Setup-and-SSL-Configuration#upstream-services)
  - [HTTP to HTTPS Redirection](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/NGINX-Reverse-Proxy-Setup-and-SSL-Configuration#http-to-https-redirection)
    - [Production Environment HTTP Redirection](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/NGINX-Reverse-Proxy-Setup-and-SSL-Configuration#production-environment-http-redirection)
  - [SSL Configuration with Let's Encrypt](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/NGINX-Reverse-Proxy-Setup-and-SSL-Configuration#ssl-configuration-with-lets-encrypt)
  - [HTTPS Server Blocks](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/NGINX-Reverse-Proxy-Setup-and-SSL-Configuration#https-server-blocks)
    - [Production Environment](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/NGINX-Reverse-Proxy-Setup-and-SSL-Configuration#production-environment)
    - [HTTPS Configuration](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/NGINX-Reverse-Proxy-Setup-and-SSL-Configuration#https-configuration)
    - [Proxy Configuration](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/NGINX-Reverse-Proxy-Setup-and-SSL-Configuration#proxy-configuration)

## CI CD Pipeline Configuration for the Python Application

- [Overview](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/CI-CD-Pipeline-Configuration-for-the-Python-Application#overview)
  - [Continuous Integration (CI)](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/CI-CD-Pipeline-Configuration-for-the-Python-Application#continuous-integration-ci)
    - [Triggering the Workflow](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/CI-CD-Pipeline-Configuration-for-the-Python-Application#triggering-the-workflow)
    - [Jobs Configuration](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/CI-CD-Pipeline-Configuration-for-the-Python-Application#jobs-configuration)
    - [Services](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/CI-CD-Pipeline-Configuration-for-the-Python-Application#services)
    - [Steps](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/CI-CD-Pipeline-Configuration-for-the-Python-Application#steps)
  - [Continuous Deployment (CD)](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/CI-CD-Pipeline-Configuration-for-the-Python-Application#continuous-deployment-cd)
  - [Summary](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/CI-CD-Pipeline-Configuration-for-the-Python-Application#summary)
  - [Walkthrough of the CI/CD Pipeline](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/CI-CD-Pipeline-Configuration-for-the-Python-Application#walkthrough-of-the-cicd-pipeline)

## Server Monitoring And Alerts

- [Introduction](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Server-Monitoring-And-Alerts#introduction)
- [Node Exporter Installation](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Server-Monitoring-And-Alerts#node-exporter-installation)
- [Prometheus Setup](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Server-Monitoring-And-Alerts#prometheus-setup)
- [Grafana Setup](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Server-Monitoring-And-Alerts#grafana-setup)
- [Prometheus Configuration](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Server-Monitoring-And-Alerts#prometheus-configuration)
- [Grafana Configuration](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Server-Monitoring-And-Alerts#grafana-configuration)
- [Setting Up Grafana Alerting](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Server-Monitoring-And-Alerts#setting-up-grafana-alerting)
  - [Create a Contact Point](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Server-Monitoring-And-Alerts#create-a-contact-point-and-custom-notification-templates)
  - [Creating an Alert Rule](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Server-Monitoring-And-Alerts#creating-an-alert-rule)
    - [High CPU Usage](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Server-Monitoring-And-Alerts#high-cpu-usage)
    - [High Memory Usage](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Server-Monitoring-And-Alerts#high-memory-usage)
    - [Disk Usage](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Server-Monitoring-And-Alerts#disk-usage)
    - [Network Traffic](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Server-Monitoring-And-Alerts#network-traffic)
    - [Network Error](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Server-Monitoring-And-Alerts#network-error)
    - [System Load](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Server-Monitoring-And-Alerts#system-load)
- [Grafana User Management and Access Control](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Server-Monitoring-And-Alerts#grafana-user-management-and-access-control)
  - [Creating Users](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Server-Monitoring-And-Alerts#creating-users)
  - [Access Control](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Server-Monitoring-And-Alerts#access-control)
    - [Roles](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Server-Monitoring-And-Alerts#roles)
    - [Organization Roles](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Server-Monitoring-And-Alerts#organization-roles)
    - [Teams](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Server-Monitoring-And-Alerts#teams)
    - [Folder Permissions](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Server-Monitoring-And-Alerts#folder-permissions)
    - [Dashboard Permissions](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Server-Monitoring-And-Alerts#dashboard-permissions)
- [Server Troubleshooting And Resolution Guide](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Server-Troubleshooting-and-Resolution)
  - [High CPU Usage](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/High-CPU-Usage)
  - [Low Memory Space](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Low-Memory-Space)
  - [Low Disk Space](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Low-Disk-Space)
  - [Network Traffic Issues](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Network-Traffic-Issues)
  - [Network Errors](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Network-Errors)
  - [Disk I/O Issues](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/Disk-IO-Issues)
  - [System Reboot Alert](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/System-Reboot-Alert)
  - [High System Load Alert](https://github.com/hngprojects/hng_boilerplate_python_fastapi_web/wiki/High-System-Load-Alert)

