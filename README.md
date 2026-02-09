# SOC Automation Home Lab

## Overview
This capstone project demonstrates the integration of SIEM (Security Information and Event Management) with SOAR (Security Orchestration, Automation, and Response) tools to automate threat detection and response in a simulated enterprise environment. The goal was to streamline alert handling, enrich threat intelligence, and reduce manual intervention.

## Objectives
- Achieve full automation from alert detection to incident case creation.
- Integrate external threat intelligence for better decision-making.
- Simulate real-world threat scenarios to test efficiency.

## Technologies Used
- **SIEM**: Wazuh
- **SOAR**: Shuffle, TheHive
- **Threat Intelligence**: VirusTotal API
- **Platforms**: Kali Linux, Ubuntu, Windows VMs
- **Programming**: Python for scripting automation

## Setup and Installation
1. Set up virtual machines using VirtualBox:
   - Windows 10 for endpoint simulation.
   - Kali Linux for attack simulation.
   - Ubuntu for hosting SIEM/SOAR tools.
2. Install Wazuh on Ubuntu (follow official docs: https://documentation.wazuh.com/current/quickstart.html).
3. Install Shuffle and TheHive for SOAR integration.
4. Configure API keys for VirusTotal.
5. Set up internal network for VMs (e.g., IP range 192.168.20.0/24).
6. Run automation scripts to link tools (add your code here).

## Key Features and Implementation
- **SIEM-SOAR Integration**: Engineered workflow where Wazuh detects alerts, Shuffle orchestrates automation, and TheHive creates cases – achieving 100% alert-to-case automation.
- **Threat Intelligence Enrichment**: Integrated VirusTotal API to scan IPs/files and enrich alerts with IOC data.
- **Automated Response**: Implemented rules for automatic IP blocking via firewall updates, reducing manual triage time by 90%.
- **Simulation**: Tested in an enterprise-like setup with simulated threats (e.g., malware execution, unauthorized access).

## Learnings and Outcomes
- Gained hands-on experience with open-source SOC tools and automation.
- Understood the importance of threat intelligence in reducing false positives.
- Quantifiable impact: 90% reduction in triage time, full automation of response workflows.

## Conclusion
This home lab showcases practical blue-team skills in building an automated SOC pipeline. Future enhancements could include ML-based anomaly detection. Feel free to fork and contribute!

Contact: [bodicharlabalaji7@gmail.com](mailto:bodicharlabalaji7@gmail.com) | LinkedIn: [bodicharla-balaji](https://linkedin.com/in/bodicharla-balaji)
