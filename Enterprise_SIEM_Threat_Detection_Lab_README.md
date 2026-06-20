# Enterprise SIEM Threat Detection Lab (Splunk, Sysmon, Kali Linux)

## Overview
This project demonstrates the deployment of a Security Information and Event Management (SIEM) environment using Splunk Enterprise, Sysmon, Windows Server 2022, Windows 11, and Kali Linux.

The lab simulates real-world security monitoring, threat detection, and alerting scenarios including:

- Windows log collection and centralized monitoring
- Sysmon process creation monitoring
- PowerShell execution detection
- Successful logon monitoring
- Failed logon detection
- Password spray attack simulation
- User activity investigation
- Network reconnaissance detection
- Custom Splunk alert creation

---

## Lab Architecture

### Components
- Windows Server 2022 (Splunk Enterprise)
- Windows 11 Endpoint
- Kali Linux Attacker Machine
- Sysmon
- Splunk Universal Forwarder
- VMware Workstation

---

# Screenshot Order (Use Your 36 Screenshots)

## Phase 1 – Environment Setup

1. VMware Lab Overview
2. Windows Server 2022 Installation
3. Windows 11 Installation
4. Splunk Enterprise Installation
5. Splunk Login Dashboard
6. Index Creation (wineventlog)
7. Index Creation (sysmon)
8. Universal Forwarder Installation
9. Sysmon Installation
10. Sysmon Configuration
11. Forwarder Connectivity Verification
12. Initial Log Ingestion Verification

---

## Phase 2 – Sysmon Process Monitoring

### PowerShell Detection

Search:
```spl
index=sysmon powershell
```

Evidence:
- PowerShell execution events
- Parent process relationships
- User context information

Screenshots:
13. Sysmon PowerShell Events
14. PowerShell Statistics View

---

## Phase 3 – Authentication Monitoring

### Successful Logons

Search:
```spl
index=wineventlog EventCode=4624
```

Screenshots:
15. Successful Logon Events
16. Successful Logon Statistics

---

## Phase 4 – User Investigation

Search:
```spl
index=wineventlog ajohnson
```

Screenshots:
17. User Activity Investigation
18. Expanded User Event View

---

## Phase 5 – Account Lockout Monitoring

Search:
```spl
index=wineventlog EventCode=5379
```

Screenshots:
19. Account Lockout Events
20. Account Lockout Details

---

## Phase 6 – Reconnaissance Simulation

### Nmap SYN Scan

Executed from Kali:

```bash
sudo nmap -sS 192.168.23.144
```

Screenshots:
21. Nmap Scan Results
22. Splunk Detection of Reconnaissance Activity

---

## Phase 7 – Network Activity Detection

Search:

```spl
index=sysmon 192.168.23.145
```

Screenshots:
23. Ping Detection Event
24. Sysmon Network Activity Logs

---

## Phase 8 – Password Spray Attack Simulation

Executed from Kali:

```bash
smbclient -L //192.168.23.144 -U alice
smbclient -L //192.168.23.144 -U bsmith
smbclient -L //192.168.23.144 -U helpdesk1
```

Screenshots:
25. Password Spray Attempts from Kali
26. SMB Authentication Failures
27. Open SMB Service Verification

---

## Phase 9 – Failed Logon Detection

Search:

```spl
index=wineventlog EventCode=4625
```

Detailed Search:

```spl
index=wineventlog EventCode=4625
| table _time Account_Name Source_Network_Address Failure_Reason Logon_Type
```

Screenshots:
28. Failed Logon Events
29. Failed Logon Statistics
30. Failed Logon Investigation Table

---

## Phase 10 – Password Spray Detection Rule

Detection Query:

```spl
index=wineventlog EventCode=4625
| stats count by Account_Name Source_Network_Address
```

Advanced Detection:

```spl
index=wineventlog EventCode=4625
| stats dc(Account_Name) as UniqueUsers count by Source_Network_Address
| where UniqueUsers >= 2
```

Screenshots:
31. Password Spray Detection Results
32. Password Spray Visualization

---

## Phase 11 – Alert Creation

Alert Name:
Password Spray Detection

Trigger:
Number of Results > 0

Severity:
Medium

Screenshots:
33. Alert Configuration
34. Alert Details Page
35. Triggered Alert Dashboard
36. Alert Results Verification

---

## Security Use Cases Demonstrated

- Endpoint Monitoring
- Process Creation Monitoring
- PowerShell Detection
- Authentication Monitoring
- Failed Logon Analysis
- User Activity Investigation
- Threat Hunting
- Network Reconnaissance Detection
- Password Spray Detection
- Alert Engineering
- Security Monitoring
- SIEM Operations

---

## Technologies Used

- Splunk Enterprise
- Sysmon
- Windows Server 2022
- Windows 11
- Kali Linux
- Nmap
- SMBClient
- Splunk Universal Forwarder
- VMware Workstation

---

## Skills Demonstrated

- SIEM Engineering
- Threat Detection
- Threat Hunting
- Log Analysis
- Security Monitoring
- Windows Event Analysis
- Incident Detection
- Security Alerting
- Splunk SPL Queries
- Authentication Analysis
