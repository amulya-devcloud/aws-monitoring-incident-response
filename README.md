# AWS Monitoring and Incident Response System

A hands-on AWS project implementing infrastructure monitoring, centralized logging, log investigation, and email alert notifications for a three-tier web application.

## Project Overview

This project uses Amazon CloudWatch to monitor EC2 instances, collect application and web server logs, and detect infrastructure issues. Amazon SNS is integrated to deliver email notifications when configured alarms enter the ALARM state.

## Architecturehttps://github.com/amulya-devcloud/aws-monitoring-incident-response/blob/main/README.md
[![View AWS Architecture](diagrams/architecture.svg)](diagrams/architecture.svg)

[Click here to view the full architecture diagram](diagrams/architecture.svg)
```text
                 Internet Users
                       |
                       v
               Web Server EC2
                   Nginx
                       |
                       v
                App Server EC2
                    Flask
                       |
                       v
                Amazon RDS
                    MySQL

 Web EC2 --------------------\
                              \
                               > CloudWatch Logs
                              /        |
 App EC2 -------------------/         v
                                 Logs Insights

 Web EC2 ---- CloudWatch Alarms ----\
                                     > Amazon SNS
 App EC2 ---- CloudWatch Alarms ----/       |
                                             v
                                      Email Alerts
