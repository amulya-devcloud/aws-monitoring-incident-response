<h1 align="center">AWS Monitoring and Incident Response System</h1>

<p align="center">

  <b>AWS Infrastructure Monitoring | Centralized Logging | Incident Investigation | Email Alerts</b>

</p>

<hr>

<h2>1. Project Overview</h2>

<p align="justify">
This project focuses on implementing an AWS-based monitoring and incident
detection solution for a three-tier web application. It uses Amazon
CloudWatch to monitor EC2 infrastructure, collect application and web
server logs, and identify potential infrastructure issues.
</p>

<p align="justify">
Amazon SNS is integrated with CloudWatch alarms to deliver email
notifications when configured alarms enter the ALARM state. The solution
provides centralized visibility into infrastructure performance and
supports faster investigation of operational issues.
</p>

<h2>2. Architecture Diagram</h2>

<p align="center">

  <img src="diagrams/architecture.svg" alt="AWS Architecture Diagram" width="100%">

</p>

<p align="center">

  <a href="diagrams/architecture.svg">View Full Architecture Diagram</a>

</p>

<h2>3. AWS Services Used</h2>

<table>

<tr>

<td><b>Service</b></td>

<td><b>Purpose</b></td>

</tr>

<tr><td>Amazon EC2</td><td>Hosts Web and Application Servers</td></tr>

<tr><td>Amazon CloudWatch</td><td>Infrastructure monitoring and alarms</td></tr>

<tr><td>CloudWatch Logs</td><td>Centralized server log collection</td></tr>

<tr><td>CloudWatch Logs Insights</td><td>Log querying and investigation</td></tr>

<tr><td>Amazon SNS</td><td>Email alert notifications</td></tr>

<tr><td>AWS IAM</td><td>Permissions for CloudWatch Agent</td></tr>

<tr><td>Amazon RDS</td><td>Managed MySQL database</td></tr>

<tr><td>Amazon VPC</td><td>Network infrastructure</td></tr>

</table>

<h2>4. Key Features Implemented</h2>

<h3>4.1 EC2 Infrastructure Monitoring</h3>

<ul>

  <li>Configured CPU utilization alarms for Web Server and App Server EC2 instances.</li>

  <li>Configured CPU threshold at 70%.</li>

  <li>Created EC2 status check alarms to monitor instance health.</li>

  <li>Monitored alarm states using Amazon CloudWatch.</li>

</ul>

<h3>4.2 Centralized Log Monitoring</h3>

<p>Installed and configured CloudWatch Agent on both EC2 instances.</p>

<table>

<thead>

<tr>

<th>Server</th>

<th>Logs Collected</th>

</tr>

</thead>

<tbody>

<tr>

<td>Web Server</td>

<td>Nginx Access Logs and Error Logs</td>

</tr>

<tr>

<td>Application Server</td>

<td>Flask Application Logs from systemd journald</td>

</tr>

</tbody>

</table>

<h3>4.3 Log Analysis Using CloudWatch Logs Insights</h3>

<ul>

  <li>Queried centralized logs using CloudWatch Logs Insights.</li>

  <li>Filtered Nginx access logs using a test request identifier.</li>

  <li>Investigated matching log entries to verify request logging.</li>

</ul>

<h3>4.4 Email Notifications Using Amazon SNS</h3>

<ul>

  <li>Created an SNS topic named <code>Three-Tier-Cloud-Alerts</code>.</li>

  <li>Configured email subscription.</li>

  <li>Integrated SNS with CloudWatch alarms.</li>

  <li>Successfully tested the Web Server CPU alarm and received an email notification.</li>

</ul>

<h2>5. Testing and Validation</h2>

<table>

<thead>

<tr>

<th>Test Scenario</th>

<th>Result</th>

</tr>

</thead>

<tbody>

<tr><td>Web Server CPU alarm</td><td>Successfully triggered; email received</td></tr>

<tr><td>Web Server status check alarm</td><td>Configured; OK state</td></tr>

<tr><td>App Server CPU alarm</td><td>Configured; OK state</td></tr>

<tr><td>App Server status check alarm</td><td>Configured; OK state</td></tr>

<tr><td>Flask application log collection</td><td>Verified</td></tr>

<tr><td>Nginx access log collection</td><td>Verified</td></tr>

<tr><td>CloudWatch Logs Insights query</td><td>Matching test request found</td></tr>

</tbody>

</table>

<p><strong>Testing Note:</strong> The Web Server CPU alarm notification was tested using a controlled CPU load test. The App Server CPU alarm and EC2 status check alarms were configured but not separately failure-tested.</p>

<h2>6. Project Screenshots</h2>

<h3>CloudWatch Alarms</h3>

<img src="screenshots/cloudwatch-alarms.PNG" alt="CloudWatch Alarms" width="100%">

<h3>CloudWatch Log Groups</h3>

<img src="screenshots/cloudwatch-log-groups.PNG" alt="CloudWatch Log Groups" width="100%">

<h3>CloudWatch Logs Insights</h3>

<img src="screenshots/logs-insights-query.png" alt="CloudWatch Logs Insights" width="100%">

<h2>7. Skills Demonstrated</h2>

<ul>

  <li>AWS Infrastructure Monitoring</li>

  <li>Amazon EC2 and Amazon VPC</li>

  <li>CloudWatch Alarms and CloudWatch Agent</li>

  <li>Centralized Logging and Log Analysis</li>

  <li>Amazon SNS Notifications</li>

  <li>AWS IAM Roles and Policies</li>

  <li>Linux Server Administration</li>

  <li>Incident Investigation and Troubleshooting</li>

</ul>

<h2>8. Project Outcome</h2>

<p align="justify">

Successfully implemented a centralized monitoring and logging solution for a three-tier web application using AWS services. The project
demonstrates practical experience in configuring infrastructure alarms, collecting server logs, investigating events using CloudWatch Logs
Insights, and delivering email notifications through Amazon SNS.

</p>

<h2>9. Future Enhancements</h2>

<ul>

  <li>Automated incident remediation</li>

  <li>Auto Scaling integration</li>

  <li>Advanced monitoring dashboards</li>

  <li>Additional alerting scenarios</li>

</ul>

<hr>

<p align="center">

  <b>Project Category:</b> AWS Cloud / Infrastructure Monitoring<br>

  <b>Cloud Platform:</b> Amazon Web Services<br>

  <b>Region:</b> Asia Pacific (Sydney) - ap-southeast-2

</p>
