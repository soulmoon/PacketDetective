# 🕵️‍♂️ PacketDetective Lab

Analyze network traffic in PCAP files using **Wireshark** to extract Indicators of Compromise (IOCs) and reconstruct attacker tactics like authentication and remote execution.  

---

## 🗂 Category
- 🖧 Network Forensics  

## 🎯 Tactics
- ⚡ Execution  
- 🛡 Defense Evasion  
- 🔗 Command and Control  

## 🛠 Tool
- 🖥 Wireshark  

---

## 📝 Scenario
In September 2020, your SOC detected suspicious activity from a user device, flagged by unusual SMB protocol usage.  
Initial analysis indicates a possible compromise of a privileged account and remote access tool usage by an attacker.  

Your task is to examine network traffic in the provided PCAP files to:  
- 🔍 Identify key IOCs  
- 🕰 Understand attacker methods and persistence  
- 🗂 Construct a timeline of events  
- 🎯 Reveal attacker goals and behaviors  

---

## File: Traffic-1.pcapng

**Q1**  
The attacker’s activity showed extensive SMB protocol usage, indicating a potential pattern of significant data transfer or file access.  

💾 **Answer:** 4406  
<img width="940" height="159" alt="image" src="https://github.com/user-attachments/assets/11ca812b-634e-49eb-9136-2ff1c370b06d" />

---

**Q2**  
Authentication through SMB was a critical step in gaining access to the targeted system. Identifying the username used for this authentication will help determine if a privileged account was compromised.  

👤 **Answer:** Administrator  
<img width="940" height="531" alt="image" src="https://github.com/user-attachments/assets/9ef888ca-9c21-44de-b064-d95bb133a519" />

---

**Q3**  
During the attack, the adversary accessed certain files. Identifying which files were accessed can reveal the attacker's intent.  

📂 **Answer:** eventlog  
<img width="940" height="222" alt="image" src="https://github.com/user-attachments/assets/3f236e33-95b0-4f35-ba1d-ed18c2a1767f" />

---

**Q4**  
Clearing event logs is a common tactic to hide malicious actions and evade detection. Pinpointing the timestamp of this action is essential for building a timeline of the attacker’s behavior.  

🕒 **Answer:** 2020-09-23 16:50:16  
<img width="940" height="249" alt="image" src="https://github.com/user-attachments/assets/19e0b6df-289d-4791-a9c2-aa3ffe80c1bd" />

---

## File: Traffic-2.pcapng

**Q5**  
The attacker used "named pipes" for communication, suggesting they may have utilized Remote Procedure Calls (RPC) for lateral movement across the network. RPC allows one program to request services from another remotely, which could grant the attacker unauthorized access or control.  

🔌 **Answer:** atsvc  
<img width="940" height="610" alt="image" src="https://github.com/user-attachments/assets/5a4843c7-e36a-4fc6-9b2e-3423f54abce2" />

---

**Q6**  
Measuring the duration of suspicious communication can reveal how long the attacker maintained unauthorized access, providing insights into the scope and persistence of the attack.  

⏱ **Answer:** 11.7247 seconds  
<img width="940" height="374" alt="image" src="https://github.com/user-attachments/assets/697a39bb-3b70-471a-9930-75d8311a1e48" />

---

## File: Traffic-3.pcapng

**Q7**  
The attacker used a non-standard username to set up requests, indicating an attempt to maintain covert access. Identifying this username is essential for understanding how persistence was established.  

👾 **Answer:** backdoor  
<img width="940" height="188" alt="image" src="https://github.com/user-attachments/assets/feb5c85d-5a5c-46c4-ac16-777ca74fac32" />

---

**Q8**  
The attacker leveraged a specific executable file to execute processes remotely on the compromised system. Recognizing this file name can assist in pinpointing the tools used in the attack.  

⚙️ **Answer:** psexesvc.exe  
<img width="940" height="186" alt="image" src="https://github.com/user-attachments/assets/422e9178-792e-4c6b-a799-fa68e54c86e5" />

---

## 🔍 Wireshark Filters Reference

| Question | Wireshark Filter Used |
|----------|------------------------|
| Q1 | Statistics > Protocol Hierarchy |
| Q2 | `ntlmssp.auth.username` |
| Q3 | File > Export Objects > SMB |
| Q4 | `dcerpc.opnum == 0` <br> (Use: View > Time Display Format > UTC Date and Time of Day) |
| Q5 | `frame contains 5c:00:50:00:49:00:50:00:45` |
| Q6 | `ip.addr == 172.16.66.1 && ip.addr == 172.16.66.36` |
| Q7 | `ntlmssp.auth.username` |
| Q8 | `smb2.filename contains ".exe"` |

---

## 📅 Attack Timeline Summary

| 🕒 Timestamp (UTC) | 🔥 Event / Action | 🛡 IOC / Details | 📂 PCAP File |
|-----------------|----------------|----------------|-----------|
| – | SMB traffic detected | Total bytes: 4406 | Traffic-1.pcapng |
| – | SMB authentication | Username: Administrator | Traffic-1.pcapng |
| – | File accessed | File: eventlog | Traffic-1.pcapng |
| 2020-09-23 16:50:16 | Event log cleared attempt | RPC opnum 0 | Traffic-1.pcapng |
| – | Named pipe communication | Service: atsvc | Traffic-2.pcapng |
| – | Suspicious communication duration | 11.7247 seconds between 172.16.66.1 & 172.16.66.36 | Traffic-2.pcapng |
| – | Suspicious username set up | Username: backdoor | Traffic-3.pcapng |
| – | Remote execution | Executable: psexesvc.exe | Traffic-3.pcapng |

---

## 🎓 Learning Outcomes
By completing this lab, you will:  
- 🖧 Gain hands-on experience with **SMB protocol analysis**  
- 🛠 Understand attacker techniques like **event log clearing, named pipe communication, and remote execution**  
- 🕰 Learn to reconstruct attack timelines using **Wireshark**  
- 🏆 Strengthen skills in **Network Forensics and Incident Response**  
