Web Application Forensics Lab

This repository documents the design of a dedicated web application security forensics environment used to simulate security incidents, analyze server-side artifacts, and identify Indicators of Compromise (IoCs).


Lab Architecture & Setup
Operating System: Ubuntu Server (running hosted Apache2 & MySQL)
Monitoring Tools: custom Bash log parsing scripts
Log Artifacts Analyzed:
`/var/log/apache2/access.log` (Web traffic entry records)
`/var/log/apache2/error.log` (Server execution and PHP anomalies)
`/var/log/auth.log` (System login authentication telemetry)


Attack Scenarios and Forensic Evidence

Case Study 1: Directory Brute-Forcing Discovery
The Incident: An automated tool was used to attempt to locate sensitive configuration files.
Evidence Collection: Analyzed Apache access logs. Identified structured patterns of high-frequency requests returning `404 Not Found` statuses sequentially from a single IP.
Analysis:The rapid timestamps and default Go/Python user-agents strongly indicate automated tool utilization (e.g Gobuster).

Case Study 2: Log Analysis for Web Shell Execution
The Incident: I uploaded a malicious PHP file (`shell.php`) and executed arbitrary commands on the system.
Evidence Collection: Queried server logs using `grep` to extract commands executed via query parameters.

Resulting Threat Vector Trace:
Discovered execution trails showing: `GET /uploads/shell.php?cmd=whoami HTTP/1.1 200`
This confirmed system compromise and established the initial point of network execution.


Remediation and Defensive Controls
1. Log Hardening: Configured remote syslog forwarding to store logs on an isolated server, preventing attackers from wiping their traces.
2. Access Rules: Implemented Directory access restrictions on upload folders to disable the execution of PHP scripts (`engine = off` inside `.htaccess`).
