# Sentinel Home Lab — Microsoft Sentinel SIEM

A working SIEM home lab built to practise SOC triage: a Windows 10 VM in VirtualBox sending its security logs to Microsoft Sentinel in Azure.

## What I built

- **Azure (free account)**
  - Resource group: `home-lab-rg` — East US
  - Log Analytics workspace: `home-lab-logs`
  - Microsoft Sentinel enabled on `home-lab-logs`
  - Daily cap on the workspace: 1 GB, to keep costs down
  - Data connector: Windows Security Events via AMA
  - Data collection rule: `windows-events-rule` (filter: AllEvents)

- **Virtual machine**
  - Windows 10 Pro VM in VirtualBox — `Win10-Lab`
  - 4 GB RAM, 2 CPUs, 50 GB disk
  - VirtualBox Guest Additions installed
  - Network: NAT, Cable Connected

- **Connection — how the VM talks to Sentinel**
  - The VM is not in Azure, so it was onboarded with **Azure Arc**
  - Ran the Arc onboarding script in PowerShell as Administrator
  - Added the Arc machine to the `windows-events-rule` data collection rule
  - The **Azure Monitor Agent (AMA)** was then installed automatically on the VM

Diagram:

```
Windows 10 VM (VirtualBox)
      |
      | Azure Arc + Azure Monitor Agent
      v
Microsoft Sentinel / Log Analytics
workspace: home-lab-logs
      |
      v
KQL queries in Sentinel Logs
```

## Test — proving logs flow

1. Locked the VM (Windows key + L)
2. Entered a wrong password 3 times on purpose, then logged in correctly
3. Waited 15 minutes for the agent to send the logs
4. Ran this in Sentinel Logs — it returned rows, proving logs were flowing:

```kql
SecurityEvent
| where TimeGenerated > ago(1h)
| take 10
```

## Triage — finding the failed logins

Event ID 4625 is a failed logon in Windows. This query finds just those:

```kql
SecurityEvent
| where EventID == 4625
| where TimeGenerated > ago(1h)
| project TimeGenerated, Computer, Account, IpAddress
```

To see *why* it failed, open one 4625 row and check the full event details for **SubStatus**:

- `0xC000006A` — wrong password
- `0xC0000071` — password expired
- `0xC000006D` — wrong username / bad logon

My test showed 3 failed logins for my account, with SubStatus `0xC000006A` — wrong password, as expected. That is the SOC triage step: open the event, read the reason, then decide if it is just a user mistake or an attacker trying passwords.

## What I learned

- How Sentinel, Log Analytics, Azure Arc, and the Azure Monitor Agent fit together
- How to onboard a non-Azure machine with Azure Arc
- How to create and edit a data collection rule in Sentinel
- How to query logs with KQL (`SecurityEvent`, `EventID`, `where`, `project`)
- How to triage a failed-login event: who, when, from where, and why it failed
- How to keep Azure costs down: daily cap, budget alert, and turning the VM off when not in use

## Cost control

- Azure free account, $200 credit for 30 days
- Workspace daily cap: 1 GB
- VM is local in VirtualBox — free, no Azure VM charges
- Turn the VM off when not practising, so no logs are ingested

## Screenshots

Sentinel Logs results for `SecurityEvent`:

![Sentinel Logs Results](Sentinel%20Logs%20Results.png)

4625 query results — the failed logins:

![4625 Results](4625%20Results.png)

Azure Arc Machines page showing Win10-Lab connected:

![Arc Machines page](Arc%20Machines%20page.png)

Additional log reading:

![Logs Reading 2](Logs%20Reading2.png)
