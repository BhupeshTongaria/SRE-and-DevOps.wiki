---
| **Term**                         | **Correct Terminology**              | **Explanation**                                                                 |
|----------------------------------|--------------------------------------|---------------------------------------------------------------------------------|
| **Horizontal escalation attack** | Horizontal Privilege Escalation  | Gaining the same level of privileges as another user without increasing privilege. |
| **Brute-force privilege attack** | Brute-force Attack               | A method to crack passwords or access credentials, potentially leading to privilege escalation. |
| **Privilege escalation attack**  | Privilege Escalation Attack      | The general attack where an attacker gains higher privileges (either vertically or horizontally). |
| **Vertical escalation attack**   | Vertical Privilege Escalation    | Escalating from a lower privilege (e.g., user) to a higher privilege (e.g., admin). |

## 1. **Use Threat Intelligence for Situational Awareness**
   - **Objective**: Utilize external threat intelligence to assess the scope and severity of an incident.
   - **Actions**:
     - Subscribe to threat feeds like MISP, AlienVault OTX.
     - Use IOCs (Indicators of Compromise) for investigation.
   - **Example**: Fetch threat feed data.
     ```bash
     curl https://otx.alienvault.com/api/v1/pulses/active
     ```

---

## 2. **Analyze DHCP and DNS Logs**
   - **Objective**: Identify unauthorized devices or suspicious domain queries.
   - **DHCP Logs**:
     ```bash
     grep "DHCPACK" /var/log/syslog
     ```
   - **DNS Logs**:
     ```bash
     grep "QUERY" /var/log/named/named.log
     ```

---

## 3. **Evaluate Logs, Files, and File Storage**
   - **Objective**: Examine access logs and file storage for anomalies.
   - **Actions**:
     - Check file access logs, file modifications, and anomalies.
   - **Command**:
     ```bash
     find / -type f -mmin -10  # Files modified in the last 10 minutes
     ```

---

## 4. **Analyze Active Directory Logs**
   - **Objective**: Detect unusual logins, user creations, or privilege escalations.
   - **Command Example**:
     ```powershell
     Get-EventLog -LogName Security -InstanceId 4625  # Failed logins
     ```

---

## 5. **Parse Network Protocols (HTTP, DNS, SMTP)**
   - **Objective**: Analyze HTTP, DNS, and SMTP traffic at the packet level.
   - **Example using `tcpdump`**:
     ```bash
     tcpdump -i eth0 -A -s 0 'tcp port 80'
     ```

---

## 6. **Determine and Document Scope, Priority, and Entry Point**
   - **Objective**: Identify affected systems, vulnerabilities, and attack vectors.
   - **Example using `Nmap`**:
     ```bash
     nmap -sV --script vuln <target_IP>
     ```

---

## 7. **Assess for Signs of Exploitation**
   - **Objective**: Look for indicators such as unusual processes or files.
   - **Example**: List running processes:
     ```bash
     ps aux | grep suspicious_process
     ```

---

## 8. **Debrief on Lessons Learned**
   - **Objective**: Conduct post-incident reviews to improve response strategies.
   - **Actions**:
     - Identify detection/response gaps.
     - Update incident response policies.

---

## 9. **Examine Host Processes and Services**
   - **Objective**: Analyze running processes for suspicious activity.
   - **Command**:
     ```bash
     ps aux | grep 'malicious_service'
     ```

---

## 10. **Evaluate Host Network Data**
   - **Objective**: Analyze host network connections for unusual behavior.
   - **Command**:
     ```bash
     netstat -antp
     lsof -i -P -n
     ```

---

## 11. **Analyze Collected Data for Network Reconnaissance**
   - **Objective**: Detect network scanning or probing activity.
   - **Example using firewall/IDS logs**:
     ```bash
     grep "Nmap" /var/log/ids.log
     ```

---

## 12. **Evaluate Network Infrastructure and Applications**
   - **Objective**: Assess how the network and applications were impacted.
   - **Actions**:
     - Check logs, services, and network connectivity.

---

## 13. **Investigate User Data and Activity**
   - **Objective**: Monitor unusual user activities such as privilege escalations or data access.
   - **Example**:
     ```bash
     lastlog
     auditctl -l
     ```

---

## 14. **Collect Network Traffic Data for Later Analysis**
   - **Objective**: Capture traffic for detailed post-incident analysis.
   - **Tool**: Use `tcpdump` or `Wireshark`.
   - **Example**:
     ```bash
     tcpdump -w traffic_capture.pcap
     ```

---

## 15. **Mitigate Root Cause**
   - **Objective**: Eliminate the root cause to prevent reinfection.
   - **Actions**:
     - Patch vulnerable systems.
     - Remove malicious files or processes.

---

## 16. **Gather Initial Triage and Data Collection**
   - **Objective**: Follow the order of volatility to prioritize data collection.
   - **Example**: Memory dump using `dd`.
     ```bash
     dd if=/dev/mem of=/mnt/data/memdump.img
     ```

---

## 17. **Inventory Critical Assets**
   - **Objective**: Maintain an up-to-date inventory of servers, networks, and endpoints.
   - **Tools**: CMDB, Ansible, etc.

---

## 18. **Investigate for Data Encryption or Exfiltration**
   - **Objective**: Look for ransomware or data leakage activity.
   - **Command Example**:
     ```bash
     grep "encrypted" /var/log/syslog
     ```

---

## 19. **Discover Command and Control (C2) Infrastructure**
   - **Objective**: Detect outbound traffic to C2 servers.
   - **Tool**: Use `Zeek` for detailed network analysis.

---

## 20. **Analyze Host Registries and Scheduled Tasks**
   - **Objective**: Check for unauthorized registry changes or scheduled tasks.
   - **PowerShell Example**:
     ```powershell
     Get-ScheduledTask | Where-Object {$_.State -eq 'Ready'}
     ```

---

## 21. **Analyze Data from File Sharing Protocols**
   - **Objective**: Investigate unauthorized access to shared resources (FTP, SMB, NFS).
   - **Command**:
     ```bash
     smbstatus
     ```

---

## 22. **Test and Validate Systems Post-Recovery**
   - **Objective**: Ensure systems are clean before bringing them back online.
   - **Actions**:
     - Perform vulnerability scans after recovery.

---

## 23. **Revise Forensic Timeline**
   - **Objective**: Update forensic timelines with new data.
   - **Tool**: Use `log2timeline` for timeline generation.

---

## 24. **Parse Logs for Time and Data Normalization**
   - **Objective**: Correlate logs from various sources.
   - **Tools**: `Logstash`, `Splunk` for log normalization.

---

## 25. **Identify Common Attacker Tools (Metasploit, Netcat, Nmap)**
   - **Objective**: Detect tools often used by attackers.
   - **Command Example**:
     ```bash
     ps aux | grep metasploit
     ```

---

## 26. **Classify Incident Response Teams**
   - **Objective**: Understand internal, external, and hybrid response teams.

---

## 27. **Review Interactive Communications**
   - **Objective**: Examine chat, instant messaging, and other communications for signs of compromise.

---

## 28. **Isolate Network Segment**
   - **Objective**: Contain infected systems by isolating them.
   - **Command**:
     ```bash
     ifconfig eth0 down
     ```

---

## 29. **Eradicate Malicious Files**
   - **Objective**: Clean the infected systems by removing malware.
   - **Command**:
     ```bash
     clamscan --remove --infected /path/to/scan
     ```

---

## 30. **Validate and Confirm Security Incidents**
   - **Objective**: Verify that unusual traffic or behavior is a security incident.
   - **Actions**: Use log analysis and cross-check with threat intelligence.

---

## 31. **Construct Forensic Timeline**
   - **Objective**: Create a detailed timeline of events from various logs and system data.

---

## 32. **Investigate Network for Malicious Software Installation**
   - **Objective**: Find backdoors or malicious software that may have been installed.
   - **Command**:
     ```bash
     chkrootkit
     ```

---

## 33. **Identify Attacker Techniques**
   - **Objective**: Detect scanning, exploitation, and other attacker techniques (e.g., SMB scanning, password cracking).

---

## 34. **Monitor Baseline Traffic**
   - **Objective**: Establish normal traffic patterns to detect anomalies.
   - **Tool**: Use `NetFlow` or `Zeek` for traffic monitoring.

---

## 35. **Review HTTP Activity**
   - **Objective**: Analyze HTTP traffic from web servers and proxies.
   - **Command**:
     ```bash
     grep "GET" /var/log/httpd/access_log
     ```

---

## 36. **Evaluate Network for Delivery Methods**
   - **Objective**: Investigate infection methods such as phishing, exploits, and malicious downloads.

---

## 37. **Recover Systems to Operational State**
   - **Objective**: Ensure affected systems are fully restored and secure after an incident.

---

## 38. **Analyze and Determine Indicators of Compromise (IOCs)**
   - **Objective**: Identify key indicators such as malicious IPs, file hashes, or network connections.

---

## 39. **Verify System Cleanliness**
   - **Objective**: Ensure that all compromised systems have been cleaned and are secure.
   - **Actions**:
     - Rescan with antivirus and malware detection