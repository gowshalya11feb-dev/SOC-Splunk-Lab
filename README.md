````md id="fixedreadme"
# 🛡️ SIEM-Based Threat Detection Lab Using Splunk

## 📌 Project Overview
This project demonstrates a Security Operations Center (SOC) lab using Splunk SIEM to collect and analyze Windows Security Event Logs. It focuses on monitoring authentication activity and detecting suspicious login behavior.

---

## 🎯 Objective
To analyze Windows security logs and detect potential brute-force login attempts by monitoring failed login patterns and authentication events.

---

## 🛠️ Tools Used
- Splunk Enterprise  
- Windows Event Viewer  
- Windows Security Logs  
- SIEM (Security Information and Event Management)

---

## 🔑 Key Event IDs Used
- 4624 – Successful Login  
- 4625 – Failed Login  
- 4672 – Special Privileges Assigned  
- 4688 – Process Creation  

---

## ⚙️ Implementation
- Installed and configured Splunk Enterprise  
- Ingested Windows Security Event Logs  
- Verified log ingestion using Splunk search queries  
- Analyzed authentication events (4624, 4625)  
- Created dashboards for visualization  
- Implemented brute-force detection logic  

---

## 🚨 Detection Logic
```spl
EventCode=4625 
| stats count by Account_Name 
| where count > 3
````

---

## 📊 Dashboard Features

* Successful login monitoring
* Failed login tracking
* Security event distribution
* User-based failed login analysis
* Authentication activity timeline

---

## 🔍 Key Findings

* Multiple failed login attempts detected for specific user accounts
* Successful and failed authentication events were analyzed
* Suspicious login patterns identified using threshold-based detection

---

## 📌 Conclusion

This project demonstrates a SOC environment using Splunk SIEM for log analysis and threat detection. It simulates real-world security monitoring by identifying brute-force login attempts.

```
```
