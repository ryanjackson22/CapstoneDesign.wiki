# Project Vision

### Problem Statement

With incident response becoming an ever more urgent need for large to medium size companies, constant threat alerts  can bog down and overwhelm security teams. With analysts buried under constant notifications, many of which turning out to be false positives, the triaging process for each alert is slowed down, leaving genuine threats to be unattended for longer. When minutes can mean the difference between large loss of company data, money, and availability, these moments matter more than ever. With an AI agent to filter threat / alert tickets, agents could have the first steps of the investigation pre-prepared, along with an analysis of the ticket prior to doing anything. 


### Proposed Solution  

For this project, a large scale company CSOC room would be emulated through the use of a XDR / SIEM, like Wazuh, once an alert is generated on a Wazuh agent system, the AI agent would create a ticket within an issue tracking system like Jira. 

This ticket would perform the basic analysis applicable to nearly all alerts, such as:
* IP Analysis utilizing tools like Whois / VirusTotal
* PDF / Attachment Hash Analysis
* Alert Criticality Level
* URL Scanning
* Email Domain Analysis
* AI Summary of all information present in ticket as well as possible options for moving forward

# Project Scope  
...  
...  
...  

# References  
1. *reference 1*
2. *reference 2*
3. *reference 3*