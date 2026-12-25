# Active-Directory-Cybersecurity-Lab
Windows Active Directory lab hosted in Azure with Windows event logging, Splunk investigations, and Kali network testing.
# Active Directory Security Lab

I built this lab in Azure to practice collecting Windows logs and investigating them in Splunk. By the end, I had a Windows client sending events to Splunk, two saved searches showing login activity, and a Kali VM that could test connectivity to the client.

## Lab setup

- **AD-DC01:** Windows Server domain controller
- **WIN-CLIENT01:** Windows workstation I monitored
- **SPLUNK01:** Splunk server receiving and indexing logs
- **KALI01:** Linux VM used for a limited network scan

I installed Sysmon and the Splunk Universal Forwarder on WIN-CLIENT01. I configured the forwarder to send Application, Security, System, and Sysmon events to the `mydfir` index in Splunk.
![Windows and Sysmon log sources arriving in Splunk](<Lab-screenshot 3.jpg>)
## Investigating logins

I used Windows Security events to look at failed sign ins and successful RDP sessions. Event **4625** showed failed attempts; event **4624** with **LogonType 10** showed successful Remote Desktop sessions. I saved a Splunk report for each, grouped by username and source IP.

During this test, the failed-login report showed attempts for `labuser` and `clientadmin2` from AD-DC01. The successful login report showed two RDP logins for `clientadmin2` from the same machine. These were my own lab sign in attempts.
![Failed login counts in Splunk](lab-screenshot.jpg)
My first search returned no results because I searched for an `EventCode` field that wasn't present in these XML-formatted events. I opened a raw event, found the `<EventID>` tag, and extracted the ID in Splunk before filtering for 4624 and 4625. That troubleshooting step helped me confirm the difference between *logs not arriving* and *a search using the wrong field*.
![Raw Windows Security event showing Event ID 4625](<Lab screenshot 4.jpg>)
![Windows Security event counts by event ID](<Lab-screenshot 2.jpg>)
## Kali network test

From KALI01, I ran a targeted Nmap scan against WIN-CLIENT01


The client responded with ports **135** and **3389** open; **139** and **445** were filtered. This confirmed Kali could reach the client and showed how those four ports appeared from another VM in the lab.

## Scope

Splunk received the Windows and Sysmon logs, and I verified the login activity through saved reports. The Kali scan is a separate network test. 
