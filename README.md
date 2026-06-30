# Wazuh + Sysmon SOC Monitoring Lab

## Project Overview

This project demonstrates the deployment and configuration of a Security Operations Center (SOC) monitoring environment using **Wazuh SIEM** and **Sysmon** for endpoint visibility, event collection, and threat detection.

The lab simulates a real-world enterprise monitoring scenario by deploying a Windows 10 endpoint instrumented with Sysmon, forwarding security telemetry through the Wazuh Agent, and analyzing events within the Wazuh Manager and Dashboard.

The environment focuses on detecting suspicious endpoint activities including:

- PowerShell execution
- Windows authentication failures
- System activity monitoring
- Custom detection rule creation
- Security event analysis and investigation

---

# Lab Architecture

The architecture consists of three primary components:

1. **Windows 10 Endpoint**
   - Sysmon installed for advanced system telemetry
   - Wazuh Agent installed for log forwarding

2. **Ubuntu Wazuh Manager**
   - Centralized event collection
   - Log processing
   - Custom detection rule execution

3. **Wazuh Dashboard**
   - Security monitoring
   - Alert investigation
   - Threat hunting visualization


## Architecture Diagram

![Wazuh Sysmon SOC Architecture](images/wazuh_sysmon_architecture.png)

---

# Technologies Used

| Technology | Purpose |
|------------|---------|
| Wazuh SIEM | Security monitoring, log analysis, and alert generation |
| Sysmon | Advanced Windows endpoint telemetry collection |
| Windows 10 | Monitored endpoint |
| Ubuntu Server | Wazuh Manager host |
| VMware Workstation | Virtualized lab environment |
| PowerShell | Attack simulation and event generation |
| XML Rules | Custom Wazuh detection logic |

---

# Lab Environment

## Virtual Machines

| System | Operating System | Role |
|--------|------------------|------|
| VM 1 | Ubuntu Server | Wazuh Manager |
| VM 2 | Windows 10 | Endpoint Monitoring Agent |

---

# Detection Use Cases

## 1. PowerShell Activity Detection

### Objective

Detect PowerShell execution activity on Windows endpoints using Sysmon process creation monitoring.

### Detection Source

- Sysmon Event ID: **1**
- Event Type: Process Creation

### Custom Detection Rule

| Parameter | Value |
|-----------|-------|
| Rule ID | 100100 |
| Severity Level | 10 |
| Detection | PowerShell Discovery Activity |

### Alert Description

```
Custom Alert: PowerShell Discovery Activity Detected
```

### Investigation Workflow

The alert allows analysts to:

- Identify executed PowerShell commands
- Review parent-child process relationships
- Investigate suspicious command execution
- Perform endpoint threat hunting


---

## 2. Windows Failed Login Detection

### Objective

Detect unauthorized authentication attempts against Windows endpoints.

### Detection Source

- Windows Security Event ID: **4625**
- Event Type: Failed Logon Attempt

### Custom Detection Rule

| Parameter | Value |
|-----------|-------|
| Rule ID | 100101 |
| Severity Level | 12 |
| Detection | Failed Windows Login Attempts |

### Alert Description

```
Custom Alert: Windows Failed Login Detected
```

### Investigation Workflow

Security analysts can:

- Identify targeted accounts
- Review source IP addresses
- Detect brute-force attempts
- Investigate suspicious authentication activity


---

# Wazuh Custom Rules

Custom detection logic was created using the Wazuh local rules configuration.

Configuration file:

```
local_rules.xml
```

Example rule categories:

- Process execution monitoring
- Authentication monitoring
- Endpoint security events


---

# Implementation Screenshots


## 1. Lab Environment Overview

![Lab Environment](images/screenshots/01-lab-environment.png)


## 2. Wazuh Manager Installation

![Wazuh Manager Installation](images/screenshots/02-wazuh-manager-installation.png)


## 3. Windows Wazuh Agent Deployment

![Wazuh Agent Installation](images/screenshots/03-wazuh-agent-installation.png)


## 4. Sysmon Configuration

![Sysmon Configuration](images/screenshots/04-sysmon-configuration.png)


## 5. Wazuh Agent Connected Status

![Agent Connection](images/screenshots/05-agent-connected.png)


## 6. PowerShell Detection Alert

![PowerShell Alert](images/screenshots/06-powershell-alert.png)


## 7. Failed Login Detection Alert

![Failed Login Alert](images/screenshots/07-failed-login-alert.png)


## 8. Wazuh Dashboard Investigation

![Wazuh Dashboard](images/screenshots/08-wazuh-dashboard.png)


## 9. Custom Rule Configuration

![Custom Rules](images/screenshots/09-custom-rules.png)


---

# Skills Demonstrated

## Security Operations

- SIEM deployment and configuration
- Security event monitoring
- Alert investigation
- Threat detection engineering
- SOC workflow implementation

## Endpoint Security

- Sysmon deployment
- Windows event monitoring
- Endpoint telemetry collection
- Process activity analysis

## Detection Engineering

- Custom Wazuh rule development
- Event correlation
- Log analysis
- Security alert tuning

## Infrastructure

- Linux server administration
- Windows endpoint configuration
- Virtual machine networking
- Security lab design


---

# Project Outcomes

Successfully developed a functional SOC monitoring environment capable of:

- Centralizing Windows endpoint security logs
- Detecting suspicious PowerShell activity
- Monitoring failed authentication attempts
- Creating custom SIEM detection rules
- Investigating security alerts through dashboards
- Performing basic threat hunting activities


---

# Future Improvements

Potential enhancements for this lab include:

- Integrating MITRE ATT&CK mappings
- Adding malware execution simulations
- Implementing File Integrity Monitoring (FIM)
- Adding vulnerability scanning integration
- Creating automated incident response workflows
- Integrating additional threat intelligence feeds


---

# Repository Structure

```
Wazuh-Sysmon-SOC-Lab/
│
├── README.md
│
├── local_rules.xml
│
└── images/
    │
    ├── wazuh_sysmon_architecture.png
    │
    └── screenshots/
        ├── 01-lab-environment.png
        ├── 02-wazuh-manager-installation.png
        ├── 03-wazuh-agent-installation.png
        ├── 04-sysmon-configuration.png
        ├── 05-agent-connected.png
        ├── 06-powershell-alert.png
        ├── 07-failed-login-alert.png
        ├── 08-wazuh-dashboard.png
        └── 09-custom-rules.png
```

---

# Conclusion

This project demonstrates practical SOC engineering skills through the deployment of a Wazuh-based monitoring environment, endpoint telemetry collection using Sysmon, and the development of custom detection rules for identifying suspicious Windows activity.

The lab provides hands-on experience with the core processes used by Security Operations teams, including monitoring, detection engineering, investigation, and threat hunting.
