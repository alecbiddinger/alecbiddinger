# Alec Biddinger

## 👋 About Me

![profile view count](https://komarev.com/ghpvc/?username=alecbiddinger&abbreviated=true&style=plastic)

I'm a Cybersecurity Management senior at Northwood University, graduating in May 2027. I'm most interested in detection engineering: turning raw telemetry into reliable, high-signal alerts and building tools that help analysts act on them faster. My background spans IT support and security operations, and my projects focus on detection, security automation, and bringing agentic AI into security workflows safely.
 
I'm currently a Desktop Support Specialist at State Savings Bank, where I lead user administration across Active Directory, Microsoft 365, Secure Exchange, and other core systems, help respond to security incidents involving end users, and support network access controls in a regulated financial environment.
 
## Current Focus
 
- Building repeatable detections in my virtual SOC lab and mapping them to MITRE ATT&CK
- Validating Windows and Linux telemetry end to end with Wazuh, Sysmon, and OpenSSH
- Running a self-hosted AI agent on a hardened Linux server for security operations work
- Testing AI agents against prompt injection and other agent-specific attacks
- Developing Python tools for log analysis and security automation
 
## Experience
 
### Desktop Support Specialist, State Savings Bank
 
- Lead user administration across Active Directory, Microsoft 365, Secure Exchange, and other core IT systems
- Manage access with least privilege in mind and support network access controls
- Help respond to security incidents involving end users
 
### Information Technology Intern, City of Traverse City
 
- Triaged and responded to CrowdStrike Falcon alerts and documented security events
- Deployed and supported Windows endpoints and contributed to networking projects across city facilities
- Supported asset inventory, shadow-IT discovery, Microsoft 365, Google Workspace, and technical documentation
 
## Featured Projects
 
### [Virtual Home SOC Lab](https://github.com/alecbiddinger/Home-SOC-Lab)
 
I built the infrastructure for a virtual security operations environment hosted in Oracle VirtualBox. The project remains a work in progress and currently includes:
 
- A Wazuh all-in-one server for centralized security monitoring
- A Windows 11 Pro endpoint with the Wazuh Agent and Microsoft Sysmon
- An Ubuntu Server endpoint with the Wazuh Agent and OpenSSH
- A host-only lab network for VM communication, with separate NAT adapters for outbound updates
- Architecture, setup, troubleshooting, and security and privacy documentation
 
The infrastructure and endpoint enrollment phase is complete, with both monitored endpoints connected to the Wazuh dashboard. Building it required virtual network design, Windows and Linux administration, endpoint agent deployment, manual Wazuh client key enrollment, package installation troubleshooting, and clear technical documentation.
 
The next phase will validate telemetry from source to dashboard, generate controlled security events, develop repeatable detections, map observed behavior to MITRE ATT&CK, and document incident investigations. The goal is to demonstrate the complete analyst workflow: generate activity, collect evidence, detect, investigate, and improve.
 
### Agentic AI for Security Operations (private repository)
 
I built a self-hosted AI agent on a hardened Linux server to work on both sides of agentic security: using agents to support security operations, and securing the agents themselves.
 
- The server was hardened before the agent went live, and administrative access is limited to a private network
- The agent runs under a dedicated, unprivileged service account
- Commands the agent runs are sandboxed in Docker containers, separate from the host
- The agent is connected to a synchronized knowledge base for notes and research
 
It is designed for the repetitive, research-heavy parts of security operations, with an analyst reviewing its output:
 
- Threat-intelligence summarization and IOC extraction
- Drafting detection rules for analyst review
- Triaging SOC alerts, including those from my home SOC lab
- Prompt-injection testing to measure how the agent handles untrusted input
 
I think detection engineering is heading toward this pairing, with automation handling the repetitive work and analysts focusing on judgment. This project lets me practice both parts while treating the agent as an attack surface to be secured.
 
### [Docker IT Troubleshooting Toolbox](https://github.com/alecbiddinger/it-toolbox)
 
I built an Ubuntu-based Docker toolkit for repeatable network diagnostics and Python automation. It provides a disposable troubleshooting environment with:
 
- DNS, TCP, HTTP/TLS, routing, and packet-capture utilities, including dig, netcat, curl, OpenSSL, Nmap, and tcpdump
- Bash helper scripts for DNS lookups, TCP connectivity, and HTTP checks
- A portable PowerShell launcher with configurable image and work-directory options
- Bind-mounted storage that preserves reports after containers are removed
- Documented troubleshooting examples, offline smoke checks, and a GitHub Actions validation workflow
 
This project strengthened my skills in Dockerfile authoring, image and container lifecycle management, Linux package management, bind mounts, and container networking. It also gave me practice writing Bash and PowerShell scripts, troubleshooting services from DNS through TCP and TLS, and documenting repeatable diagnostic workflows.
 
### [Authentication Log Parser](https://github.com/alecbiddinger/Python-SIEM-Log-Parser)
 
A Python-based Linux authentication-log parser that:
 
- Parses Linux SSH authentication events
- Tracks failed logins by source IP address
- Detects possible brute-force behavior
- Identifies successful authentication following repeated failures
- Writes security alerts for analyst review
 
Planned improvements include structured output, timestamp extraction, IPv6 support, severity classifications, unit tests, and integration with the home SOC project.
 
## Security Foundations
 
My CompTIA Security+ gave me the base I apply across my work and projects:
 
- **Threat and vulnerability analysis:** recognizing attack techniques and indicators of compromise
- **Identity and access management:** authentication, authorization, and access control models
- **Incident response:** detection and containment through recovery and lessons learned
- **Security architecture:** network segmentation, endpoint hardening, and secure configuration
- **Security operations and governance:** log analysis, monitoring, risk management, and compliance
 
## Technical Toolbox
 
### Security
 
- CrowdStrike Falcon
- Wazuh
- Microsoft Sysmon
- Alert Triage
- Log Analysis
- Detection Engineering
- MITRE ATT&CK
- Endpoint Security
- Security Monitoring
- Asset Inventory
 
### Identity and Systems
 
- Active Directory
- Microsoft 365
- Secure Exchange
- Google Workspace
- Windows
- Linux
- macOS
- Oracle VirtualBox
- Docker and Docker Desktop
- Dockerfiles and Bind Mounts
- Virtual Networking
 
### AI and Automation
 
- Self-Hosted AI Agents
- Agent Sandboxing and Least Privilege
- Prompt-Injection Testing
- Linux Server Hardening
 
### Networking and Diagnostics
 
- DNS and TCP/IP Troubleshooting
- HTTP and TLS Inspection
- Nmap and Netcat
- curl and OpenSSL
- tcpdump Packet Capture
 
### Programming and Automation
 
- Python
- Bash
- PowerShell
- SQL
- Regular Expressions
- Git
- GitHub
- GitHub Actions
 
### Certifications & Training
 
- CompTIA Security+ Certification, Oct 2026
- Google Cybersecurity Professional Certificate, Aug 2026
- TryHackMe SEC0, May 2026
- Boot.dev
 
## Education
 
### Northwood University
 
- Bachelor of Business Administration in Cybersecurity Management
- Minor in Management Information Systems
- Expected May 2027


## Connect

<a href="https://alecbiddinger.vercel.app">
  <img alt="Website" title="Visit my portfolio website" src="https://img.shields.io/badge/website-alecbiddinger.vercel.app-1F5F4F?style=for-the-badge"/></a>

<a href="https://www.linkedin.com/in/alec-biddinger-4373502ab/">
  <img alt="LinkedIn" title="See More About My Professional Experiences at LinkedIn" src="https://img.shields.io/badge/linkedin-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white"/></a>

<a href="https://northwood.joinhandshake.com/profiles/am4yek">
  <img alt="Handshake" title="See More About My College Courses at Handshake" src="https://img.shields.io/badge/Handshake-D3FB52.svg?style=for-the-badge&logo=Handshake&logoColor=black"/></a>
