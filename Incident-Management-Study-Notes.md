
---

## 1. **Use outside sources of information and threat intelligence**
   - **Objective**: Leverage external threat intelligence (e.g., feeds like MISP, AlienVault OTX) to gain insight into ongoing threats.
   - **Actions**:
     - Subscribe to threat feeds.
     - Use indicators of compromise (IOCs) for threat hunting.
   - **Tool Example**: Using `curl` to fetch IOCs:
     ```bash
     curl https://otx.alienvault.com/api/v1/pulses/active
     ```

---

## 2. **Analyze DHCP and DNS Logs**
   - **Objective**: Detect unauthorized devices or malicious domains.
   - **DHCP Log Analysis**:
     ```bash
     grep "DHCPACK" /var/log/syslog
     ```
   - **DNS Log Analysis**:
     ```bash
     grep "QUERY" /var/log/named/named.log
     ```

---

## 3. **Evaluate Logs, Files, and File Storage**
   - **Objective**: Look for anomalies in file access and changes.
   - **Actions**:
     - Check logins, file access times, and file integrity.
   - **Command Example**:
     ```bash
     find / -type f -mmin -10  # Find files modified in the last 10 minutes
     ```

---

## 4. **Analyze Active Directory Logs**
   - **Objective**: Look for suspicious login attempts, privilege escalations, or new user creations.
   - **Commands**:
     - Search for failed login attempts:
       ```powershell
       Get-EventLog -LogName Security -InstanceId 4625
       ```

---

## 5. **Parse Network Protocols (HTTP, DNS, SMTP)**
   - **Objective**: Examine network traffic at the packet level.
   - **Tools**: Use `Wireshark` or `tcpdump`.
   - **Example (HTTP request analysis)**:
     ```bash
     tcpdump -i eth0 -A -s 0 'tcp port 80'
     ```

---

## 6. **Determine and Document Scope, Priority, Entry Point, and Vulnerability**
   - **Objective**: Identify the affected systems, entry points, and vulnerabilities.
   - **Actions**:
     - Use `Nmap` for vulnerability scanning:
       ```bash
       nmap -sV --script vuln <target>
       ```

---

## 7. **Assess for Signs of Exploitation**
   - **Objective**: Identify compromised systems, backdoors, or persistence mechanisms.
   - **Actions**:
     - Look for unusual processes, network connections, or file changes.

---

## 8. **Debrief on Lessons Learned**
   - **Objective**: Hold a post-incident meeting to review what happened and improve future responses.
   - **Actions**:
     - Analyze detection and response gaps.
     - Update the incident response plan accordingly.

---

## 9. **Examine Host Processes and Services**
   - **Objective**: Look for suspicious processes or services on compromised hosts.
   - **Commands**:
     ```bash
     ps aux | grep suspicious_process
     systemctl status suspicious_service
     ```

---

## 10. **Evaluate Host Network Data**
   - **Objective**: Analyze host-level network connections and logs.
   - **Commands**:
     ```bash
     netstat -antp
     lsof -i -P -n
     ```

---

## 11. **Analyze Collected Data for Network Reconnaissance**
   - **Objective**: Look for scanning or probing activities on the network.
   - **Tools**: Check firewall and IDS logs for signs of network scanning.
   - **Example**: Detecting an Nmap scan:
     ```bash
     grep "Nmap" /var/log/ids.log
     ```

---

## 12. **Evaluate Network Infrastructure and Applications**
   - **Objective**: Investigate how the attack might have affected network services.
   - **Actions**:
     - Use `ping` and `traceroute` to evaluate connectivity.
     - Analyze firewall logs for anomalies.

---

## 13. **Investigate User Data and Activity**
   - **Objective**: Look for abnormal user behavior such as privilege escalation or data exfiltration.
   - **Commands**:
     ```bash
     lastlog
     auditctl -l
     ```

---

## 14. **Collect Network Traffic Data for Later Analysis**
   - **Objective**: Capture network traffic for post-incident investigation.
   - **Tool**: Use `tcpdump` or `Wireshark`.
   - **Example**:
     ```bash
     tcpdump -w traffic.pcap
     ```

---

## 15. **Mitigate the Root Cause**
   - **Objective**: Eliminate vulnerabilities and malicious files, preventing reinfection.
   - **Actions**:
     - Patch the system.
     - Remove backdoors and malicious binaries.

---

## 16. **Gather and Collect Initial Triage and Data Collection**
   - **Objective**: Follow the order of volatility for data collection.
   - **Actions**:
     - Capture system memory, process states, and network connections first.
     - Dump memory:
       ```bash
       sudo dd if=/dev/mem of=/path/to/memdump
       ```

---

## 17. **Inventory Assets (Servers, Networks, Applications, Endpoints)**
   - **Objective**: Know the assets in the environment to prioritize during an incident.
   - **Actions**:
     - Maintain an asset inventory using tools like `Ansible` or `CMDB`.

---

## 18. **Investigate for Signs of Data Encryption or Exfiltration**
   - **Objective**: Check for ransomware activity or stolen data.
   - **Commands**:
     ```bash
     grep "encrypted" /var/log/syslog
     ```

---

## 19. **Discover Command and Control Infrastructure**
   - **Objective**: Detect outbound traffic to C2 servers.
   - **Tool**: Use `Zeek` to analyze suspicious traffic patterns.

---

## 20. **Analyze Host Registries and Scheduled Tasks**
   - **Objective**: Investigate registry modifications and suspicious scheduled tasks.
   - **Command**:
     ```powershell
     Get-ScheduledTask | Where-Object {$_.State -eq 'Ready'}
     ```

---

## 21. **Analyze File Sharing Programs and Protocols**
   - **Objective**: Investigate file-sharing protocols for unauthorized access.
   - **Commands**:
     ```bash
     smbstatus
     nfsstat
     ```

---

## 22. **Test, Monitor, and Validate Systems**
   - **Objective**: Ensure systems are clean before returning to production.
   - **Actions**:
     - Re-scan the system and run vulnerability tests.

---

## 23. **Revise the Forensic Timeline**
   - **Objective**: Use collected data to refine the incident timeline.
   - **Tools**: `log2timeline` to create detailed forensic timelines.

---

## 24. **Parse Logs for Time and Data Field Normalization**
   - **Objective**: Correlate logs from various sources using normalized timestamps.
   - **Tools**: Use `Logstash` for parsing and normalizing log data.

---

## 25. **Identify/Detect Common Attacker Tools (Metasploit, Netcat, Nmap)**
   - **Objective**: Recognize tools used by attackers.
   - **Commands**:
     ```bash
     ps aux | grep metasploit
     lsof -i | grep netcat
     ```

---

## 26. **Classify Incident Response Teams**
   - **Objective**: Understand the types of response teams:
     - **Internal Teams**: In-house team.
     - **External/Third Party**: Specialized incident response vendors.
     - **Hybrid Teams**: Combination of internal and external resources.

---

## 27. **Review Interactive Communications**
   - **Objective**: Investigate chat logs, emails, and video calls for suspicious activity.

---

## 28. **Isolate the Network Segment**
   - **Objective**: Perform short-term containment by isolating infected systems.
   - **Command**:
     ```bash
     ifconfig eth0 down
     ```

---

## 29. **Eradicate Malicious Files**
   - **Objective**: Remove malware from infected systems.
   - **Command**:
     ```bash
     clamscan --remove --infected /path/to/scan
     ```

---

## 30. **Validate and Confirm Incident**
   - **Objective**: Ensure unusual traffic or behavior is indeed a security incident.

---

## 31. **Construct a Forensic Timeline**
   - **Objective**: Build a timeline from various data sources (logs, file access times).

---

## 32. **Investigate Malicious Software Installation**
   - **Objective**: Look for backdoors or malware that could give persistent access.
   - **Commands**:
     ```bash
     chkrootkit
     ```

---

## 33. **Identify Attacker Techniques**
   - **Objective**: Detect techniques like SMB scanning, password cracking, and network scanning.

---

## 34. **Monitor and Record Baseline Traffic**
   - **Objective**: Establish normal traffic patterns to detect anomalies.
   - **Tool**: Use `Zeek` or `NetFlow`.

---

## 35. **Review HTTP Activity**
   - **Objective**: Analyze HTTP logs from web servers, proxies, and browsers.
   - **Command**:
     ```bash
     grep "GET" /var/log/httpd