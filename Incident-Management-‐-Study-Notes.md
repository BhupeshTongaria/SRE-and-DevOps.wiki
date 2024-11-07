### Incident Management - Study Notes

---
## Run book :
 A written procedure for the identification, containment, remediation, and recovery from a security incident
## Breach notification plan:
A breach notification plan is a set of procedures that outlines how an organization will notify stakeholders, including affected individuals, regulatory authorities, and other relevant parties, in the event of a data breach. It ensures compliance with legal and regulatory requirements and helps mitigate the impact of the breach.

## 1. **Recovery Facilitation**
Recovery is about bringing systems back to normal after an incident.

### Steps for Recovery:
1. **System Restoration**: Restore from backups or rebuild from scratch.
2. **Data Integrity Check**: Ensure that no corrupted or malicious data remains.
3. **System Testing**: Perform tests to ensure the system is functioning correctly and securely.
4. **Monitoring**: Re-enable continuous monitoring to catch any anomalies during recovery.

Example: Restoring from a database backup:
```bash
pg_restore -U username -d database_name /path/to/backup.dump
```

---

## 2. **Initial Response**
The initial response involves identifying and confirming the incident and preventing further damage.

### Key Actions:
1. **Triage**: Assess the situation quickly. Prioritize actions based on severity.
2. **Communication**: Notify stakeholders and involve the incident response team.
3. **Isolation**: Isolate affected systems to prevent the spread of the incident.
4. **Documentation**: Start logging all actions taken.

---

## 3. **Coordinating and Implementing Containment**
Containment involves limiting the damage caused by an incident.

### Types of Containment:
1. **Short-term Containment**: Quick actions to stop the spread, like network segmentation or disabling accounts.
2. **Long-term Containment**: More thorough actions, such as patching vulnerabilities or removing malware.

Example: Blocking malicious IPs using `iptables`:
```bash
iptables -A INPUT -s <malicious_IP> -j DROP
```

---

## 4. **Post-Incident Activity**
Post-incident activities involve learning from the incident and improving future response efforts.

### Key Actions:
1. **Post-Incident Review**: Analyze the incident to understand what went wrong and what was done right.
2. **Lessons Learned**: Document and share insights to improve incident response strategies.
3. **Root Cause Analysis**: Investigate the root cause to prevent similar incidents in the future.

---

## 5. **Performing Eradication**
Eradication is the process of removing the root cause of the incident.

### Steps:
1. **Remove Malicious Artifacts**: Delete malware, corrupted files, and compromised accounts.
2. **Patch Vulnerabilities**: Fix software flaws, apply security updates, and implement mitigation techniques.
3. **Verify System Integrity**: Run security scans to ensure the system is clean.

Example: Running a virus scan:
```bash
clamscan -r /path/to/directory
```

---

## 6. **Detection & Identification Orchestration**
Detection and identification involve finding the incident early through continuous monitoring and automated detection systems.

### Detection Techniques:
1. **Intrusion Detection Systems (IDS)**: Tools like Snort to identify malicious activities.
2. **Log Monitoring**: Analyzing system logs for anomalies.
3. **Behavioral Analysis**: Detecting unusual behavior in systems and networks.

Example: Using Snort for real-time traffic analysis:
```bash
snort -A console -q -c /etc/snort/snort.conf -i eth0
```

---

## 7. **Incident Response Plan**
An Incident Response Plan (IRP) outlines how to manage and mitigate incidents effectively.

### Components:
1. **Preparation**: Ensure teams are trained, and tools are ready.
2. **Identification**: Establish a process for identifying incidents.
3. **Containment**: Immediate actions to stop the incident from spreading.
4. **Eradication**: Remove threats from the environment.
5. **Recovery**: Restore affected systems and data.
6. **Lessons Learned**: Conduct a post-incident review.

---

## 8. **Incident Communications**
Effective communication during an incident ensures stakeholders are informed and coordinated.

### Key Elements:
1. **Internal Communication**: Keep the incident response team and management updated.
2. **External Communication**: Inform customers, partners, and regulatory bodies as required.
3. **Incident Status Updates**: Regular updates with details on containment, progress, and resolution.

Example: Communication template for stakeholders:
```
Subject: Incident Update [Incident ID] – Current Status

Dear Team,

We are providing an update on the current incident that affects [System/Application]. The team is working on [Containment/Recovery], and we estimate resolution by [timeframe]. 

Next update: [Time]
```

---

## 9. **Analysis Execution**
Analysis execution involves a deep dive into the incident to understand its impact, root cause, and timeline.

### Steps:
1. **Forensic Analysis**: Investigate system logs, network traffic, and memory dumps.
2. **Impact Assessment**: Determine the scope and severity of the incident.
3. **Timeline Reconstruction**: Recreate the sequence of events to understand how the incident unfolded.

---

## 10. **Preparation**
Preparation is critical to ensure that an organization can respond to incidents effectively.

### Key Preparation Steps:
1. **Incident Response Team**: Build a skilled and trained team.
2. **Tools**: Ensure the availability of necessary tools for detection, containment, and recovery.
3. **Run Drills**: Conduct mock incidents to test the readiness of the team and tools.
4. **Baseline Security**: Maintain a secure infrastructure to prevent incidents.

Example: Running a mock incident:
```bash
./incident_simulator.sh --test-mode
```

---
Here’s the list of incident types organized by severity in a table format:

| **Severity**         | **Incident Type**                                          | **Description**                                                                 |
|----------------------|------------------------------------------------------------|---------------------------------------------------------------------------------|
| **High-Severity**     | Data Breach                                                | Unauthorized access or theft of sensitive data.                                 |
|                      | System Outage                                              | Critical systems or services are unavailable, impacting business operations.    |
|                      | Security Incident                                          | Malware or ransomware infection affecting network or data integrity.            |
|                      | Network Failure                                            | Loss of network connectivity affecting multiple users or regions.               |
|                      | Cloud Service Failure                                      | Major issues in cloud platforms affecting operations (e.g., AWS, Azure).        |
|                      | Critical Hardware Failure                                  | Failure of key infrastructure (e.g., database servers, storage systems).        |
|                      | Disaster Recovery Activation                               | Initiating disaster recovery due to a catastrophic event (e.g., fire, flood).   |
| **Medium-Severity**   | Server Performance Degradation                             | Servers experiencing performance issues, causing delays but not outages.        |
|                      | Application Errors                                         | Significant bugs affecting large user groups.                                   |
|                      | Access Control Issues                                      | Users experiencing login issues or unauthorized access attempts.               |
|                      | Partial Service Outage                                     | Non-critical services are down, but business functions remain intact.           |
|                      | Security Vulnerability                                      | Discovered security flaw that could be exploited if not addressed.              |
|                      | Data Corruption                                            | Non-critical data corruption that could impact workflows but is recoverable.   |
| **Low-Severity**      | Hardware Replacement                                       | Replacing user hardware (e.g., docking station, keyboard, monitor).             |
|                      | Software Bugs                                              | Minor bugs affecting a small user group.                                        |
|                      | User Access Issues                                         | Password resets or minor account lockouts.                                      |
|                      | Network Slowness                                           | Mild network performance issues that don't affect critical business systems.    |
|                      | Configuration Errors                                       | Misconfigurations in non-critical systems (e.g., user preferences).             |
|                      | System Updates                                             | Routine patches or updates causing minor disruptions.                           |
|                      | User Training Requests                                     | Requests for basic training or system usage assistance.                         |
| **Administrative/Operational** | Routine Maintenance                                 | Scheduled system upgrades or downtime for patching.                             |
|                      | Backup Failures                                            | Backup system issues with minimal data impact.                                  |
|                      | Compliance Audits                                          | Routine checks for regulatory compliance.                                       |
|                      | Account Management                                         | Requests related to new accounts, role changes, or permission updates.          |
|                      | Internal Process Changes                                   | Updates to internal documentation or procedures.                                |


## Keywords : 
Unhashed password is a plain-text password stored without cryptographic protection. It’s highly insecure because it can be directly read and misused if accessed. Passwords should always be stored as securely hashed values (e.g., using bcrypt or Argon2)

**References:**
- [Incident Management Framework](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r2.pdf)
- [SANS Incident Response Resources](https://www.sans.org)

---