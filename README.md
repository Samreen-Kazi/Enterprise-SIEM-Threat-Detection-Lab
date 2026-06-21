# Enterprise SIEM Threat Detection Lab

A hands-on SIEM and threat detection project built with **Splunk Enterprise, Sysmon, Windows Server 2022, Windows 11, Active Directory, and Kali Linux**. The goal of this lab was to simulate real-world security monitoring workflows: collect endpoint and authentication telemetry, run controlled attack simulations, write SPL detections, and create a working Splunk alert.

> This project was performed in a local VMware lab for defensive security learning and portfolio demonstration.

---

## Lab Objectives

- Build a Windows-based security monitoring environment.
- Configure Active Directory and a domain-joined Windows endpoint.
- Install and validate Sysmon endpoint telemetry.
- Forward Windows Security and Sysmon logs into Splunk.
- Simulate attacker activity from Kali Linux.
- Detect PowerShell execution, authentication activity, failed logons, and password spraying.
- Create a working Splunk alert for suspicious authentication activity.

---

## Lab Architecture

```text
Kali Linux Attacker
        |
        v
Windows 11 Domain Endpoint
        |
        |  Windows Security Logs + Sysmon Logs
        v
Splunk Universal Forwarder
        |
        v
Splunk Enterprise SIEM on Windows Server 2022
        |
        v
Detection Searches + Triggered Alerts
```

---

## Technologies Used

- Splunk Enterprise
- Splunk Universal Forwarder
- Sysmon
- Windows Server 2022
- Windows 11
- Active Directory Domain Services
- Kali Linux
- Nmap
- SMBClient
- VMware Workstation

---

## Phase 1: Active Directory Setup

I started by installing **Active Directory Domain Services** and related management tools on Windows Server 2022. This server was used as the core Windows infrastructure system for the lab.

![AD DS role installation](screenshots/1.png)

After installing AD DS, I promoted the server to a Domain Controller by creating a new forest with the root domain `corp.local`.

![Domain controller deployment configuration](screenshots/2.png)

After promotion, I validated the domain login as `CORP\Administrator`.

![Domain administrator login](screenshots/3.png)

---

## Phase 2: Active Directory Objects and OUs

I created an organizational structure in Active Directory to represent common business units and system categories, including IT, HR, Finance, Workstations, Servers, and Service Accounts.

![Service Accounts OU](screenshots/4.png)

I created test users under the HR OU, including John Smith, Sarah Brown, and Michael Davis.

![HR users](screenshots/5.png)

I also created a help desk account inside the IT OU to represent an administrative support identity.

![Help desk account](screenshots/6.png)

---

## Phase 3: Network and Domain Connectivity

The Windows 11 endpoint was configured with DNS pointing to the Domain Controller so it could resolve and join the `corp.local` domain.

![Windows 11 DNS configuration](screenshots/7.png)

The Windows Server 2022 system was configured on the same lab network.

![Windows Server IP configuration](screenshots/8.png)

I validated domain name resolution and connectivity from the Windows 11 endpoint by pinging `corp.local`.

![Domain connectivity validation](screenshots/9.png)

The Windows 11 system was then successfully joined to the `corp.local` domain.

![Windows 11 domain join](screenshots/10.png)

After joining the domain, I validated user logon from the endpoint using `whoami`.

![Domain user login verification](screenshots/11.png)

The joined workstation appeared inside Active Directory as `WINSAM`.

![Domain joined computer object](screenshots/12.png)

---

## Phase 4: Endpoint Administration and Sysmon Deployment

Some endpoint installations required administrator elevation. This screenshot shows the UAC prompt requiring domain administrator credentials before making system-level changes.

![UAC elevation prompt](screenshots/13.png)

I installed Sysmon on the Windows 11 endpoint using a Sysmon configuration file. Sysmon was used to collect process creation, registry, DNS, and endpoint activity logs.

```cmd
Sysmon64.exe -accepteula -i sysmonconfig-export.xml
```

![Sysmon installation](screenshots/14.png)

I verified that Sysmon logs were being generated inside Event Viewer under `Microsoft-Windows-Sysmon/Operational`.

![Sysmon event viewer logs](screenshots/15.png)

---

## Phase 5: Splunk Enterprise Setup

Splunk Enterprise was deployed as the SIEM platform. It was accessed through the web interface and used to search, analyze, and alert on collected security data.

![Splunk Enterprise home](screenshots/16.png)

I configured Splunk to listen for forwarded data on port `9997`.

![Splunk receiving port 9997](screenshots/17.png)

I verified that Windows Security logs were reaching Splunk under the `wineventlog` index.

![Windows event log ingestion](screenshots/18.png)

---

## Phase 6: Authentication Event Monitoring

I monitored failed logon events using Windows Security Event ID `4625`.

```spl
index=wineventlog EventCode=4625
```

![Failed logon events](screenshots/19.png)

I also verified that Sysmon logs were being indexed successfully in Splunk.

```spl
index=sysmon
```

![Sysmon logs in Splunk](screenshots/20.png)

---

## Phase 7: PowerShell Execution Detection

PowerShell is commonly abused by attackers for discovery, execution, and post-exploitation activity. I used Sysmon telemetry to detect PowerShell execution.

```spl
index=sysmon powershell
```

![PowerShell detection raw events](screenshots/21.png)

I also created a table view to focus on useful investigation fields such as time, host, image, command line, user, and parent image.

```spl
index=sysmon powershell
| table _time host Image CommandLine User ParentImage
```

![PowerShell table view](screenshots/22.png)

---

## Phase 8: Successful Logon Monitoring

I monitored successful logons using Windows Security Event ID `4624`. This helps identify which accounts successfully authenticated to a system.

```spl
index=wineventlog EventCode=4624
| table _time host Account_Name Account_Domain Logon_Type
```

![Successful logon statistics](screenshots/23.png)

![Successful logon table](screenshots/24.png)

---

## Phase 9: User Activity Investigation

I performed a user-specific investigation for the account `ajohnson` to demonstrate how an analyst could search for activity tied to a specific identity.

```spl
index=wineventlog ajohnson
```

![User activity investigation](screenshots/25.png)

I also searched for authentication-related events such as Event ID `5379` to review credential-related activity.

```spl
index=wineventlog EventCode=5379
```

![Credential-related event monitoring](screenshots/26.png)

---

## Phase 10: Kali Reconnaissance Simulation

From Kali Linux, I performed an Nmap SYN scan against the Windows 11 endpoint to simulate attacker reconnaissance.

```bash
sudo nmap -sS 192.168.23.144
```

The scan identified port `135/tcp` as open.

![Nmap reconnaissance scan](screenshots/27.png)

I searched Sysmon data for Kali's IP address to validate endpoint visibility around network testing activity.

```spl
index=sysmon 192.168.23.145
```

![Sysmon search for Kali IP](screenshots/28.png)

The search showed endpoint activity involving `192.168.23.145`, which was the Kali attacker machine.

![Kali IP observed in Sysmon](screenshots/29.png)

---

## Phase 11: Failed Logon Investigation

I investigated failed logons using Event ID `4625` and extracted key fields useful for SOC analysis.

```spl
index=wineventlog EventCode=4625
| table _time Account_Name Source_Network_Address Failure_Reason Logon_Type
```

This confirmed failed logons coming from Kali's IP address, `192.168.23.145`.

![Failed logon table with source IP](screenshots/30.png)

---

## Phase 12: Password Spray Attack Simulation

To simulate a password spraying attack, I used SMBClient from Kali Linux to attempt authentication against multiple Windows accounts with incorrect passwords.

```bash
smbclient -L //192.168.23.144 -U alice
smbclient -L //192.168.23.144 -U bsmith
smbclient -L //192.168.23.144 -U helpdesk1
```

Each attempt generated authentication failures on the Windows endpoint.

![Password spray attempts from Kali](screenshots/31.png)

I confirmed SMB exposure by checking port `445/tcp`, which showed as open after enabling File and Printer Sharing for the lab scenario.

```bash
nmap -p 445 192.168.23.144
```

![SMB port validation](screenshots/32.png)

---

## Phase 13: Password Spray Detection

I grouped failed logons by username and source IP to identify repeated authentication failures from the same attacker host.

```spl
index=wineventlog EventCode=4625
| stats count by Account_Name Source_Network_Address
```

This showed multiple targeted accounts being attempted from the Kali source IP.

![Failed logons grouped by user and source IP](screenshots/33.png)

I then built a stronger password spray detection by counting the number of unique accounts targeted by a single source IP.

```spl
index=wineventlog EventCode=4625
| stats dc(Account_Name) as UniqueUsers count by Source_Network_Address
| where UniqueUsers >= 2
```

This detection identified `192.168.23.145` as targeting multiple user accounts.

![Password spray detection visualization](screenshots/34.png)

---

## Phase 14: Splunk Alert Engineering

I created a scheduled Splunk alert named **Password Spray Detection**. The alert triggers when the detection search returns results.

Alert logic:

```spl
index=wineventlog EventCode=4625
| stats dc(Account_Name) as UniqueUsers count by Source_Network_Address
| where UniqueUsers >= 2
```

Trigger condition:

```text
Number of Results > 0
```

![Password spray alert configuration](screenshots/35.png)

After running the simulated attack, Splunk generated a triggered alert.

![Triggered password spray alert](screenshots/36.png)

---

## Detection Queries

The detection queries used in this project are included in the `queries/` folder.

| Query File | Purpose |
|---|---|
| `powershell_detection.spl` | Detect PowerShell execution using Sysmon data |
| `successful_logons.spl` | Monitor successful Windows logons |
| `failed_logons.spl` | Investigate failed logons and source IPs |
| `password_spray_detection.spl` | Identify password spraying from one source IP |
| `alert_detection.spl` | SPL used for the Splunk alert |

---

## Key Skills Demonstrated

- SIEM deployment and configuration
- Splunk search and alerting
- Windows Security log analysis
- Sysmon endpoint monitoring
- Active Directory administration
- Authentication monitoring
- Threat hunting
- Detection engineering
- Password spray detection
- Kali Linux attack simulation
- SOC-style investigation workflow

---

## Key Outcome

This lab successfully demonstrated an end-to-end SOC workflow: a Windows environment was monitored with Sysmon and Splunk, attacker activity was simulated from Kali Linux, failed authentication activity was detected using SPL, and a Splunk alert was triggered for password spraying behavior.
