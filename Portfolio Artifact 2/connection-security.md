
**Course:** 

CCNA 

**Semester:** 

Autumn 2026  

**Knowledge Area:**

Cisco Networking / Connection Security  

**Artifact Category:** 

Connection Security

# 1. Investigation Question

What can the Week 5 network capture reveal about Telnet and SSH communication, and how do these protocols differ in protecting network connections?

# 2. Approved Environment and Diagnostic Method

**Tool:** 

Wireshark  

**Activity:** 

Week 5 network traffic capture and display-filter exercise.

**Display filter proposed during the AI exercise:**

```text
tcp.port == 23 || tcp.port == 22
```

This filter searches for TCP traffic using port 23, commonly associated with Telnet, or port 22, commonly associated with SSH.

**Reproduction steps:**

1. Open the approved Week 5 capture environment.

2. Open the assigned network capture in Wireshark.

3. Enter the proposed display filter.

4. Review the matching packets.

5. Examine packet details to identify the available protocol information.

6. Record two sanitized observations.

## 3. Sanitized Evidence Excerpts




# 4. Telnet and SSH Comparison

| Feature | Telnet | SSH |
|---|---|---|
| Standard TCP port | 23 | 22 |
| Encryption | No encryption by default | Encrypted communication |
| Credential protection | Credentials may be exposed | Credentials are protected in transit |
| Common use | Older remote administration | Secure remote administration |
| Security | Not recommended for sensitive administration | Preferred when properly configured |

**Evidence-based comparison:**  

Telnet and SSH both support remote communication, but SSH provides encryption that helps protect administrative sessions. This makes SSH the preferred option for secure remote administration.

# 5. Network Analysis Workflow

| Step | Investigation action | Evidence recorded |
|---|---|---|
| 1 | Open the approved Week 5 capture. | Capture context |
| 2 | Apply the display filter. | Filter used and result |
| 3 | Review matching packets. | Sanitized observation 1 |
| 4 | Examine the other protocol's traffic. | Sanitized observation 2 |
| 5 | Compare Telnet and SSH. | Security differences |
| 6 | Evaluate the results. | Limitation and next check |

## 6. Limitation and Next Check

**Limitation:** A port-based display filter identifies traffic using specified TCP port numbers. It does not independently prove the application protocol, establish whether communication was authorized, or prove malicious activity.

**Next check:** Review the packet details and the approved lab documentation to confirm protocol identification and compare the observed traffic with the expected Week 5 activity.

## 7. Week 5 AI Display-Filter Exercise

During the Week 5 activity, AI assistance proposed a display filter to help locate Telnet and SSH traffic.

**Proposed filter:**

```text
tcp.port == 23 || tcp.port == 22
```

**What I tested:**  
I tested the proposed filter in the approved Week 5 capture environment using Wireshark.


**What I accepted or corrected:**  

**Analyst judgment:**  
The filter provides a starting point for reviewing network traffic. The packet details and capture context must also be considered before making a conclusion.

The original AI prompt and response and private capture context are retained in Blackboard. This portfolio contains only a sanitized summary of the exercise.

# 8. Revision Made After Feedback

**Feedback received:**

My previous work needed a clearer connection between the Week 5 capture, the investigation question, and the evidence supporting my conclusions.

**Change made:** 

I revised the artifact to organize the investigation around the Week 5 capture. I added a diagnostic method, two evidence sections, a Telnet/SSH comparison, and a workflow table.

**Why I made this change:** 

These revisions make the investigation easier to reproduce and help distinguish actual observations from general security knowledge.

# 9. Professional Reflection

This activity helped me understand how network traffic analysis supports connection security. Comparing Telnet and SSH showed me why encrypted communication is important when administrators remotely access network devices.

I also learned that using a display filter does not automatically establish that network activity is suspicious. Analysts must review the evidence, verify the results, and understand the limitations of their tools.

In future labs, I want to improve my ability to create accurate display filters and explain how packet observations support my conclusions.

# 10. AI Use and Verification Disclosure

AI assistance was used during the required Week 5 exercise to propose a Wireshark display filter for locating Telnet and SSH traffic.

I tested the proposed filter in the approved capture environment and performed two evidence checks: reviewing the filter results and examining packet details. I documented whether the proposed filter was accepted or corrected based on those checks.

The original prompt, AI response, and private capture context remain in Blackboard. No credentials, personal information, raw captures, vendor answer sheets, or quiz scores are included in this public artifact.

# 11. Conclusion

The Week 5 capture exercise demonstrated how network traffic analysis can support connection security investigations. Comparing Telnet and SSH helped me understand the importance of encryption, while testing the display filter reinforced the need to verify AI-assisted suggestions against actual evidence.
