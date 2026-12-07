# Network Log Investigation

**Course:** Cisco CCNA Security  
**Semester:** Autumn 2026  
**Knowledge Area:** Cisco  
**Crosscutting Concepts:** Confidentiality, Integrity, Availability, Risk, Adversarial Thinking, Systems Thinking, Responsible AI

## Skills Demonstrated

- Reading and understanding security logs
- Using Splunk to search for activity
- Finding unusual login attempts
- Filtering and organizing information
- Identifying possible security threats
- Recording and explaining evidence

## Overview

This artifact explains how security analysts use logs to look for unusual activity. It shows how to review different types of logs, find possible problems, and decide when something needs further investigation.

## What I Did

I created a step-by-step process for investigating security logs. The process explains how to choose logs, search for information, look for unusual activity, and record findings.

### 1. Types of Logs

| Log type | What it shows | Limitation |
|---|---|---|
| Authentication | Login attempts and account activity | Does not always show who used the account |
| Endpoint | Activity happening on a computer | May not show everything happening outside the device |
| Network | Connections between devices and IP addresses | Encrypted traffic can hide information |
| Cloud | Activity in online accounts and services | Some activity may not be recorded |

### 2. Investigation Steps

**Step 1: Identify the problem**

Decide what activity needs to be investigated and choose a time period.

**Step 2: Choose the logs**

Select the logs that contain information related to the problem, such as login or network activity.

**Step 3: Review the information**

Look at details such as usernames, dates, times, IP addresses, and login results.

**Step 4: Use filters**

Narrow down the search to find specific users, devices, or unusual activity. Record which filters were used.

**Step 5: Record findings**

Write down what you found and explain anything that is unclear or missing.

**Step 6: Check other evidence**

Compare the results with other logs. If something still looks suspicious, report it to the appropriate security team.

### 3. Example – Invented Training Data

This is a made-up example for learning purposes. It is not a real security investigation.

An analyst is checking login activity for an employee account.

| Search | Results | What it could mean |
|---|---|---|
| Broad search | 45 successful logins and 12 failed logins | Shows overall account activity |
| Narrow search | 8 failed logins from one unfamiliar IP address | Could indicate someone repeatedly trying to access the account |

**What this shows:**

A broad search gives the analyst more information, while a narrow search focuses on a specific problem. The eight failed attempts could be suspicious, but more evidence is needed before deciding that an attack occurred.

### 4. Investigation Process

| Step | What the analyst does |
|---|---|
| 1 | Identify the problem |
| 2 | Choose the correct logs |
| 3 | Review important information |
| 4 | Filter the results |
| 5 | Record findings |
| 6 | Check evidence and report problems |




### 6. Sources

The following Cisco and Splunk resources helped inform this procedure:

- [Splunk Search Manual](https://docs.splunk.com/Documentation/Splunk/latest/Search/Aboutthesearchlanguage)
- [Splunk Search Reference](https://docs.splunk.com/Documentation/Splunk/latest/SearchReference/)

## AI Use & Verification
I used AI to help me understand the assignment better 
