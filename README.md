# Home-Detection-Lab-Windows-Kali-SIEM-Environment

## Objective

The purpose of this project was to build a fully functional home detection lab to simulate cyber attacks and analyze security telemetry in a controlled environment. By deploying Kali Linux as the attacker system and Windows 10 as the monitored endpoint, the project focused on collecting logs through Sysmon and visualizing them using Splunk SIEM. This hands-on setup strengthened practical skills in threat detection, log analysis, and network security monitoring.


### Skills Learned

- Setting up a virtualized cybersecurity lab environment
- Installing and configuring operating systems on virtual machines
- Understanding network communication between attacker and defender machines
- Applying Sysmon for advanced Windows telemetry collection
- Ingesting and analyzing logs using Splunk SIEM
- Identifying suspicious activity, malware execution, and attack patterns
- Strengthening critical thinking and defensive analysis skills

### Tools Used

- Virtualization Platform: VirtualBox
- Operating Systems: Kali Linux (attacker) & Windows 10 (defender)
- Monitoring Tools: Sysmon (Windows telemetry collection) & Splunk (SIEM platform for log ingestion & analysis

## Steps
-Installed Virtualization Platform
I downloaded and installed a virtualization software VirtualBox to create isolated virtual machines for the detection lab. This allowed me to run multiple operating systems on the same physical computer.
<img width="915" height="669" alt="image" src="https://github.com/user-attachments/assets/133c919c-9af1-498e-b4b1-59c7b4b63b47" />
-Installed Kali Linux on a Virtual Machine
I downloaded the Kali Linux ISO and set it up as the attacker machine. Kali provides powerful penetration testing tools that I used later for generating malicious activity. Default user ID and Password is kali.
<img width="806" height="636" alt="image" src="https://github.com/user-attachments/assets/f501b8c1-c227-4528-8f61-daa44a68d1ac" />
<img width="834" height="608" alt="image" src="https://github.com/user-attachments/assets/b442a590-5215-45ad-a203-2cbd0a6d3388" />

-Installed Windows 10 on a Virtual Machine
I downloaded the Windows 10 ISO and installed it as the target. This is where Sysmon and Splunk were installed to collect logs.
<img width="968" height="640" alt="image" src="https://github.com/user-attachments/assets/fdc53b5b-2f26-4908-b834-09fe192cc8c7" />

<img width="1092" height="846" alt="image" src="https://github.com/user-attachments/assets/b456839c-031d-4d13-9dd6-03be3b19ba6a" />

-Configure Network Settings
I set up IP Address for both windows and kali linux Operating System. 
<img width="622" height="512" alt="image" src="https://github.com/user-attachments/assets/7a1617d1-a477-4c23-860f-f6864ca3a62e" />

## Outcome
The detection lab successfully ingested Sysmon and Windows Event Logs into Splunk, allowing me to visualize real-time endpoint activity. The SIEM correctly captured malware execution, process creation, and network connections, confirming that the environment was properly configured for threat detection.



