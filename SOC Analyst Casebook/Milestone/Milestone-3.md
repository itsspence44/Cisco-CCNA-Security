**Course:** 

CSICO CCNA Security 



# Project Overview 

This builds upon my previous milestones which includes my updated investigation scope, evidence index, analysis, entries, incident-response workflow  



# Previous Milestones: 
--- 

# Milestone 1 

**Scope:**

Investigating Network Logs


**Investigation Question:**

Do the network logs show any unusual activity that could indicate a cybersecurity threat? 


**What is included:**

Reviewing network logs using Splunk.

Looking for unusual network connections.

Checking timestamps and IP addresses.

Looking for suspicious activity in the log


| Evidence Type | Source | What I Will Look At | Question It Answers | Limitation | Evidence Status |
|---|---|---|---|---|---|
| Network logs | Splunk | IP addresses and timestamps | Is there unusual activity? | May not show everything. | Not collected yet |
| IP addresses | Network logs | Source and destination addresses | Where is traffic coming from? | Does not prove an attack. | Not collected yet |
| Login records | Computer logs | Login times and failed attempts | Are there unusual logins? | May not identify the actual user. | Not collected yet |
| Network traffic | Wireshark | Connections and protocols | Is there unusual communication? | Encrypted traffic may hide information. | Not collected yet |



**Evidence Type**

Source 

**What I Will Look At**
Question It Answers 

Limitation 

Evidence Status 

Network logs 

Splunk 

IP addresses and timestamps 

Is there unusual activity? 

May not show everything. 


IP addresses 

Network logs 

Source and destination addresses 

Where is traffic coming from 

Does not prove an attack. 

Login records 
Computer logs 
Login times and failed attempts 
Are there unusual logins? 
May not identify the actual user. 


**Network traffic**

Wireshark 

Connections and protocols 

Is there unusual communication? 

Encrypted traffic may hide information. 




**Workflow:**

What I would do is first receive a report or warning about unusual network activity. I would write down what happened and when it was reported. Then I would use splunk to look through network logs. I would check IP addresses, timestamps, and network connections to see if anything looks unusual. Next I would move to WireShark to see the network traffic and TCPdump to collect information. I would compare the two information of the tools that I used to see what is suspicious. 

I will use my personal GitHub repository to store my public cybersecurity work. My private working notes will be stored in a private location. I will only publish information that has been sanitized and does not contain private information, passwords, or personal data.



**Status Check:**

Every conclusion I make has evidence to support it. All timestamps include the correct date and time zone. The network logs and IP addresses are recorded correctly. Another person can follow my investigation steps and understand what I did. Any information provided by AI has been checked for accuracy before being used.




# Milestone 2 



# SOC Analyst Casebook: Evidence and Analysis Draft



**Scope:**
Investigating Network Logs


**My question:**

Do the network logs show any unusual activity that could indicate a cybersecurity threat?


**What is included:**

Reviewing network logs using Splunk 

Looking for unusual network connections. 

Checking timestamps and IP addresses. 

Looking for suspicious activity in the log



**What isn’t included**

Attempting access or attack any network 

Confirming that an attack happened without enough evidence 

Making changes to network systems 


**Critea:**

Identifying at least six useful pieces of evidence 

Complete two analysis entries based on the evidence 

Explain whether the activity looks different or normal 

Identify alternative explanations for unusual activity 

Recommend a follow up investigation 








