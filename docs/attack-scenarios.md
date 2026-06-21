# Attack Scenarios

## 1. Nmap Reconnaissance

Attacker Machine: Kali Linux
Target: Windows 11 endpoint

Command:

```bash
sudo nmap -sS 192.168.23.144
```

Purpose:
Simulate reconnaissance and service enumeration against a Windows endpoint.

---

## 2. Password Spray Simulation

Attacker Machine: Kali Linux
Target: Windows 11 endpoint over SMB

Commands:

```bash
smbclient -L //192.168.23.144 -U alice
smbclient -L //192.168.23.144 -U bsmith
smbclient -L //192.168.23.144 -U helpdesk1
```

Detection:
Windows Security Event ID 4625.

---

## 3. PowerShell Execution Monitoring

Search:

```spl
index=sysmon powershell
```

Purpose:
Detect PowerShell execution through Sysmon process creation telemetry.
