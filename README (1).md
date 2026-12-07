# Nessus Vulnerability Scanning — Home Lab

A hands-on vulnerability management project using Nessus Essentials to find, assess, and fix weaknesses on Windows 10 hosts in a home lab.

## What I did

- Set up and customized **Nessus Essentials** to run **credentialed vulnerability scans** on Windows 10 hosts
- Established a vulnerability management process in sandbox networks: scan → assess → remediate → re-scan
- Carried out vulnerability assessments with Nessus and resolved identified vulnerabilities
- Built an automated remediation procedure for vulnerabilities from Windows updates and third-party software

## How a scan works

1. Start the Nessus scan against a Windows 10 host, using credentials so Nessus can check installed software and patches, not just open ports
2. Nessus reports each finding with a severity (Critical / High / Medium / Low), a description, and a fix
3. I triage the findings — most serious first
4. I remediate: install the missing Windows update, or update / remove the vulnerable third-party software
5. I re-scan to confirm the finding is gone

## Example findings I worked on

- Missing Windows security updates — fixed by installing the update and re-scanning
- Outdated third-party software with known vulnerabilities — fixed by updating to a patched version
- Weak or unnecessary services — fixed by disabling or removing them where safe

## What I learned

- How credentialed scanning differs from a basic port scan: it sees patches, software versions, and misconfigurations
- How to read a Nessus report: severity, CVSS, description, and solution
- How to triage by risk, not just by count — a Critical finding on an exposed host comes first
- How to remediate and verify with a re-scan, so a fix is proven, not assumed
- How vulnerability management fits into SOC work: find it, fix it, prove it, document it

## Tools

- Nessus Essentials
- Windows 10
- VirtualBox

## Screenshots to add

- Nessus scan results / dashboard
- A Critical or High finding with its description and solution
- A re-scan showing the finding resolved
