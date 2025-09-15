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
* Ingest alerts from Wazuh through API key 
* Parse the alert for source / destination IP, URL, file hashes, email headers, etc.
* Query tools like WhoIs, VirusTotal for reputation and context for IP, Files, URL's, and Email Domains
* Based on these results create a criticality score for the ticket and its possible lethality to a system
* Create an AI summary of the ticket, what has been done, proof / links of all query's or results, any IOC's and the overall threat assessment.
* Provide reasoning for the threat lethality score within the AI analysis
* Provide analyst with possible methods of moving forward 

# References  
1. [*reference 1*](https://www.radiometeramerica.com/en-us/products/clinical-intelligence/triagego?rdm_source=google_us_triagego&gad_source=1&gad_campaignid=21025912996&gbraid=0AAAAADkH3-O5xhvUTx9-uqaBXynDcGBHZ&gclid=CjwKCAjwz5nGBhBBEiwA-W6XRGaCq59E6k6ZDtoBk0geHwFGK3semo5W_yIrOUIVvNMycT194OlSehoCnCsQAvD_BwE)
2. [*reference 2*](https://mediacenter.ibm.com/media/What+Is+a+Triage+AI+Agent+Automation++Multi-Agent+Systems+Explained/1_xoz9cskg)
3. [*reference 3*](https://www.icetana.ai/products/triage-agent)